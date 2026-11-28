---
title: "Blueprint: Building a Zero-Key, Stateless Software Factory on Fly.io and GitHub"
layout: post
published: true
---

There is an old rule in systems engineering that I keep relearning the hard way: **the best way to make a system reliable is to delete half of its moving parts before you write a single line of code.**

If you want a self-hosted *software factory* for yourself or a small open-source team, it's tempting to reach for Kubernetes, Redis queues, a Postgres database, and a dedicated secret-provisioning service. You don't need any of that. With two small Fly.io apps, a GitHub App, and a few deliberate security boundaries, you can comment `/factory fix the flaky date test` on a GitHub issue, watch an isolated coding agent spin up, run your test suite, push a branch, and open a Pull Request for human review.

And when nobody is using it? **It costs effectively $0/month.**

This post is the complete architectural blueprint for that setup: how the components fit together, how the gateway stays 100% stateless with zero database or volumes, how sandboxes run with zero LLM API keys, and a **Pitfalls to Watch Out For** section covering both the architectural traps and the real-world production gotchas we hit along the way.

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

## 2. High-Level System Architecture

The entire factory consists of **two Fly.io apps** (`factory-gateway` and `factory-sandbox`), **one GitHub App**, and **your model providers** (OpenRouter and/or OpenCode Zen).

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

## 3. The Stateless Trust & Credential Boundary

The most important design question in a stateless architecture is deceptively simple:

> *If the gateway has no database and auto-suspends (or redeploys) while a sandbox is still warm, how does it remember which `FACTORY_NONCE` maps to which repo, or what `OPENCODE_SERVER_PASSWORD` that warm sandbox expects?*

If you keep those in an in-memory `Map`, the very first gateway restart or suspend breaks every running sandbox. Instead, we solve it purely with HMAC cryptography — **zero disk state, zero database**:

![Stateless trust and credential boundary]({{site.baseurl}}/images/factory-security-boundary.svg)

Here is how the two capabilities work:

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

3. **Zero LLM keys in sandboxes via `/llm/*`:**
   Inside the sandbox, `opencode.json` points both providers back at the gateway over 6PN using `FACTORY_NONCE` as the bearer token. On every request, the gateway validates the nonce, checks the requested `model` against `ALLOWED_MODELS` (returning `403` for unlisted models), enforces per-user RPM and daily rate guardrails, injects its own `OPENROUTER_API_KEY`, and streams the response (including SSE) back to OpenCode.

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

## 4. Onboarding Repos: The Default-Branch Invariant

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

## 5. End-to-End Request Lifecycle (20 Steps, 4 Phases)

Here is the full flow from the second a developer comments `/factory fix the flaky date test` on issue `#42` to the moment the PR is merged and the sandbox cleans itself up:

![End-to-end 20-step request lifecycle]({{site.baseurl}}/images/factory-sequence.svg)

A few implementation details that make this flow rock-solid in production:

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

## 6. Threat Model & Mitigations

Because public repositories allow *anyone* on the internet to write issue or PR text, **prompt injection** is the primary threat to design around:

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

## 7. Pitfalls to Watch Out For

If you build a setup like this yourself, there are a handful of architectural traps and real-world runtime gotchas that can easily cost you an afternoon. Here are the ones worth avoiding from day one:

### Architectural Pitfalls
- **Don't pass LLM API keys into sandboxes.** It's tempting to just inject `OPENROUTER_API_KEY` into the sandbox container env. Don't — a single prompt injection in a GitHub issue can exfiltrate it or bypass your model allowlist. Proxying through `/llm/*` on the gateway takes ~100 lines of code and eliminates the entire class of risk.
- **Don't add SQLite or a persistent volume "just in case."** The moment you attach a Fly volume to your gateway, deploys get slower and state can drift. Push thread/session context into platform metadata (Slack message metadata, Fly Machine metadata, Git branches) and derive secrets via HMAC.
- **Don't share one sandbox across multiple repos.** Scoping sandboxes strictly to `(user, repo)` avoids `/work/<issue>` collisions, isolates public and private clones, and makes `/git-token` a clean 1:1 binding.
- **Don't manage idle timeouts in gateway memory.** If your gateway auto-suspends or redeploys, in-memory `setTimeout` handles vanish and sandboxes leak forever. Always put the idle watchdog *inside* the sandbox process so `auto_destroy` fires reliably regardless of gateway uptime.
- **Don't use Slack Socket Mode if you want $0 idle.** Persistent WebSockets keep your gateway awake 24/7. Use Slack's HTTP Events API over the same public HTTPS URL you already expose for GitHub webhooks.

### Real-World Production Gotchas
- **Fly's `FlyV1` macaroon tokens reject `Bearer `.** When you mint a least-privilege app-scoped token (`fly tokens create deploy -a factory-sandbox`), Fly returns a macaroon starting with `FlyV1 fm2_...`. Sending `Authorization: Bearer FlyV1 ...` to `api.machines.dev` returns `401`. Send `Authorization: FlyV1 ...` directly:
  ```ts
  const authHeader = this.config.flyApiToken.startsWith('FlyV1 ')
    ? this.config.flyApiToken
    : `Bearer ${this.config.flyApiToken}`;
  ```
- **Shared cloud egress IPs hit anonymous free-tier limits fast.** Cloud egress IPs are shared across many tenants, so unauthenticated free model endpoints can hit IP-level quota limits on your very first call. Keeping a spend-capped `OPENROUTER_API_KEY` on the gateway gives you reliable fallback models (like `openrouter/deepseek/deepseek-v4.1-flash` or `openrouter/openrouter/pareto-code`) with zero sandbox changes.
- **OpenCode can park a session in an hours-long `retry` loop.** If an upstream model returns a quota or rate-limit error, OpenCode may leave that session in `type: "retry"` scheduled hours in the future — silently blocking any new prompt sent to the reused session, even after you switch models! Before calling `POST /session/{id}/message`, check `GET /session/status`: if `status[sessionId]?.type === "retry"`, call `POST /session/{id}/abort` first to clear the stale backoff loop. Also make sure your response parser checks `info.error` and posts upstream model errors back to the issue instead of swallowing them.

---

## 8. Sizing, Cost & Optional Extensions

Fly.io bills machines per second while running:

| Component | Sizing | Approximate Cost |
| :--- | :--- | :--- |
| **Gateway (`factory-gateway`)** | `shared-cpu-1x`, 512 MB, no volume, `auto_stop_machines = "suspend"` | **~$0/month idle**; pennies at light use |
| **Sandbox (`factory-sandbox`), active** | `performance-2x`, 4 GB (builds & test suites need real CPU) | **~$0.09 / hour** while running |
| **Sandbox, after 30m idle or `/factory stop`** | Destroyed via `auto_destroy` (no stopped-rootfs charge) | **$0** |
| **Typical solo usage (2h/day, 22 days)** | 44 sandbox hours | **~$4 / month total** |

Because the core is stateless and HTTP-driven, adding more channels or tighter isolation doesn't require changing the foundation:
- **Slack HTTP Events API (`POST /webhook/slack`):** Store `owner/repo#issue` in Slack's native message `metadata` on the bot's first thread reply — zero database needed.
- **Optional Email adapter (`POST /webhook/email`):** Accept inbound mail only when DKIM and SPF pass for a listed sender, and encode thread context in an HMAC-signed `reply-to` address.
- **Optional Git HTTP smart proxy:** Replace `/git-token` with a thin 6PN Git HTTP proxy on the gateway that injects the GitHub token in transit and rejects pushes to any ref other than `refs/heads/factory/issue-<n>` — bringing GitHub tokens inside the sandbox all the way down to zero as well.

---

## Closing Thought

Infrastructure is the quiet backbone of every good software system. When designing agent infrastructure, the default reflex is to add more boxes: a small database, a persistent volume, a background job queue, a key-provisioning service.

Every time you challenge one of those boxes and ask *"what if we just didn't have this?"*, the system gets **simpler, safer, cheaper, and easier to reason about**. No database to migrate. No volumes to babysit. No LLM keys inside untrusted sandboxes. And when something unexpected happens in production, the surface area is small enough that you can trace the entire path from webhook to sandbox in minutes.

If you're building your own software factory, start by seeing how much state you can delete. You might be surprised how little is actually left.
