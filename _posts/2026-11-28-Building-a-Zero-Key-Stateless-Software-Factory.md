---
title: "Blueprint: Building a Zero-Key, Stateless Software Factory on Fly.io and GitHub"
layout: post
published: true
---

There is an old rule in systems engineering that I keep relearning the hard way: **the best way to make a system reliable is to delete half of its moving parts before you write a single line of code.**

Over the past few months, I wanted to build a small, self-hosted *software factory* for a solo developer or a small open-source team. Not a sprawling enterprise platform with Kubernetes clusters, Redis queues, Postgres instances, and a $200/month baseline bill — just a clean, inspectable blueprint where you can comment `/factory fix the flaky date test` on a GitHub issue, watch an isolated coding agent spin up, run your test suite, push a branch, and open a PR for human review.

And when nobody is using it? **It should cost effectively $0/month.**

This post is the complete architectural blueprint of what we designed, built, and deployed. We'll walk through how **v1** cracked when I pressure-tested it on paper, how **v2** stripped out every last bit of disk state and secret sprawl, the cryptographic tricks that make a 100% stateless gateway work in practice, and the **three real-world production bugs** we caught the moment we pointed it at a real Python repository.

Grab a coffee. Let's walk through the blueprint.

---

## 1. Design Goals & Non-Negotiable Constraints

Hosted coding agents are convenient, right up until you want clear answers to a few uncomfortable questions:
- *Where does my code actually run, and what else shares that filesystem?*
- *Which exact GitHub permissions does the agent hold?*
- *If a stranger opens a malicious issue with a prompt injection, what is the worst-case blast radius?*
- *Why am I paying a flat monthly fee when I only run a handful of tasks a week?*

When you own the infrastructure, those questions turn into concrete invariants you can enforce at the network boundary:

1. **GitHub is the single source of truth.** Every task lives in a GitHub issue. Every code change lands on `factory/issue-<n>` and goes through a standard Pull Request with CI and human review.
2. **Zero long-lived secrets inside sandboxes.** If a prompt-injected shell command runs `env` or inspects `~/.config/`, it must find *zero* LLM API keys, *zero* GitHub App keys, and *zero* Fly deploy tokens.
3. **No database, no volumes, no Terraform.** State lives where it already belongs (Fly Machine metadata, Git branches, OpenCode session directories). Zero migrations, zero disk backups.
4. **Pay strictly for active compute.** Idle infrastructure auto-suspends to ~$0/month.

---

## 2. The Evolution: From v1 on Paper to v2 in Production

My first architecture (v1) looked tidy on a whiteboard: a GitHub App, a Fly.io gateway with a tiny SQLite database on a Fly volume, Slack Socket Mode for chat, and ephemeral Fly Machines running OpenCode with per-user OpenRouter keys provisioned via an OpenRouter management key.

Then I sat down and tried to break it. Five concrete failure modes showed up immediately:

| Problem in v1 | Why it broke | How v2 fixes it |
| :--- | :--- | :--- |
| **OpenRouter keys passed into sandboxes** | Prompt injection could exfiltrate the key or bypass model allowlists; `auto_destroy` complicated key lifecycle | **Gateway `/llm/*` reverse proxy:** Sandboxes hold zero LLM keys; `ALLOWED_MODELS` and rate limits are enforced at the network boundary |
| **SQLite + Fly volume on gateway** | Disk state slowed deploys and created single-region state drift just to store thread mappings | **100% stateless gateway:** Zero database, zero volumes; Slack stores `owner/repo#issue` in message metadata, and sandbox credentials are HMAC-derived |
| **Slack Socket Mode** | Persistent outbound WebSocket prevented Fly from auto-suspending the gateway | **Slack HTTP Events API:** Pure HTTP webhooks allow `auto_stop_machines = "suspend"` (~$0 idle) |
| **One sandbox per user (multi-repo)** | `/work/<issue>` collided across repos; private/public clones shared a disk; `/git-token` couldn't scope 1:1 | **One sandbox per `(user, repo)`:** Clean isolation, 1:1 repo token binding, clean `/factory stop` |
| **Gateway-memory idle timers** | Redeploying or suspending the gateway wiped `setTimeout` handles and leaked running sandboxes | **In-sandbox 30m idle watchdog + 8h hard cap:** Sandboxes self-exit cleanly and trigger Fly `auto_destroy` regardless of gateway uptime |

Every single fix *removed* complexity while *tightening* the security boundary. That's usually the sign you're heading in the right direction.

---

## 3. High-Level System Architecture

At a high level, the entire factory consists of **two Fly.io apps** (`factory-gateway` and `factory-sandbox`), **one GitHub App**, and **your model providers** (OpenRouter and/or OpenCode Zen).

![System architecture and network boundaries]({{site.baseurl}}/images/factory-architecture.svg)

Look at the network boundaries in the diagram above — colour marks the role of each layer:
- **Blue (Input Channels):** GitHub webhooks (`issue_comment` and inline `pull_request_review_comment`), plus optional stateless Slack (HTTP Events API) and Email (Postmark) adapters.
- **Terracotta (Your Fly.io Org):** Only `factory-gateway` has a public HTTPS endpoint. `factory-sandbox` has **no public IP** — all communication between the gateway and sandboxes happens exclusively over **Fly 6PN** (Fly's private IPv6 WireGuard mesh).
- **Teal (Model Providers):** Sandboxes never talk to OpenRouter or OpenCode Zen directly. Every model request routes back through the gateway's `/llm/*` proxy over 6PN.

### Component Reference Blueprint

| Component | Runs as | Responsibilities | Can reach |
| :--- | :--- | :--- | :--- |
| **GitHub App (`factory`)** | Installed only on your account/org | Sends `issue_comment` & `pull_request_review_comment` webhooks; mints 1-hour installation tokens (`Workflows: disabled`) | Gateway's `/webhook/github` |
| **Gateway (`factory-gateway`)** | 1 Fly Machine (`shared-cpu-1x`, 512 MB), **no volume**, `auto_stop_machines = "suspend"` | Webhook signature verification, immediate `202` + `:eyes:` ack, per-issue lock, default-branch `factory.yml` auth, sandbox lifecycle, `/git-token`, `/llm/*` reverse proxy, PR creation | GitHub API, Fly Machines API, OpenRouter, OpenCode Zen, sandboxes over 6PN |
| **Sandbox (`factory-sandbox`)** | **No public IP**; 1 ephemeral Fly Machine per `(user, repo)`, `performance-2x` (4 GB), `auto_destroy = true` | Runs `opencode serve` behind a 30m idle / 8h hard-cap watchdog; blobless clones in `/work/<owner>/<repo>/<issue>` | Gateway over 6PN (`/git-token`, `/llm/*`), GitHub over HTTPS |
| **Fly Registry** | `registry.fly.io/factory-sandbox:latest` | Holds the non-root sandbox image (OpenCode, `git`, Node, Python + `uv`, `ripgrep`, watchdog) | — |

---

## 4. The Stateless Trust & Credential Boundary

The hardest part of going **100% stateless** isn't dropping SQLite — it's answering this question:

> *If the gateway has no database and auto-suspends (or redeploys) while a sandbox is still warm, how does it remember which `FACTORY_NONCE` maps to which repo, or what `OPENCODE_SERVER_PASSWORD` that warm sandbox expects?*

If you keep those in an in-memory `Map`, the very first gateway restart or suspend breaks every running sandbox. Instead, we solve it purely with HMAC cryptography:

![Stateless trust and credential boundary]({{site.baseurl}}/images/factory-security-boundary.svg)

Here is how the two capabilities work with **zero disk state**:

1. **`FACTORY_NONCE` is a compact, HMAC-signed capability token:**
   ```
   base64url({ sid, u, r: "owner/repo", i: installationId, exp }) + "." + HMAC_SHA256(FACTORY_SIGNING_SECRET)
   ```
   When a sandbox calls `POST /git-token` or `ALL /llm/*` over 6PN, the gateway verifies the HMAC signature and expiry statelessly in microseconds. `/git-token` reads `r: "owner/repo"` directly from the verified token and mints a 1-hour GitHub installation token scoped strictly to that single repository with `contents: write` only.

2. **`OPENCODE_SERVER_PASSWORD` is derived deterministically:**
   When booting a sandbox, the gateway generates a random non-secret `factory_sandbox_id` (`sid`) and stores `{ factory_user, factory_repo, factory_sandbox_id }` in Fly Machine metadata. The sandbox's Basic Auth password is never stored in metadata — it is derived via:
   ```ts
   HMAC_SHA256(FACTORY_SIGNING_SECRET, `opencode-server-password:v1:${sandboxId}`)
   ```
   When the gateway wakes from suspend or comes back from a redeploy, it queries the Fly Machines API, finds the warm machine for `(user, repo)`, recomputes the exact password in a microsecond, and reconnects over 6PN without missing a beat.

### Identity & Secrets Matrix

| Credential | Stored in | Readable by | Lifetime / Scope |
| :--- | :--- | :--- | :--- |
| GitHub App private key & webhook secret | Fly secrets (`factory-gateway`) | Gateway only | Until rotated in GitHub |
| `FACTORY_SIGNING_SECRET` (HMAC master key) | Fly secrets (`factory-gateway`) | Gateway only | Until rotated |
| `FLY_API_TOKEN` | Fly secrets (`factory-gateway`) | Gateway only | Scoped strictly to `factory-sandbox` app |
| `OPENROUTER_API_KEY` | Fly secrets (`factory-gateway`) | Gateway only | Spend-capped in OpenRouter |
| `FACTORY_NONCE` | Sandbox Machine env | That sandbox & gateway | 8h cap; valid only over 6PN |
| Repo Git token (`contents: write`) | Nowhere (returned to git credential helper) | Sandbox (per git op) | 1 hour, 1 repo, no `workflows: write` |

---

## 5. Onboarding Repos: The Default-Branch Invariant

Onboarding a new repository takes zero changes to the factory itself. You install the GitHub App on the repo and commit `.github/factory.yml` to the **default branch**:

```yaml
# .github/factory.yml on the repo's default branch
users:
  - github: alice
  - github: bob
model: openrouter/deepseek/deepseek-v4.1-flash
verify: uv run --extra test pytest
```

Notice the two security-sensitive fields: `users:` (who can trigger work) and `verify:` (a shell command executed before opening a PR).

To prevent a malicious PR from tampering with either field, the gateway enforces the **default-branch invariant**: on every single webhook, `.github/factory.yml` is fetched via the GitHub API with `ref: default_branch` — never from a PR or topic branch. On top of that, the gateway verifies that the GitHub commenter has `write` or `admin` collaborator permission on the repository.

---

## 6. End-to-End Request Lifecycle (20 Steps, 4 Phases)

Let's trace what happens from the second a developer comments `/factory fix the flaky date test` on issue `#42` to the moment the PR is merged and the sandbox cleans itself up:

![End-to-end 20-step request lifecycle]({{site.baseurl}}/images/factory-sequence.svg)

A few implementation details worth highlighting in that flow:

### Immediate `202 Accepted` + Per-Issue Lock
GitHub webhooks time out after 10 seconds, while booting a sandbox and running an agent turn takes much longer. The gateway verifies `X-Hub-Signature-256` with `crypto.timingSafeEqual`, immediately returns **`202 Accepted`**, posts a `:eyes:` reaction on the comment for instant human feedback, and dispatches the actual work asynchronously under a per-issue async mutex (`owner/repo#42`) so rapid follow-up comments serialize cleanly instead of clobbering git state.

### The In-Sandbox 6PN Supervisor (`idle-watchdog.mjs`)
Inside `factory-sandbox`, a tiny zero-dependency Node.js proxy listens on `[::]:4096` (dual-stack IPv6 for Fly 6PN) and forwards OpenCode API traffic to `opencode serve` on `127.0.0.1:4097`. Putting this thin supervisor in front of OpenCode gives us three huge wins:
1. **In-flight-aware idle tracking:** It counts active HTTP requests, so a 10-minute test suite never gets killed mid-turn. Once 30 minutes pass with zero activity (or at the 8-hour hard cap), it gracefully stops `opencode` and exits `0` → Fly's `auto_destroy` immediately removes the machine.
2. **Deterministic workspace prep (`POST /_factory/prepare`):** Instead of burning LLM tokens asking the agent to clone the repo, the gateway calls `/_factory/prepare`, which runs a strict, regex-validated `git clone --filter=blob:none` into `/work/<owner>/<repo>/<issue>` and checks out `factory/issue-<n>`.
3. **Deterministic verification (`POST /_factory/verify`):** On `/factory open PR`, the gateway executes the default-branch `verify:` command, pushes `HEAD`, and opens the PR itself via the GitHub App token (`Closes #<n>`, requester attribution, `Co-authored-by` trailer).

### Supported Commands

| Command | Effect |
| :--- | :--- |
| `/factory <task>` | Start or continue work on an issue, PR conversation, or **inline PR review comment** (automatically includes file path, line number, and `diff_hunk`) |
| `/factory open PR` | Run default-branch `verify:` command, push `factory/issue-<n>`, and open (or update) the Pull Request |
| `/factory model <id>` | Switch the model for this issue (validated against `ALLOWED_MODELS` in both the command handler and `/llm/*` proxy) |
| `/factory stop` | Immediately stop and destroy your `(user, repo)` sandbox without waiting for the 30m idle timer |
| `/factory help` | Print available commands and allowed models |

---

## 7. Battle-Testing It Live: 3 Production Gotchas We Caught

After writing a 15-test Vitest suite covering webhook signatures, nonce expiry, per-issue locks, `/git-token`, `/llm/*` model enforcement, rate limiting, and inline PR review comments, we deployed both apps to Fly.io and ran our first live test against a real Python repo.

Almost everything clicked on the first run — the suspended gateway woke in **618ms**, reacted with `:eyes:`, booted a 6PN sandbox, minted a 1-hour repo token, and blobless-cloned the repository.

Then reality gave us **three classic infrastructure lessons** you only learn by shipping:

### Gotcha #1: Fly's `FlyV1` Macaroon Tokens Reject `Bearer `
To enforce least privilege, we minted a Fly token scoped *only* to the sandbox app (`fly tokens create deploy -a factory-sandbox`). Unlike older `fo1_...` tokens, `fly tokens create` returns a macaroon starting with `FlyV1 fm2_...`.

Sending `Authorization: Bearer FlyV1 ...` to `api.machines.dev` fails with `401`. `FlyV1` tokens expect `Authorization: FlyV1 ...` directly:

```ts
const authHeader = this.config.flyApiToken.startsWith('FlyV1 ')
  ? this.config.flyApiToken
  : `Bearer ${this.config.flyApiToken}`;
```

### Gotcha #2: Shared Cloud Egress IPs & Free-Tier Rate Limits
On our first live turn, the sandbox routed through `/llm/zen` to OpenCode Zen's anonymous free tier and immediately hit an IP-level free usage limit from Fly's shared egress IP.

Because our gateway already held a spend-capped `OPENROUTER_API_KEY`, switching `.github/factory.yml` to `openrouter/deepseek/deepseek-v4.1-flash` routed straight through `/llm/openrouter` with zero sandbox rebuilds.

### Gotcha #3: OpenCode's Hours-Long `retry` Backoff Loop
This was the sharpest catch of the entire build. After switching models and commenting again on the same issue, the gateway logged `sendPrompt ... reused=true` — and then sat completely silent.

Inspecting `GET /session/status` inside the sandbox revealed why:

```json
{
  "ses_example123": {
    "type": "retry",
    "attempt": 1,
    "message": "Free usage exceeded",
    "next": 1795910400803
  }
}
```

When the *first* turn hit the upstream quota error, OpenCode placed that session into an automatic `retry` state scheduled **hours in the future**, blocking every subsequent message sent to the same session!

The permanent fix was 15 lines in our sandbox client: before calling `POST /session/{id}/message`, check `GET /session/status` — if the reused session is stuck in `type === "retry"`, call `POST /session/{id}/abort` first to clear the stale backoff loop. We also updated our response parser to surface `info.error` directly as a GitHub comment instead of silently swallowing upstream model errors.

On the very next comment, the gateway reconnected to the warm sandbox across a fresh redeploy, proxied three `200 OK` OpenRouter calls through `/llm/openrouter`, and posted a complete, 3,650-character analysis of the repository straight back onto the GitHub issue.

---

## 8. Threat Model & Mitigations

Because public repositories allow *anyone* on the internet to write issue or PR text, **prompt injection** is the #1 threat to design around:

| Risk | Mitigation |
| :--- | :--- |
| **Stranger triggers the factory** | Only users listed in default-branch `.github/factory.yml` *with repo write access* are served; GitHub App installs only on your account |
| **PR tampers with `users:` or `verify:`** | Gateway always reads `.github/factory.yml` from `ref: default_branch` |
| **Cross-repo data leak** | One sandbox per `(user, repo)` isolates filesystems and binds `/git-token` 1:1 to a single repo |
| **Agent exfiltrates LLM key or calls expensive models** | Zero LLM keys in sandbox; `/llm/*` proxy enforces `ALLOWED_MODELS` and per-user rate limits at the network boundary |
| **Prompt injection pushes malicious code or CI workflows** | Repo token is 1-hour `contents: write` on 1 repo; `workflows: write` is disabled; default branch is protected; gateway (not agent) opens PRs |
| **Gateway restart leaks sandboxes** | In-sandbox 30m idle watchdog + 8h hard cap guarantees `auto_destroy` independent of gateway uptime |
| **Free models log prompts** | Use free tiers only on public open-source repos; route private repos to paid models with zero-retention policies |

---

## 9. Sizing, Cost & What's Next

Fly.io bills machines per second while running:

| Component | Sizing | Approximate Cost |
| :--- | :--- | :--- |
| **Gateway (`factory-gateway`)** | `shared-cpu-1x`, 512 MB, no volume, `auto_stop_machines = "suspend"` | **~$0/month idle**; pennies at light use |
| **Sandbox (`factory-sandbox`), active** | `performance-2x`, 4 GB (builds & test suites need real CPU) | **~$0.09 / hour** while running |
| **Sandbox, after 30m idle or `/factory stop`** | Destroyed via `auto_destroy` (no stopped-rootfs charge) | **$0** |
| **Typical solo usage (2h/day, 22 days)** | 44 sandbox hours | **~$4 / month total** |

From this foundation, the next incremental pieces fit in without adding any new infrastructure:
- **Slack HTTP Events API (`POST /webhook/slack`):** Stateless thread mapping via Slack message `metadata` on the bot's first reply.
- **Optional Git HTTP smart proxy:** Replace `/git-token` with a thin 6PN Git HTTP proxy on the gateway that injects the GitHub token in transit and rejects pushes to any ref other than `refs/heads/factory/issue-<n>` — bringing GitHub tokens inside the sandbox all the way down to zero as well.

---

## Closing Thought

Infrastructure is the quiet backbone of every good software system. When I started designing this factory, my instinct was the usual developer reflex: *spin up a small database, attach a volume, add a background worker, build a key-provisioning service.*

Every time I challenged one of those pieces and asked *"what if we just deleted this?"*, the system didn't get weaker — it got **simpler, safer, cheaper, and easier to reason about**. No database to migrate. No volumes to babysit. No LLM keys inside untrusted sandboxes. And when something unexpected *did* happen in production (like OpenCode's retry loop), the surface area was small enough that we spotted the root cause and shipped a permanent fix in ten minutes.

If you're building agent infrastructure of your own, start by seeing how much state you can delete. You might be surprised how little is actually left.
