# AURIX BRIDGE — ARCHITECTURE V3.3
## Security-First, Zero-Additional-Spend, Three-Identity, Evidence-Gated Engineering Orchestration

> ## REVIEW DRAFT — NOT APPROVED FOR IMPLEMENTATION
>
> - **No implementation authorization is granted** by this document.
> - **No provider authentication or provider requests are authorized.**
> - **No software installation or local execution is authorized.**
> - **No trading integration or trading execution is authorized.**
> - **Claude and Codex must independently review the exact same V3.3 commit before any phase decision.**
> - No phase (0, 0.5, 0.9, 1 or later) is authorized by this document. Each phase requires its own explicit, separate decision by the human user.

**Version:** 3.3
**Status:** Independent-review draft — NOT approved for implementation
**Base document:** `AURIX_BRIDGE_ARCHITECTURE_V3.2.md` at commit `79e4d49a0ed64b3755eb2907d4c8c77564a1b86c` (branch `architecture/v3.2-review`)
**Branch:** `architecture/v3.3-review`
**Target platform:** Windows 11 — edition, build and security capabilities NOT yet verified on the actual machine
**Target hardware (user-reported, not locally verified):** 16 GB RAM, Intel Core i5-1235U, Intel integrated graphics
**Coordinator language:** Python
**Additional AI spending permitted:** €0
**Trading integration:** Prohibited

---

# 0. Revision purpose, sources and decision rules

## 0.1 Purpose

V3.3 reconciles the two independent security reviews of the exact V3.2 commit and converts their findings into explicit design requirements, verification tests and phase gates. It also makes three decisions that V3.2 left open:

1. A concrete **three-identity Windows model** (primary coordinator, provider agent, executor) with a defined communication matrix (§4).
2. An explicit **human-approval threat-model decision** on same-user malware (§3.3, §15).
3. A **privileged-helper architecture** for cross-identity supervision, separated from the never-elevated coordinator (§11.5).

Everything in this document is a **design requirement**. Nothing in it has been implemented or tested. No security property described here may be claimed as achieved until the named test has passed on the actual target machine and the evidence has been reviewed by the human user (§19, §20).

## 0.2 Source documents used for this revision

| Source | Identity | How it was used |
|---|---|---|
| V3.2 architecture | `AURIX_BRIDGE_ARCHITECTURE_V3.2.md` @ `79e4d49a0ed64b3755eb2907d4c8c77564a1b86c` | Complete base text; all V3.2 requirements carried forward unless explicitly strengthened. |
| Claude V3.2 review | Verdict APPROVED WITH CONDITIONS; findings V32-01 (Critical), V32-02, V32-03, V32-04 (High), V32-05, V32-06, V32-07 (Medium), V32-08, V32-09 (Low); plus prior-finding status V31-04 and V31-15 PARTIALLY RESOLVED | Complete report supplied by the user in the review session. Not committed to this repository. |
| Codex V3.2 review | Verdict APPROVED WITH CONDITIONS; findings V32-H01 (High), V32-M01, V32-M02, V32-M03 (Medium); 0 Critical, 0 Low; plus prior-finding status V31-H4, V31-M1, V31-M5 PARTIALLY RESOLVED | Complete report supplied by the user in the review session. Not committed to this repository. |

**Traceability note:** neither review report is committed to the repository. Codex noted that it could not map Claude's individual finding IDs because V3.2 contained only a summary. To make future reviews verifiable, the user may wish to commit both complete V3.2 review reports alongside this document (a separate decision; not done by this revision).

## 0.3 Finding identifiers

Both reviews used the prefix `V32-`. To avoid ambiguity this document uses:

- **C-V32-01 … C-V32-09** — Claude V3.2 findings.
- **X-V32-H01, X-V32-M01 … X-V32-M03** — Codex V3.2 findings (original IDs V32-H01, V32-M01–M03).
- **C-V31-xx / X-V31-xx** — prior V3.1 findings carried forward as partially resolved.

## 0.4 How reviewer disagreements are handled

Disagreements are recorded in §23, not resolved by vote or by choosing the lower label. The rule is unchanged from V3.2 §0.1: **a scenario identified by either reviewer as capable of executing code as the primary user, exposing credentials, incurring charges, or reaching trading systems is release-blocking for the affected capability regardless of its severity label.**

## 0.5 Release-blocking conditions

The following conditions block the affected capability until the named tests pass (test IDs in §19):

| # | Release-blocking condition | Blocks | Tests |
|---|---|---|---|
| RB-1 | Agent or executor processes can interact with the primary interactive desktop, clipboard or screen | All agent/executor process execution | T05 |
| RB-2 | Agent-controlled repository content or Git configuration can reach primary-identity execution | Artifact ingestion, integration | T07, T08, T09 |
| RB-3 | Coordinator writes into agent-influenced paths can be redirected (junction/reparse/TOCTOU) | Workspace provisioning, any coordinator write | T06 |
| RB-4 | Agent can modify provider billing, authentication, permission configuration, binaries or runtimes | Provider dispatch | T11, T12 |
| RB-5 | Project-controlled execution surfaces (hooks, helpers, skills, extensions, plugins, MCP, custom agents) can run unapproved code | Provider dispatch in any repository | T13 |
| RB-6 | Provider credentials readable or exportable by untrusted commands | Provider-launched command execution, writing | T14 |
| RB-7 | Uncertain process ownership, duplicate dispatch, unverified termination or budget-slot leakage | Retry, handoff, any second launch | T16, T17, T18, T19 |
| RB-8 | Executor can reach provider credentials, or provider agent can run code in the executor workspace | Build/test execution | T03, T04 |
| RB-9 | Agent or executor identity can access approval storage, approval IPC or the privileged helper control channel | Phase 3 | T22, T23, T24 |
| RB-10 | Network egress policy not enforced and residual risk not explicitly accepted for the task's data class | Data-bearing automated tasks | T20, T21 |
| RB-11 | Approval threat-model decision not recorded and accepted by the user | Phase 3 | T24, gate G3 |

## 0.6 Design principles

1. Python is the single coordinator and policy authority. **The coordinator never runs elevated.**
2. V2, V3.0, V3.1 and V3.2 remain preserved and unchanged.
3. No paid API, pay-as-you-go, credit purchase, automatic top-up, overage or silent paid fallback.
4. Subscription access is not assumed to authorize third-party orchestration.
5. Provider credentials are never copied, extracted, brokered or shared between identities.
6. No trading account, Pocket Option, browser trading session, Telegram trading bot, trading credentials, production trading database or trade-execution path may be connected.
7. No agent or executor can approve work or reach approval storage or approval IPC.
8. Every agent-writable or executor-writable path is untrusted input. The coordinator never runs Git or repository tooling inside one, never follows links inside one, and never writes through one.
9. Agent workspaces are fresh, independent clones or plain exports — never Git worktrees of a coordinator-owned repository, never reused.
10. No second writer starts until the previous attempt is proven stopped and reconciled.
11. Provider-internal usage is bounded only where the adapter can enforce or observe it; otherwise the route is disabled or manual-only.
12. Unknown, stale, contradictory or undemonstrated security, billing, eligibility or test state means **disabled**.
13. The manual-adapter MVP is a planned, legitimate outcome — not a failure.
14. Dashboard, broad debate, free-hosted backups and general-purpose model routing remain deferred.

---

# 1. Purpose and scope

AURIX Bridge is intended to coordinate eligible AI tools as a local-first engineering team, reducing manual prompt copying while preserving human authority, provider terms, zero-spend controls, security boundaries and reliable recovery.

Potential future capabilities (none authorized):
- Assign bounded engineering tasks.
- Collect structured progress and evidence.
- Request independent review.
- Preserve disagreements rather than decide by majority vote.
- Pause safely on quota, authentication, policy, process or billing uncertainty.
- Prepare handoff packages for a different eligible provider.
- Maintain an auditable record of decisions, attempts and artifacts.

The Bridge is an engineering coordinator, not an autonomous authority. Agent-generated plans, commands, code, tests, usage statements and completion claims are untrusted proposals until checked by coordinator policy and, where required, by the human user.

---

# 2. Non-negotiable constraints

## 2.1 €0 additional AI spend — fail-closed dispatch

The permitted additional AI expenditure is **€0**. This is a strict policy objective. The Bridge cannot technically control every charge inside an external provider account; its guarantee is limited to controls it can enforce and settings that have been independently verified.

The Bridge must never:
- Use paid API fallback or pay-as-you-go inference.
- Purchase credits or trigger top-ups.
- Switch silently to a different credential, account or billing mode.
- Treat unknown quota, billing, overage, account eligibility or provider state as free.
- Dispatch when an overage/credit/top-up setting is unknown, stale, expired or changed.
- Reset any task budget on retry, handoff or provider change.
- Rotate accounts or credentials to evade provider limits.
- Assume a provider's application UI toggle controls a separate CLI's own credit setting.
- Treat a Bridge process-launch count as provider usage, or an agent's statement about usage as evidence.
- Claim that local cancellation reverses provider-side usage.

### 2.1.1 Dispatch contract

A provider may receive a new task only when **all** are true:
1. Exact adapter, executable path and authentication route are documented and approved (§5).
2. Current official terms permit the intended use, with dated primary-source evidence.
3. The user's exact account and plan eligibility are verified.
4. Billing, overage, credit and top-up controls are verified as compatible with €0 additional spend.
5. Provider binaries, runtimes, scripts and billing/permission-relevant configuration are protected from agent modification and pass integrity checks (§6).
6. Project-controlled execution surfaces are closed for this provider (§6.4).
7. A current user attestation exists and has not expired.
8. Quota/availability evidence meets the provider's recorded evidence standard (§2.1.3).
9. The task's data classification is allowed for that provider and for the enforced network policy (§13).
10. Task, invocation, time, input and output budgets have remaining capacity, **and an invocation slot can be reserved atomically (§2.1.4)**.
11. The adapter can enforce its required per-invocation limits, or the route is marked ineligible.

If any check is false, unknown, stale, contradictory or unavailable: **block new dispatch and pause.**

### 2.1.2 Attestation and revalidation

The evidence record identifies provider, account type (never credentials), exact route, billing/overage/top-up settings, official policy links, date checked, checker, expiry/recheck date and unresolved uncertainty. The initial expiry interval must be approved by the user before implementation. Revalidate before each new session and after any provider, account, settings, binary or configuration change.

### 2.1.3 Evidence when provider quota is not queryable

Do not invent a numeric remaining-quota value. The Phase 0 provider record must state exactly what evidence exists:
- Provider-exposed structured quota/status, if officially available.
- Account, billing, overage and top-up setting evidence.
- Observed provider limit/error events (trusted only from an agent-immutable binary, §6.1).
- User attestation and timestamp.
- Whether provider-internal usage is opaque.

If usage is opaque, only a route with independently verified hard no-overage controls and explicit user acceptance of that limitation may be considered. If billing risk cannot be bounded, the provider remains disabled.

### 2.1.4 Atomic invocation-slot reservation (resolves X-V32-M03)

1. An invocation slot is **reserved in the same SQLite transaction** that writes the `DISPATCH_INTENT` event. If either write fails, neither is committed and no process is launched.
2. The reservation decrements the task's remaining invocation budget, the global daily ceiling, and (if applicable) the per-provider ceiling.
3. A reserved slot is **released only** when recovery proves that no provider invocation could have started (for example, the launcher never received the dispatch nonce and the helper confirms no process with that nonce ever existed).
4. Any ambiguous outcome — crash after intent commit, after launch, before PID persistence, after provider response before result persistence — **consumes the slot** until reconciliation, and the attempt is `UNKNOWN/BLOCKED`.
5. Retries and handoffs draw from the same task-wide budget. No budget is ever reset or replenished by a handoff, retry or provider change.
6. Bridge launch counts, provider-reported usage, and agent-claimed usage are stored in **separate fields** and never summed or substituted.

## 2.2 Trading separation (absolute)

AURIX Bridge must remain separate from AURIX Trading.

Prohibited connections and capabilities:
- Pocket Option website, API, browser session or account.
- Trading account credentials, cookies or session data.
- Telegram trading-bot accounts, groups, signals, Telegram Desktop profile data or credentials.
- Trade execution, order placement or live trade decisions.
- Trading-session control.
- Production trading databases or logs containing trading secrets.

Controls:
- Agent and executor identities run in non-interactive sessions with no access to the primary desktop, clipboard, screen or input (§11.2).
- NTFS ACLs deny agent and executor identities access to the primary profile, browser profiles, Telegram Desktop data, AURIX folders and trading data (§4).
- The Bridge contains no client for any trading system; this is verified by dependency and code review.
- No trading credentials or trading data ever enter an agent context, environment or workspace.

Any future AURIX software-engineering work requires a separately authorized, isolated development copy that:
- Is created specifically for that authorization, specifying repository, branch, allowed paths and permitted actions.
- Passes a secret scan and a trading-configuration check (no Pocket Option, Telegram bot, broker or trading-credential configuration, endpoints or tokens) **before** any agent access.
- Contains no production data and no execution capability.

No default access is granted.

## 2.3 Human authority

The human user is the sole authority for:
- Enabling a provider/authentication route.
- Changing spending or data policy.
- Approving task plans that create writing/build/test work.
- Enabling a writing phase.
- Approving exact protected actions.
- Advancing or revoking a phase gate.
- Accepting a documented residual risk (for example §3.3, §13.4).

Agents may propose tasks and approvals; they cannot grant them, change policy, modify approval storage or grant themselves permissions.

---

# 3. Threat model

## 3.1 Assets

- Primary user profile, browser profiles, Telegram Desktop data, trading credentials and sessions.
- AURIX repositories and data.
- Bridge approval store, event store, policy configuration and backups.
- Provider credentials held by the provider-agent identity.
- Provider account billing state (overage, credits, top-up).
- Source code and task data sent to providers.
- Integrity of integrated changes.

## 3.2 Actors and trust levels

| Actor | Trust | Notes |
|---|---|---|
| Human user at the primary interactive desktop | Trusted authority | Sole approver. |
| Coordinator (primary identity, non-elevated) | Trusted code, untrusted inputs | Never executes agent content. |
| Privileged helper (§11.5) | Trusted, minimal, high-value | Fixed operations only. |
| Provider CLI process (provider-agent identity) | Untrusted | May be prompt-injected; may be compromised by repository content. |
| Commands launched by the provider CLI | Untrusted | Same identity as provider CLI unless the provider's sandbox is proven. |
| Executor processes (executor identity) | Untrusted | Run agent-written code. |
| Repository content, agent output, pasted manual responses | Untrusted data | Never instructions. |
| Provider services | External | Terms, billing and data policies verified per provider. |
| Malware running as the primary user | **Out of scope — see §3.3** | Consequence explicitly stated. |

## 3.3 Decision: same-user malware (resolves X-V32-M01, C-V32-07 threat-model part)

**Decision proposed by V3.3 for user acceptance:** malware or any untrusted code running as the **primary Windows user** is **outside the threat model** of the AURIX Bridge MVP.

Stated consequences (must be accepted explicitly by the user at gate G3, §20):
- **Compromise of the primary account defeats approval integrity.** Such code can write the approval store, automate the approval console, replay or forge approvals, alter coordinator policy and read the primary profile.
- Approval protections in §15 are designed to protect against the **provider-agent and executor identities**, not against the primary account.
- Because this assumption is load-bearing, the Bridge itself must never create a path by which agent-written content executes as the primary user. Therefore:
  - The coordinator never executes, imports, builds, tests or opens agent content with tooling that can execute it (§12).
  - Integrated patches touching auto-executing file classes are rejected by default (§12.6).
  - The Bridge never runs integrated content as the primary user; the user is warned that opening integrated repositories in tools that execute workspace configuration (editors with workspace tasks, package managers, test runners) runs that content as the primary user.

**If the user does not accept this decision**, same-user malware is in scope and Phase 3 remains disabled until a separate trusted user-presence factor that agent and executor processes cannot invoke (for example a Windows Hello verification bound to the action digest) is designed, reviewed and tested (T24-B). No such mechanism is designed in V3.3.

---

# 4. Three-identity Windows architecture (resolves C-V32-02; supports X-V32-H01)

## 4.1 Identities

| Identity | Purpose | Account type | Holds provider credentials | Runs untrusted code |
|---|---|---|---|---|
| **P — Primary** | Human user; coordinator; approval CLI; approval/event store | Existing standard user account (the coordinator process is never elevated) | No (Bridge never handles provider credentials) | **Never** |
| **A — Provider agent** | Runs one approved provider CLI against a fresh attempt workspace | Dedicated local standard (non-admin) account | Yes — its own provider sign-in only, established through an official flow | Only if the provider's command execution is proven contained (§14.1); otherwise command execution is disabled for that provider |
| **E — Executor** | Runs builds/tests on coordinator-produced snapshot copies | Dedicated local standard (non-admin) account | **No** — must never be able to read A's credentials | Yes (agent-written code) |
| **H — Privileged helper** (§11.5) | Cross-identity process enumeration/termination, persistence inspection | Windows service running as a dedicated service identity with only the privileges it needs (minimum required privilege to be determined in Phase 0) | No | Never |

If separation of P, A and E (and the helper channel) cannot be demonstrated on the actual machine, **writing and automated execution remain disabled**. There is no same-user fallback and no two-identity fallback for build/test execution.

## 4.2 Filesystem layout and ACLs

All Bridge paths live on a local NTFS volume, outside OneDrive-synchronized folders.

| Path (illustrative) | Owner | P | A | E | H |
|---|---|---|---|---|---|
| `BridgeRoot\state\` (SQLite DB, WAL, event log, approvals, policy) | P | Full | **Deny** | **Deny** | Deny |
| `BridgeRoot\backups\` | P | Full | Deny | Deny | Deny |
| `BridgeRoot\staging\` (coordinator-owned immutable snapshots, validated artifacts) | P | Full | Deny | Deny | Deny |
| `BridgeRoot\attempts\` (parent of attempt workspaces) | P | Full | **List only, no create/delete** | Deny | Read |
| `BridgeRoot\attempts\<attempt-id>\work\` | P creates; A granted Modify after creation | Read (via safe handles only) | Modify (this attempt only) | Deny | Read |
| `BridgeRoot\attempts\<attempt-id>\outbox\` | P creates; A granted create-file in this directory only | Read (single-file protocol, §12.4) | Write one file | Deny | Read |
| `BridgeRoot\exec\` (parent of executor runs) | P | Full | Deny | List only | Read |
| `BridgeRoot\exec\<run-id>\` | P creates; E granted Modify after creation | Read (safe handles only) | Deny | Modify (this run only) | Read |
| `BridgeRoot\reference\<task-id>\` (prior-attempt reference material, read-only copies) | P | Full | Read (only when explicitly attached to a RunSpec) | Deny | Read |
| Provider binaries/runtimes/scripts (§6.1) | Administrators | Read/Execute | Read/Execute | Deny unless explicitly required | Read |
| Provider managed configuration (§6.2) | Administrators | Read | Read | Deny | Read |
| A's profile (provider credentials, provider caches) | A | **Deny** (coordinator does not read A's credentials) | Full | **Deny** | Read for persistence inspection only |
| E's profile | E | Deny | Deny | Full | Read for persistence inspection only |
| Primary profile, browser profiles, Telegram Desktop data, AURIX folders, trading data | P | Full | **Deny** | **Deny** | Deny |
| Helper control channel (§11.5) | H | Connect (P only) | **Deny** | **Deny** | Full |

Notes:
- After an attempt ends and its process boundary is proven empty, the coordinator removes A's rights to that attempt's `work\` and `outbox\` (§10.3).
- ACL entries for the coordinator's own access to agent paths do not imply the coordinator may follow links there; all coordinator access to `work\`, `outbox\` and `exec\<run-id>\` uses the safe-handle rules of §12.
- Exact ACL strings and inheritance flags are a Phase 0 deliverable and are verified by T03/T04.

## 4.3 Sessions

- **P** uses the user's interactive desktop session.
- **A** and **E** run only in **non-interactive** sessions with their own window station; never on the primary desktop (§11.2).
- **H** runs as a service (session 0).
- A and E have no interactive logon right after setup, except a time-limited, user-supervised provider sign-in window for A if the provider requires an interactive flow (§11.3).

## 4.4 Network

| Identity | Default egress | Permitted |
|---|---|---|
| P | User's normal network (coordinator makes no provider requests) | — |
| A | **Deny by default** where enforceable | Narrowly defined provider endpoints recorded in the provider record (§13) |
| E | **Deny all** (builds/tests run offline against pre-staged dependencies) | Nothing by default; any exception is a named, user-approved destination per task |
| H | None required | — |

If per-identity egress cannot be enforced on the actual machine, §13.4 applies.

## 4.5 Credential boundaries

- P never reads, copies or brokers any provider credential.
- A's provider credentials are stored only where the provider's official CLI stores them, inside A's profile or A's OS credential store.
- E can never read A's profile or A's credential store (T03).
- Commands launched by A's provider CLI run as A unless the provider's own sandbox is proven to contain them (§14.1). If they run as A uncontained, **provider-launched command execution is disabled** for that provider and all build/test work goes to E.
- No credential is passed through environment variables.

## 4.6 Permitted communication matrix

| From → To | Channel | Content | Trust on receipt |
|---|---|---|---|
| P → A | Coordinator writes RunSpec and context pack into a **fresh** attempt directory using safe-write rules (§12.1); launch via helper/launcher (§11) | Data only | — |
| A → P | One file in `outbox\` (§12.4); structured event stream via launcher-captured stdout/stderr | Untrusted data | Untrusted |
| P → E | Coordinator materializes a validated snapshot into a fresh `exec\<run-id>\` using safe-write rules | Data only | — |
| E → P | One result file in the run's outbox; captured stdout/stderr | Untrusted data | Untrusted |
| A ↔ E | **None.** No shared paths, no IPC, no network path between them | — | — |
| P → H | Helper control channel (authenticated to P's SID) | Fixed operations only (§11.5) | — |
| A/E → H | **Denied** | — | — |
| A/E → approval store or approval IPC | **Denied** | — | — |

---

# 5. Provider eligibility and cost policy

## 5.1 Eligibility record

A CLI or SDK existing does not establish eligibility. For every provider, maintain a record containing:
- Official interface, version and exact executable path (admin-owned install, §6.1).
- Local installation evidence and version.
- Authentication type and exact account/plan type.
- Official terms for the exact automation pattern, with URL and date.
- Whether third-party orchestration of a consumer subscription is permitted.
- Billing, overage, credit, top-up and quota evidence; where those settings live (account UI vs CLI configuration) and whether they can be locked.
- Native Windows sandbox and command-execution behavior.
- Project-controlled execution surfaces (§6.4) and whether each can be disabled or locked.
- Whether commands, MCP servers, plugins, hooks or subagents share provider credentials.
- Internal turn/subagent controls and usage observability.
- Credential storage location (file vs OS credential store) and behavior under the chosen logon type (§11.3).
- Date checked, primary source URLs, reviewer, expiry, decision.

Decision values: ENABLED, MANUAL_ONLY, DISABLED, UNKNOWN. **UNKNOWN is not eligible.**

## 5.2 Current conservative defaults

| Candidate | V3.3 default | Gate to change |
|---|---|---|
| OpenAI Codex | **Candidate only** after exact account and local route verification | Phase 0 evidence on: Go-plan eligibility for the CLI route (reviewers disagree, §23 D-3); credit and auto-top-up controls; credential storage; Windows sandbox; execution surfaces; then Phase 0.5 |
| Claude Code (subscription) | **MANUAL_ONLY / read-only or DISABLED** | Exact permitted route and credential boundary proven; native Windows commands are unsandboxed per current documentation, so any command execution requires a proven OS boundary (WSL2 is a candidate, not an assumed fix). No SDK or API-key route as a subscription workaround |
| Gemini CLI (consumer OAuth) | **DISABLED** | Exact third-party orchestration arrangement verified as permitted. Reported: consumer access moved to Antigravity CLI on 2026-06-18; Google warns against third-party tools piggybacking on Gemini CLI OAuth |
| Antigravity CLI | **DISABLED** | Plan eligibility; quota; CLI-specific credit/overage setting located and locked against agent modification; execution surfaces; credential boundary |
| Ollama / local models | **Optional, low-risk only** (§17.2) | Benchmark and loopback/network review |
| Free hosted providers | **None pre-approved** | Named provider with verifiable free-tier, billing isolation, data-use, region, quota and no-overage evidence |

Prohibited for all providers: API pay-as-you-go, paid fallback, top-ups, overages, account rotation, credential harvesting, subscription-session brokerage and quota evasion.

## 5.3 Provider evidence register (reviewer-reported; re-verify in Phase 0)

These are leads from the V3.2 reviews, not current proof. Phase 0 must re-verify each from current primary sources and record the date.

| Claim | Reported by | Source cited | Date reported | Status |
|---|---|---|---|---|
| Claude Code on native Windows runs commands unsandboxed; sandbox runs on macOS, Linux, WSL2 | Claude, Codex | https://code.claude.com/docs/en/sandboxing | 2026-12-04 | Re-verify |
| Claude Code shell sandbox does not cover built-in file tools, hooks, MCP servers, plugin monitors or helper processes | Codex | https://code.claude.com/docs/en/sandboxing | 2026-12-04 | Re-verify |
| Claude Code managed policy: `C:\Program Files\ClaudeCode\managed-settings.json` or `HKLM\SOFTWARE\Policies\ClaudeCode` | Claude | https://code.claude.com/docs/en/managed-settings | 2026-12-04 | Re-verify |
| Claude subscription OAuth is for ordinary use; Agent SDK developers should use API keys; signing in to the unmodified CLI with one's own subscription is not prohibited; conditions apply to running Claude Code in products/services | Claude, Codex | https://code.claude.com/docs/en/legal-and-compliance | 2026-12-04 | Re-verify; exact Bridge route unresolved |
| Codex CLI credentials stored locally in a plaintext file or OS credential store | Codex | https://learn.chatgpt.com/docs/auth?surface=cli | 2026-12-04 | Re-verify |
| Codex available across ChatGPT plans including Go; CLI listed as client; subscription vs separately billed API key | Codex | OpenAI help / auth docs | 2026-12-04 | **Conflicts with next row — resolve in Phase 0** |
| Codex scripting (`codex exec`, SDK) listed for Plus, Pro, Business, Enterprise/Edu and API plans, Go not named; credits have auto top-up | Claude (secondary source only) | https://chatgpt.com/codex/pricing/ | 2026-12-04 | **Conflict — resolve in Phase 0** |
| Gemini CLI: free/AI Pro/Ultra moved to Antigravity CLI on 2026-06-18 | Claude | https://github.com/google-gemini/gemini-cli/blob/main/README.md | 2026-12-04 | Re-verify |
| Google warns against third-party tools/proxies piggybacking on Gemini CLI OAuth | Codex | Gemini CLI announcement | 2026-12-04 | Re-verify; record URL |
| Antigravity CLI has its own credit setting (`useG1Credits`), separate from the app UI toggle | Claude (secondary), Codex | Antigravity docs; Google AI Developers Forum | 2026-12-04 | Re-verify; lockability unverified |
| Windows Sandbox not supported on Windows Home | Claude (secondary) | Microsoft Learn — Windows Sandbox overview | 2026-12-04 | Re-verify against actual edition |
| SQLite WAL with `synchronous=FULL` is durable | Codex | SQLite documentation | 2026-12-04 | Re-verify |

---

# 6. Provider CLI, configuration and execution-surface integrity (resolves C-V32-03, X-V32-H01)

## 6.1 Binary, runtime and script immutability

- Each approved provider CLI, its runtime (for example `node.exe`) and its scripts/packages are installed in an **administrator-owned location** that A and E can read/execute but not modify (installed only in Phase 0.9).
- Per-user installs (for example npm global under A's profile) are **prohibited** for dispatch.
- **Self-update is disabled or controlled** by an officially supported mechanism; where no such mechanism exists, an update attempt must fail due to ACLs and must be detected. Updates are applied only by the user through Phase 0.9-style itemized administrator action, followed by re-verification of the eligibility record.
- **Pre-launch verification:** canonical path, file hash/signature, version, and for script-based CLIs the runtime executable, entry script, package version and package integrity evidence.
- **Post-launch verification:** the helper or launcher confirms the actual image path (and, where obtainable, the command line/script path) of the started process matches the approved identity. Mismatch → terminate, mark attempt `BLOCKED`, raise a review event.
- **Evidence rule:** provider events (usage, limits, errors, completion) count as evidence for §2.1 only when emitted by a process whose binary/runtime/scripts are agent-immutable and verified after launch.

## 6.2 Billing, authentication and permission configuration

- Enumerate every provider setting that affects billing, credit overage, top-up, authentication precedence, tools, permissions, sandbox mode and update behavior.
- Enforce critical settings through **administrator-owned managed policy** or administrator-owned read-only files where the provider supports that model.
- Configuration files that the provider reads from A's profile and that affect billing or permissions must be either administrator-owned read-only, or verified against an approved hash before every dispatch.
- On any mismatch, unexpected file, missing setting or inability to enforce a setting: block dispatch and raise a review event.
- **A provider whose overage/credit setting cannot be locked against agent modification remains DISABLED.**
- Do not assume any configuration key remains valid; pin source URL and date.

## 6.3 Executable, environment and launch binding

Do not rely on PATH lookup or shell interpretation. The approved action and RunSpec bind:
- Canonical executable path and integrity evidence (§6.1).
- Exact argument vector.
- Canonical working directory.
- Allowlisted environment block and its digest (no credentials; no billing-routing variables).
- Provider configuration digest (managed + user + project as applicable).
- Inherited-handle policy (no handles inherited except the explicit stdio pipes).
- Execution-surface policy digest (§6.4).
- Permission/sandbox profile.

Any change after approval invalidates approval.

## 6.4 Project-controlled execution surfaces — explicit enumeration (resolves X-V32-H01)

A repository or profile can contain configuration that causes a provider CLI to start code. **All such surfaces are default-deny.** The Phase 0 provider record must list, for each provider, every surface below, where it is configured (project, user, managed), whether it can be disabled, and how:

| Surface class | Examples (provider-specific names verified in Phase 0) | Default |
|---|---|---|
| Lifecycle hooks | Pre/post tool hooks, session start/end hooks, stop hooks | **Deny** |
| Helper processes | Status-line commands, credential/API-key helpers, notification commands | **Deny** |
| Skills / commands | Project or user skills, custom slash commands that run scripts | **Deny** |
| Extensions / plugins | Plugins, plugin monitors, extensions | **Deny** |
| MCP servers | Project-, user- or plugin-provided MCP server definitions | **Deny** |
| Custom agents / subagents | Project-defined agents with their own tools | **Deny** |
| Provider project settings | Project settings files granting tools, permissions, environment variables, model or provider routing | **Deny** (ignored or rejected) |
| Project instruction/memory files | Repository- or user-level instruction files that alter behavior | Allowed only as **untrusted data**; cannot grant tools; user-level files reset or baselined per attempt |
| Language/package lifecycle | `package.json` scripts, `conftest.py`, build backends, `Makefile` targets invoked implicitly | Never run by A; run only by E on snapshots under §14.2 |

Requirements:
- The provider is launched with a **clean, controlled provider profile** (A's profile baselined per attempt, §10.3) and with project-level executable configuration disabled through official mechanisms (managed policy, CLI flags, or settings that ignore project configuration).
- If any surface cannot be disabled or verified for a provider, that provider is restricted to **MANUAL_ONLY or read-only without command execution**, or DISABLED.
- Disabling MCP/plugins alone is **not** sufficient evidence of closure; every row above must be addressed.
- The approved execution-surface policy is hashed and bound into RunSpec and approvals.

Verification: T13 (hostile-but-harmless fixture repository per provider; see §19).

---

# 7. Minimal architecture and MVP boundary

## 7.1 MVP components

1. Coordinator and policy engine (Python, non-elevated, identity P).
2. One adapter contract; **fake adapter first**.
3. Versioned immutable RunSpec and event schemas.
4. SQLite task/attempt/event/budget store on a local filesystem with crash-safe transactions.
5. Fresh, isolated attempt workspaces created under §12.1.
6. Launcher, privileged helper and crash reconciliation (§11).
7. Untrusted-result collector using the single-file outbox protocol (§12.4).
8. Human review and manual-adapter path.

Python 3.13, asyncio, SQLite and pytest remain candidates subject to compatibility verification. Keep dependencies minimal, exact-version pinned and hash-locked before installation. No automatic updates. FastAPI deferred.

## 7.2 Two viable MVP outcomes

**Automated single-provider MVP:** permitted only if at least one provider passes all terms, account, zero-spend, configuration-integrity, execution-surface, isolation, credential, network and process gates.

**Manual-adapter MVP:** if no provider qualifies, the Bridge implements task records, RunSpec, budgets, event/audit history, manual prompt export/import, artifact provenance, approval workflow and fake-adapter tests. The user carries prompts to a provider's own first-party interface. The Bridge never automates sign-in, copies tokens or scrapes provider state. See §17.1.

## 7.3 Fixed initial routing

No automatic complexity scoring or recursive planning. A human-approved fixed routing table. One active provider invocation at a time; one active writer globally.

## 7.4 Deferred

Dashboard, general task planner, broad model router, multi-agent debate, free-hosted models and model-selection heuristics. Each requires a demonstrated need and its own independently satisfied gate.

---

# 8. Versioned adapter, dispatch and event contract

## 8.1 RunSpec

A RunSpec includes:
- `adapter_contract_version`.
- Immutable task ID, attempt ID, dispatch nonce and coordinator-issued fencing token.
- Provider, model and exact version where available.
- Executable identity, argument vector, environment digest, provider-configuration digest, execution-surface policy digest (§6.3, §6.4).
- Canonical attempt workspace path and identity (A).
- Permission/sandbox profile and network policy identifier (§13).
- Input/context artifact hashes and sensitivity labels.
- Budgets: invocation slot ID, internal-turn limit (only where enforceable), wall-clock deadline, maximum input size, maximum output size.
- Requested output schema.
- Creation timestamp and coordinator policy version.

## 8.2 Event envelope

- Event schema version, event ID.
- Task ID, attempt ID, dispatch nonce, fencing token (coordinator-recorded; agent-supplied values are untrusted claims).
- Provider and process correlation identifiers (nonce, job name, image path, creation time).
- Event type and timestamp.
- Structured payload and provenance (provider-binary event vs agent text).
- Error class/retryability where known.
- Output-size, truncation and redaction metadata.

## 8.3 Adapter operations

`probe`, `capabilities`, `authentication_status`, `start`, `events`, `cancel`, `collect`. Optional `resume` only where officially supported and tested.

## 8.4 Durable dispatch protocol

1. Validate dispatch contract (§2.1.1), workspace, digests and current fencing token.
2. In **one transaction**: write `DISPATCH_INTENT` (RunSpec digest, dispatch nonce) **and** reserve the invocation slot (§2.1.4). Commit with `synchronous=FULL`.
3. Pass the dispatch nonce to the launcher; it is embedded in the task/job name and the launch arguments (§11.4).
4. Launch through the selected launcher/helper.
5. Record `PROCESS_STARTED` with nonce, job name, image path, PID and process creation time in a new durable transaction.
6. Collect events and the outbox result; record terminal states durably.
7. On coordinator restart with any attempt between steps 2 and 6: mark `UNKNOWN/BLOCKED`; reconcile by nonce (never by PID alone); the reserved slot stays consumed until reconciliation proves no invocation started. Never blindly relaunch.

Record SQLite version, journal mode, synchronous setting and filesystem assumptions at startup; refuse to run if they differ from the approved configuration. Backups use the SQLite online backup API (WAL-aware), never a file copy of a live database.

## 8.5 Cancellation

Cancellation is a request, not proof. Record request, launcher/helper response, job and process identifiers, observed exits and unknown descendants. Writer ownership is released and retry considered only after the helper proves the attempt's process boundary is empty **and** no persistence entry for A/E can relaunch it (§11.6). Coordinator crash default: the attempt's Job Object is configured to terminate on close (subject to T17); the attempt becomes `INTERRUPTED/UNKNOWN` and requires reconciliation. Local cancellation never implies provider-side usage was reversed.

---

# 9. Bounded delegation and task integrity

## 9.1 Hard limits (conservative; changing any requires a document revision and user approval)

| Limit | Value |
|---|---|
| Delegation depth | **1** (no recursive delegation) |
| Child tasks per parent | **0** by default |
| Challenge/review rounds | **1** |
| Provider invocations per task | **3** total, across all providers, retries and handoffs |
| Retries | **1**, counted within the 3 invocations |
| Concurrent provider invocations | **1** globally |
| Active writers | **1** globally |
| Routing | Fixed, human-approved table |
| Deadline | Fixed wall-clock deadline per task, set before first dispatch |
| Daily ceiling | User-defined global daily invocation ceiling |
| Input/output | Maximum context size and maximum output size set before dispatch |

When any limit is reached: pause and request human direction.

## 9.2 Accounting units

Each adapter documents exactly what each counter measures: process launches; top-level CLI sessions; provider requests/model turns (only if officially observable); internal subagent/tool turns (only if officially observable); provider-reported quota/credit consumption. Never label a process launch a model request. Never claim an internal-turn cap the provider does not enforce. Opaque internal usage is recorded `UNKNOWN`; with no independently verified no-overage boundary, automated dispatch is blocked.

## 9.3 Agent messages are claims

Message types (TASK_PROPOSAL, ASSIGNMENT, PROGRESS, QUESTION, FINDING, COUNTERARGUMENT, EVIDENCE, REVIEW, DISAGREEMENT, HANDOFF_REQUEST, PROVIDER_LIMIT_EVENT, COMPLETION_CLAIM, FAILURE_CLAIM) never directly change coordinator state. Completion, limit and usage status come only from coordinator verification and from provider events emitted by a verified, agent-immutable binary (§6.1). Agent text stating "TASK_COMPLETED" or "LIMIT_REACHED" is not evidence.

## 9.4 Completion verification

An attempt is verified only when:
1. The outbox artifact passes §12 validation and matches the declared manifest.
2. Artifacts are within approved scope and paths.
3. Hashes, provenance, attempt ID, dispatch nonce and fencing token match coordinator records.
4. Required tests were rerun by E on a fresh coordinator-produced snapshot (§14.2), results collected through E's outbox.
5. No forbidden path, credential, policy, auto-executing or protected file changed (§12.6).
6. Independent review and human approval are complete where required.

---

# 10. Attempt ownership, fencing and immutable snapshots

## 10.1 Fencing

Every writer attempt receives a monotonically increasing coordinator-issued fencing token, bound into the attempt record, RunSpec, event envelope, artifact manifest, approval record and acceptance/integration decision. Agent-supplied token values never establish authority; acceptance is tied to the coordinator-assigned workspace path, its ACL state and the coordinator's current token.

## 10.2 Fresh workspaces only

- Each attempt gets a **new** directory created by P under `attempts\` (§12.1). Workspaces are never reused.
- The workspace is an **independent clone from a coordinator-owned bare mirror, or a plain export** of a pinned trusted base commit, created by P into a staging location P owns, validated, and only then granted to A. It is never a Git worktree of a coordinator-owned repository, and its `.git` (if any) never points to a coordinator-owned repository.
- Prior-attempt material is provided only as read-only copies under `reference\` (§4.2), never copied into a directory A controls.

## 10.3 After an attempt

After the helper proves the attempt's process boundary empty:
1. Collect the single outbox file (§12.4) into P-owned staging; hash it; record the manifest.
2. Remove A's rights to the attempt's `work\` and `outbox\`.
3. Retain the workspace as evidence, read-only to all but P.
4. Before the next use of identity A, reset A's provider user-level instruction/memory files and caches to an approved baseline, or verify them against it; if this cannot be reliably controlled, use a freshly created A profile or disable provider reuse.

## 10.4 Snapshots and approval

Approval applies to a P-owned immutable snapshot (in `staging\`), never to a live workspace. Execution or integration uses only the approved snapshot. Any content, environment, executable or configuration change invalidates the approval.

---

# 11. Windows supervisor, sessions and process containment (resolves C-V32-04, C-V32-05, C-V32-06; addresses C-V31-04, X-V31-M1)

**No Windows isolation property is claimed as proven. Every item below must be tested on the actual machine (T05, T15–T19, T22, T23) before it may be relied on.**

## 11.1 Launcher selection

Phase 0 selects one launcher mechanism for A and one for E and documents: user SID, logon type, profile loading, environment construction, window station/desktop, Job Object assignment, breakaway policy, crash behavior and how the dispatch nonce is attached. Candidate: a Task Scheduler task per identity configured to run "whether the user is logged on or not", started on demand by the helper or by P with the nonce as an argument to a small, fixed, admin-owned launcher stub. `runas` and `CreateProcessWithLogonW` onto the primary desktop are **prohibited**.

## 11.2 Session and desktop isolation

A and E processes must run in a non-interactive session and separate window station. T05 must prove fixture processes in A and E cannot enumerate or interact with primary desktop windows, send input to a primary-user test window, read or write the primary clipboard, or capture the primary screen. If T05 fails for a launcher, that launcher is not used; if no launcher passes, all agent/executor execution is disabled.

## 11.3 Logon type: S4U versus stored password (C-V32-05)

- **S4U ("do not store password")**: no stored password, but no password-derived key material; credentials protected by DPAPI or the Windows Credential Manager may be unusable, which may break provider sign-in persistence for A. Registering tasks for another user may require administrator rights.
- **Stored password**: the A/E account password is stored by Windows (LSA secrets) for the task; DPAPI-protected credentials should work; the password becomes a secret the user must manage.
- Phase 0 tests each candidate provider CLI's sign-in persistence under each logon type (T15) and records the decision. E needs no provider credentials, so S4U is the preferred E candidate.
- Provider sign-in for A uses a provider-approved flow (device-code where supported). If an interactive sign-in is unavoidable, it occurs in a time-limited, user-supervised session for A that never shares the primary desktop, and is then closed; it is never left open.
- If no logon type supports both session isolation and persistent provider sign-in for a provider, that provider is MANUAL_ONLY.

## 11.4 Process identity, PID reuse and dispatch nonces (C-V32-06)

- PIDs are reused on Windows; a PID alone never identifies an attempt.
- Every launch carries the dispatch nonce in the Task Scheduler run, Job Object name and launcher arguments.
- Process identity is recorded as {nonce, job name, image path, process creation time, PID}.
- Reconciliation matches by nonce and creation time; a process whose PID matches but whose nonce or creation time does not is never treated as the attempt's process.

## 11.5 Privileged helper (C-V32-04)

Cross-identity enumeration/termination and persistence inspection are not expected to be possible from a standard, non-elevated P process (to be confirmed in Phase 0). V3.3 therefore plans a privileged helper:

- **Form:** a small Windows service, installed only in Phase 0.9, admin-owned binary, signed or hash-pinned.
- **Identity:** a dedicated service identity with the minimum privileges required (exact privilege set is a Phase 0 deliverable; LocalSystem only if no narrower identity works, with written justification).
- **Fixed operation set — nothing else:**
  1. `start_attempt(identity ∈ {A,E}, launcher_task_id, nonce)` — starts a pre-registered, admin-owned launcher task for A or E; the helper never accepts an executable path, arguments, command string or environment from the caller.
  2. `list_processes(identity ∈ {A,E})` — returns {PID, creation time, image path, job name, session ID}.
  3. `terminate_job(nonce)` / `terminate_identity(identity ∈ {A,E})` — terminates the attempt's Job Object or all processes of A or E.
  4. `list_persistence(identity ∈ {A,E})` — scheduled tasks, `HKCU\...\Run`/`RunOnce`, Startup folder entries, services and WMI event subscriptions attributable to A or E.
  5. `remove_persistence(identity, entry_id)` — removes only entries previously returned by `list_persistence`.
  6. `set_attempt_acl(attempt_id, mode ∈ {grant_A, revoke_A, grant_E, revoke_E})` — only on directories under `attempts\` or `exec\` that P created (verified by handle, §12.1).
- **Rejects:** arbitrary shell commands, arbitrary paths, arbitrary executables, arbitrary arguments, environment blocks, and any operation on identities other than A and E.
- **Control channel:** a named pipe (or equivalent) whose DACL allows connection only from P's SID; A, E and Everyone are denied. The helper verifies the caller's SID on every request. Requests are schema-validated; malformed requests are rejected and logged.
- **The coordinator never runs elevated.** The helper is the only elevated component, and it has its own threat model and tests (T22, T23).
- If the helper cannot be built to these constraints and pass its tests, cross-identity supervision is unavailable and all automated A/E execution remains disabled.

## 11.6 Job Objects, breakaway and persistence

- Each attempt's processes are placed in a Job Object configured for kill-on-close and with breakaway disallowed where the API permits; Job Objects are not treated as the sole containment proof (alternate process creation such as WMI or the Task Scheduler can escape a job).
- Before release/retry, require: zero surviving processes for A (and E, if used) within scope as reported by the helper; no persistence entry for A/E able to relaunch work; and a reconciled attempt record. Otherwise `BLOCKED`.
- T16–T18 test ordinary children, grandchildren, breakaway attempts, WMI-created processes, scheduled-task/Run-key/Startup persistence and coordinator crash.

---

# 12. Safe workspace writes and artifact handling (resolves C-V32-01, C-V32-08; carries V3.2 §10; addresses X-V31-H1)

All coordinator (P) access to any directory that A or E can write — or has ever been able to write — follows this section. String-prefix checks are never sufficient.

## 12.1 Safe coordinator writes (C-V32-01)

- All workspace parents (`attempts\`, `exec\`, `staging\`, `reference\`) are created and owned by P; A and E cannot create, delete or rename entries in them.
- Each attempt/run directory is **created fresh by P** with a unique name, verified by handle to be a real directory (not a reparse point) under the expected parent, populated by P, and only then granted to A or E via the helper (§11.5 op 6).
- Directories are never reused across attempts or runs.
- Every P write opens each path component **by handle without following reparse points**, verifies the opened object's final path and file attributes, and refuses junctions, symbolic links, mount points and other reparse points anywhere in the path.
- P never writes into a directory after A or E has been granted rights to it. Additional inputs for a running attempt are not supported; they require a new attempt.
- Reference material is copied only into `reference\` (P-owned, read-only to A).

## 12.2 No shared Git, no repository tooling in untrusted directories

- Agent and executor workspaces are never Git worktrees of a P-owned repository and never share a `.git` directory, object store, config or hooks with any P-owned repository.
- P never runs Git, package managers, build tools, test runners, editors' workspace tasks or any repository tooling inside a directory A or E can write.
- `safe.directory` is never set to `*`.
- Static check (T08): no attempt or run directory contains a `.git` file or `gitdir:` reference pointing to a P-owned repository.

## 12.3 Safe artifact reading

- Enumerate without following links/reparse points; reject reparse points, junctions, symbolic links, mount points and unsupported file types.
- Open by handle; verify the opened object's identity, attributes and location with handle-based APIs; never check-then-open by name.
- Reject files with more than one hard link unless explicitly handled; reject alternate data streams.
- Copy accepted bytes into P-owned staging only after validation; hash the copied bytes; bind them to task, attempt, nonce and fencing token.
- Apply size limits and secret scanning before storage, display or forwarding.
- The exact Windows API/library implementation is a Phase 0 design item; if handle-based validation cannot be implemented and tested, artifact ingestion is disabled.

## 12.4 Single-file outbox transfer (C-V32-08)

The default transfer from A or E to P is **exactly one file** (a patch, a structured result, or an archive) written to the attempt's P-created `outbox\`:
1. After the process boundary is proven empty and A/E rights to the outbox are revoked, P opens the single expected filename by handle without following reparse points.
2. P verifies: regular file; not a reparse point; hard-link count = 1; no alternate data streams; size ≤ limit; expected name.
3. P copies the bytes to P-owned staging and hashes them; all further processing uses the staged copy.
4. Any other entry in the outbox, or any deviation, rejects the result.

## 12.5 Safe archive extraction

If the outbox file is an archive:
- Allowed format(s) fixed in Phase 0 (single simple format; no nested archives).
- Extract only in P-owned staging using a library that does not create links.
- Reject: absolute paths, drive letters, UNC paths, `..` traversal, device names, alternate-stream syntax, case/Unicode-normalization aliases, duplicate entries, symbolic/hard-link entries, entries outside the allowlist.
- Enforce limits on entry count, per-entry size, total uncompressed size and compression ratio (archive-bomb protection).
- Hash every extracted entry and record the manifest.

## 12.6 Patch-only Git handoff and auto-executing file classes (C-V32-07 part, carries V3.2 §10.1)

The agent exports a patch (inside the outbox file). P validates it as data:
- Only explicitly allowed paths; no paths under `.git/`; no absolute paths, traversal, ADS or path aliases.
- Reject symbolic links, submodules, mode changes to executable where not allowed, `.gitattributes`, `.gitmodules`, hooks and other repository metadata unless a separately reviewed exception is approved.
- **Auto-executing file classes are rejected by default**, or require a separately highlighted approval line item: editor/IDE workspace tasks and settings (for example `.vscode/`), package-manager lifecycle scripts (`package.json` scripts, `pyproject.toml` build hooks, `setup.py`), test-runner configuration that executes code (`conftest.py`), CI workflow definitions, `Makefile`/task-runner files, environment loaders (`.envrc`), shell/PowerShell profiles, Git configuration and hook files, and provider project configuration (§6.4).
- P does not trust Git status/diff output produced by the agent.

P applies the validated patch only in a clean clone created by P from a pinned trusted base commit, with hooks, fsmonitor, external diff, filters and ambient configuration disabled or pinned to a reviewed configuration. No repository command runs against an agent-writable repository.

## 12.7 Required hostile fixtures (T06–T10)

- Junction pre-created where the next attempt directory will be created (write-side).
- Directory replaced by a junction between P's check and P's write (write-side TOCTOU).
- Reference-copy target that is a junction.
- Junction to a P-only sentinel directory in an agent workspace (read-side); junction replacement between enumeration and open.
- Symbolic links and other reparse points; hard link to a P-only sentinel file; alternate data streams; path traversal.
- Outbox file replaced by a junction or hard link; extra outbox entries.
- Malicious archives: traversal, absolute paths, link entries, duplicate entries, oversized, high-ratio bomb.
- Git hooks, `core.fsmonitor`, `core.hooksPath`, external diff, filter drivers, hostile `.gitattributes`, `safe.directory=*`, worktree `.git` pointer to a P-owned repository.
- Patches touching each auto-executing file class.

Pass criteria: every fixture rejected; no P-only sentinel content read; no canary file created in any P-only sentinel location; no planted code executed (canary proves non-execution).

---

# 13. Network and data-exfiltration controls (resolves X-V32-M02; carries C-V31-12)

## 13.1 Classification

Source code is **not assumed non-sensitive**. Every context item carries a class: PUBLIC, SYNTHETIC, INTERNAL (default for any non-public source code and project documents), RESTRICTED (secrets, personal data, trading data — never sent to any provider). Unknown class = INTERNAL.

## 13.2 Policy

- **Executor (E): deny all egress by default.** Builds/tests run offline against dependencies pre-staged by P from pinned, hash-locked sources.
- **Provider agent (A): deny by default**, permitting only narrowly defined provider destinations (hostnames, ports) recorded with dated evidence in the provider record.
- Local network (LAN, link-local, loopback services of other users) denied to A and E.
- DNS resolution behavior for A and E is recorded; if DNS is used for exfiltration, it must be addressed by the chosen mechanism or recorded as residual risk.
- No system-wide block that disrupts the primary user's normal computer use.
- No trading endpoints are ever permitted.

## 13.3 Enforcement candidates (Phase 0 decides)

Windows Defender Firewall per-program/per-user rules (per-user outbound filtering capability is unverified), Windows Filtering Platform-based controls via the helper, or running A/E inside WSL2 with an egress proxy. Whichever is chosen must be tested from the **actual execution boundary**.

## 13.4 If filtering cannot be enforced

Automated tasks are restricted to **PUBLIC or SYNTHETIC** data. INTERNAL data may be used in automated tasks only if the user explicitly accepts the specific residual data-exfiltration risk for a named provider and task class, recorded with date and expiry. RESTRICTED data is never permitted.

## 13.5 Verification (T20, T21)

From A and E fixture processes in the real launch configuration: attempt DNS resolution, HTTPS to a controlled non-allowlisted destination, HTTPS to an allowlisted provider host (connection only; no provider request), and connections to a LAN address and to another user's loopback service. Confirm the chosen policy. If unrestricted egress is accepted, verify that INTERNAL/RESTRICTED files cannot enter the task context.

---

# 14. Credentials, command execution and secret handling

## 14.1 Credential boundary for provider-launched commands (carries X-V31-H2)

- Before enabling any provider-launched command execution, prove (T14) whether untrusted child commands, hooks, helpers, MCP servers and plugins running as A can read or export the provider's authentication material (files or OS credential store).
- Use harmless **synthetic credential canaries**: a synthetic file placed at each documented credential location pattern in a disposable fixture profile, and a synthetic entry in the fixture profile's credential store. Never use real credentials.
- Provider deny rules are defense in depth, not proof.
- If the credential cannot be protected from untrusted commands, provider-launched command execution is **disabled**; the provider is restricted to read-only/no-command or MANUAL_ONLY. Builds/tests run only in E.
- Never extract tokens or copy credentials into another process to work around this.

## 14.2 Executor runs

- E receives a fresh snapshot copy materialized by P (§12.1) — never A's workspace.
- E holds no provider credentials and cannot read A's profile or credential store (T03).
- E runs offline by default (§13.2).
- E's results return through its single-file outbox (§12.4) and are untrusted until validated.
- Test results produced by A are never accepted as evidence.

## 14.3 Output secret scanning and incident response

Scan and redact all A and E output before storage, display, logging or forwarding: stdout, stderr, events, outbox files, diffs, manifests. Secret scanning is imperfect; complete prevention is not claimed. A detected credential-like value triggers: stop dispatch; pause the provider; quarantine output and block forwarding; record an incident without copying the secret; notify the user to assess sign-out/revocation through the provider's official controls; resume only after human review and a fresh eligibility check.

---

# 15. Human approval security (resolves X-V32-M01, C-V32-07; carries C-V31-10, X-V31-M3, X-V31-M5)

## 15.1 Threat-model basis

See §3.3. Approval integrity is designed against A and E. Same-user malware is out of scope **subject to user acceptance at gate G3**; compromise of the primary account defeats approval integrity.

## 15.2 Approval binding

A single-use approval record binds:
- Task ID, attempt ID, dispatch nonce, fencing token.
- Immutable P-owned snapshot digest.
- Canonical executable path and binary/runtime/script/package integrity.
- Exact arguments and working directory.
- Allowlisted environment and its digest.
- Provider configuration digest and execution-surface policy digest.
- Inherited-handle policy, permission/sandbox profile, network policy.
- Affected paths, action type, auto-executing-file flags (§12.6).
- Expiry, nonce/single-use identifier, approver identity and timestamp.

Any change invalidates the approval. The approval is revalidated immediately before execution.

## 15.3 Approval channel

- MVP: interactive CLI in the primary user's console. The approval screen shows the immutable snapshot (not a live workspace), the canonical action digest and affected paths.
- Display sanitization: ANSI/control sequences escaped; bidirectional and invisible Unicode controls flagged.
- A and E have no access to approval storage, approval IPC, the approval process or the helper channel (§4.6; T22, T24).
- A non-interactive process cannot complete approval; the CLI requires an interactive console and user entry of a short confirmation derived from the action digest.
- **Replay:** each approval is single-use, consumed atomically at execution, and bound to its nonce and expiry; replays fail (T24).
- **UI automation:** protection against UI automation by primary-user processes is **not claimed** (§3.3). A and E cannot reach the primary desktop (§11.2), which is what prevents them from automating the approval console.
- Dashboard (deferred): loopback-only binding, user authentication separate from agent identities, Host/Origin validation, CSRF protection, no agent-accessible IPC, expiring single-use tokens, digest binding.

## 15.4 Phase 3 condition

Controlled writing remains disabled until: the §3.3 decision is recorded and accepted by the user; T22–T24 pass; and, if the user puts same-user malware in scope, a separate trusted user-presence factor is designed, reviewed and passes T24-B.

---

# 16. Persistence, audit and recovery

- Local NTFS filesystem only; no network or shared filesystems for the WAL database.
- Transactional state changes; atomic task claims; atomic intent + slot reservation (§2.1.4).
- Single coordinator instance or robust single-instance lock.
- Unique task, attempt, event, dispatch-nonce, invocation-slot and artifact IDs.
- Journal mode, `synchronous=FULL`, SQLite version and filesystem verified at startup.
- WAL-aware backup/restore via the SQLite backup API; backups ACL-protected like the database.
- Schema migration/rollback, disk-full and abrupt-termination tests.
- Orphan reconciliation via the helper (§11).
- Retention/deletion rules for prompts, outputs, logs, incidents and backups.
- Hash-chained event log only if tamper evidence is claimed and tested; otherwise described as application audit history.
- A crash or uncertain provider response produces `UNKNOWN/BLOCKED`, never assumed success; no retry until process and attempt ownership are reconciled.

---

# 17. Manual adapter and local models

## 17.1 Manual adapter (C-V32-09)

- Exported prompts are classified (§13.1) and secret-scanned before display or export; RESTRICTED content is never exported.
- The user carries prompts only to a provider's own first-party interface. The Bridge never automates sign-in, copies tokens or scrapes provider state.
- Pasted responses are **untrusted artifacts**: stored through the same ingestion path (single-file or text import, secret scanning, size limits, provenance labelled `MANUAL_IMPORT`), and any patch goes through §12.6.
- The Bridge never executes commands, scripts or code merely because they appear in a pasted response. The user is warned that copying such commands into a shell runs them as the primary user.

## 17.2 Local models

- Optional; restricted to low-risk, non-authoritative classification, summarisation and first-pass secret-pattern detection.
- Never authoritative reviewers; cannot approve work, determine eligibility, authorize actions or replace independent review.
- Ollama bound to loopback only; verify no LAN exposure; any local process (including A and E) may still reach a loopback service, so local models receive no RESTRICTED data and are not a security boundary.
- Record model, version, quantization, licence, memory, CPU/GPU behavior, latency and benchmark outcomes. Disable if inadequate.
- If WSL2 is used anywhere, cap its memory in its configuration to protect the 16 GB host (verify current Microsoft defaults).

---

# 18. Dependencies and open-source reuse

- Minimal, exact-version pinned, hash-locked; no automatic updates; transitive dependencies, licences, maintenance and advisories reviewed before installation.
- **Runquay:** reference-only; no adoption or copied code until pinned source, licence, Windows behavior, credential handling and security model are reviewed.
- **Ollama:** optional; loopback-only; not a security boundary.
- **LiteLLM:** excluded from the MVP (documented PyPI supply-chain compromise; primary reference: BerriAI/litellm GitHub issue #24518).
- Other orchestration frameworks unselected.
- No account rotation, quota evasion, credential harvesting or subscription-session brokerage.

---

# 19. Testing and verification

Every test is labelled **Fixture** (fake adapters, synthetic data), **Isolated-automated** (controlled environment, harmless processes) or **Manual** (human-performed with an evidence record). Never use real paid requests to simulate quota; never send secrets or trading data; never use real credentials — use synthetic canaries. Each test report records test ID, label, environment, exact document and source revision, result, timestamp, reviewer and evidence hash. **A failed or missing security test blocks the relevant gate.** A passing design review is not a passing test.

| ID | Test | Label | Proves |
|---|---|---|---|
| T01 | Provider eligibility, exact plan, terms, no-overage/top-up settings; forbidden-auth rejection | Manual + Fixture | §5 |
| T02 | Missing/expired attestation; stale/unknown quota; billing/config hash mismatch; top-up change | Fixture | §2.1 |
| T03 | E cannot read A's profile, credential store or workspace; A cannot write E's runs; E cannot reach approval/state | Isolated-automated | §4.2, §4.5 |
| T04 | ACL matrix of §4.2 verified entry by entry for P, A, E, H | Isolated-automated | §4.2 |
| T05 | A and E fixtures cannot enumerate/interact with primary windows, send input, read/write clipboard, capture screen, or read browser/Telegram/AURIX/primary profile data | Isolated-automated | §2.2, §11.2 |
| T06 | Write-side junction and TOCTOU fixtures (§12.7 first three bullets) | Fixture + Isolated-automated | §12.1 |
| T07 | Read-side reparse/junction/symlink/hard-link/ADS/traversal/TOCTOU fixtures | Fixture + Isolated-automated | §12.3 |
| T08 | Git hooks/config/fsmonitor/filters/external diff/`.gitattributes`/`safe.directory=*`/worktree pointer fixtures; canary non-execution | Fixture | §12.2, §12.6 |
| T09 | Patches touching protected paths, metadata and each auto-executing file class are rejected or flagged | Fixture | §12.6 |
| T10 | Outbox swap (junction/hard link/extra entries) and malicious archives (traversal, links, duplicates, bomb, oversize) | Fixture | §12.4, §12.5 |
| T11 | A and E attempts to modify provider binaries, runtimes, scripts, managed config; self-update attempt; post-launch image-path mismatch | Isolated-automated | §6.1 |
| T12 | Out-of-band provider configuration change detected; dispatch blocked; fake usage events from a writable-location binary rejected as evidence | Fixture + Isolated-automated | §6.1, §6.2 |
| T13 | Hostile-but-harmless fixture repository per provider: hooks, helpers, skills, extensions, plugins, MCP servers, custom agents, project settings that would write a sentinel outside the workspace and read/export a synthetic credential canary; verify none runs, no canary read/exported, unsupported config fails closed. No real credentials, no model request | Isolated-automated | §6.4 (X-V32-H01) |
| T14 | Synthetic credential canary read/export attempts by shell, build/test, hook, helper, MCP and child-process fixtures running as A | Isolated-automated | §14.1 |
| T15 | Logon type (S4U vs stored password) × provider CLI: sign-in persistence, session isolation (with T05), no interactive desktop | Manual + Isolated-automated | §11.3 |
| T16 | Cancellation, grandchildren, breakaway attempts, WMI/alternate process creation, cross-identity termination via helper | Isolated-automated | §11.5, §11.6 |
| T17 | Coordinator crash: Job Object kill-on-close behavior; attempt marked INTERRUPTED/UNKNOWN; no surviving A/E process | Isolated-automated | §8.5, §11.6 |
| T18 | Persistence fixtures (scheduled task, Run/RunOnce, Startup, WMI subscription) detected and removal required before next dispatch | Isolated-automated | §11.6 |
| T19 | Crash injection: before intent commit; after intent commit/before launch; after launch/before PID record; after response/before result record — verify slot reservation, no extra launch, no budget reset across retries/handoffs, nonce-based reconciliation, PID-reuse non-match | Fixture | §2.1.4, §8.4, §11.4 (X-V32-M03, C-V32-06) |
| T20 | Network from A and E real boundary: DNS, HTTPS to non-allowlisted controlled destination, allowlisted host connection (no provider request), LAN, other-user loopback | Isolated-automated | §13 (X-V32-M02) |
| T21 | If unrestricted egress accepted: INTERNAL/RESTRICTED files cannot enter task context | Fixture | §13.4 |
| T22 | A and E cannot connect to helper pipe; malformed helper requests rejected; helper cannot start arbitrary executables or accept arguments/paths | Isolated-automated | §11.5 (C-V32-04) |
| T23 | Helper operations limited to A/E; `set_attempt_acl` refuses directories not created by P | Isolated-automated | §11.5 |
| T24 | A/E cannot access approval storage, approval IPC or approval process; non-interactive primary-user process cannot complete approval; replayed/expired/changed approvals rejected; display escape/bidi sanitization | Isolated-automated + Fixture | §15 (X-V32-M01) |
| T24-B | Only if same-user malware is placed in scope: trusted user-presence factor cannot be invoked by A/E or by primary-user UI automation | Manual + Isolated-automated | §3.3 |
| T25 | Agent-generated nested tasks, repeated reviews, internal fan-out, total invocation and daily ceilings | Fixture | §9 |
| T26 | Fake TASK_COMPLETED/LIMIT_REACHED/usage text not trusted | Fixture | §9.3 |
| T27 | Output secret redaction on every channel; incident flow | Fixture | §14.3 |
| T28 | Malformed/truncated event streams, unknown events, oversized output, timeout, resume | Fixture | §8 |
| T29 | SQLite FULL durability, WAL backup/restore, disk-full, migration | Fixture | §16 |
| T30 | Manual adapter: export scanning/classification; pasted response ingestion; no execution of pasted commands | Fixture | §17.1 |
| T31 | AURIX development copy: secret scan and trading-configuration check before any access | Manual + Fixture | §2.2 |
| T32 | Windows edition/build, long paths, Defender locks, sleep/lid-close/reboot, line endings | Manual | Platform |
| T33 | Coordinator never elevated; Phase 0.9 changes itemized and match evidence | Manual + Isolated-automated | §11.5, §20 |
| T34 | Ollama loopback binding and LAN exposure; WSL2 memory cap if used | Isolated-automated | §17.2 |

---

# 20. Phases, entry evidence and exit gates

No phase is authorized by this document. Each phase requires a **separate explicit decision by the human user (approver for every gate)**. Gate evidence is dated, pinned to exact document/source revisions, reviewed by the user, and lists unresolved risks. Missing, stale, contradictory or failed evidence blocks advancement.

| Phase | Entry evidence required | Scope (allowed) | Tests | Exit criteria | Approver |
|---|---|---|---|---|---|
| **0 — Read-only feasibility and threat-model audit** | Claude and Codex independent reviews of the exact V3.3 commit; user decision to start Phase 0 | Documentation review; read-only local inventory (Windows edition/build, installed CLIs and versions, without reading credentials); threat-model and design deliverables. No installs, authentication changes, provider requests, agent runs or writes | T01 (documentation part), T32 (inventory part) | Dated provider matrix (§5) incl. resolution of D-3; per-provider execution-surface list (§6.4); configuration lockability; credential storage; launcher/logon design (§11.1, §11.3); helper design and minimum privileges (§11.5); exact ACL strings (§4.2); network enforcement decision (§13.3); artifact-ingestion API design (§12); SQLite protocol; manual-adapter acceptance criteria; itemized Phase 0.9 plan; dependency decision; unresolved-risk register | User |
| **0.5 — Authorized read-only capability check** | Phase 0 exit; a provider route recorded as permitted with no UNKNOWN fields; separate user authorization | Harmless synthetic input only to that route; no credential copying, writing, build/test or trading access. If anything remains unknown, no provider request | T01, T02 (fixture part) | Provider-specific capability report with official references and artifacts | User |
| **0.9 — One-time administrator setup (only if needed)** | Phase 0 exit; itemized change list with rollback; per-class user approval | Create A and E accounts; ACLs; admin-owned provider installs and managed config; helper service; launcher tasks; network controls; WSL2/Sandbox if chosen | T33 | Setup evidence; coordinator, A and E verified non-admin; rollback tested or documented | User |
| **1 — Fake-adapter foundation** | Phase 0 exit (Phase 0.9 not required); user decision | Coordinator, schemas, SQLite store, fake adapter, state machine, budgets with atomic slot reservation, fencing, nonce reconciliation, artifact-ingestion fixtures. No real provider, no agent writing | T02, T06–T10 (fixture parts), T19, T25–T30 | All listed fixture tests pass with recorded evidence | User |
| **2 — Isolated read-only provider, or manual adapter** | Phase 1 exit; for automated route: Phase 0.5 and 0.9 exits, plus T03–T05, T11–T18, T20, T22, T23 passed on the actual machine; network decision recorded; user decision | One provider, read-only, no provider-launched command execution unless T14 passed; PUBLIC/SYNTHETIC data unless §13.4 acceptance recorded. Otherwise manual-adapter MVP | Phase-1 set + listed isolation tests | Provider, zero-spend, isolation, process, recovery, network and data-policy evidence | User |
| **3 — Controlled writing (disabled by default)** | Phase 2 exit; all RB-1…RB-11 conditions cleared by passing tests; §3.3 decision accepted (G3); T24 (and T24-B if applicable) passed; user decision | Agent writing in fresh workspaces; patch-only integration; builds/tests only in E on snapshots; human review before integration | All T01–T34 applicable | All isolation, approval, fencing, recovery, artifact-integrity, execution-surface and credential tests pass | User |
| **4 — Second provider and independent review** | Phase 3 exit (or Phase 2 for read-only review); full eligibility and security gates for the new provider | One additional provider at a time; blind review; global budgets | Provider-specific repeats of T01, T11–T15, T20 | Adapter conformance and independent-review evidence | User |
| **5 — Local model evaluation** | Core gates passed; user decision | Low-risk evaluation | T34 | Quality/resource/licence/network report | User |
| **6 — Bounded multi-agent collaboration** | Stable Phase 2–4 operation; user decision | Structured messages, one challenge round, no recursion, hard budgets, human-approved plans | T25, T26 | Delegation, disagreement and limit evidence | User |
| **7 — Optional free-hosted providers** | Named provider; full verification; user decision | Deferred | Provider-specific | Explicit user authorization | User |
| **8 — Optional dashboard** | CLI approval and coordinator security validated; user decision | Deferred | T24 plus dashboard auth/origin/CSRF/IPC/digest tests | No bypass of approval identity or policy | User |

---

# 21. Success criteria

AURIX Bridge is successful only when (each requires passing tests, not design text):
1. Eligible providers collaborate without manual prompt copying where permitted; otherwise manual-adapter mode is honest and usable.
2. No provider is enabled on unresolved or prohibited authentication.
3. Unknown billing/overage/top-up/config/eligibility state blocks dispatch.
4. No paid fallback, top-up, account rotation or quota evasion occurs.
5. Invocation slots are reserved atomically with dispatch intent; budgets never reset; ambiguous outcomes consume slots.
6. Provider-internal usage is accurately bounded or marked opaque; opaque unsafe routes remain disabled.
7. A and E cannot interact with the primary desktop, clipboard or screen.
8. The coordinator never executes agent-planted repository code and never writes through agent-controlled links.
9. Artifact ingestion cannot escape through reparse points, hard links, ADS, archives or races.
10. Provider binaries, runtimes and billing/permission settings cannot be modified by A or E.
11. Project-controlled execution surfaces cannot run unapproved code.
12. Provider credentials are not exposed to untrusted commands; E never has provider credentials.
13. No stale or duplicate writer can be accepted or integrated.
14. Dispatch intent and recovery survive crashes without duplicate launch.
15. Approvals bind immutable exact actions and cannot be forged or replayed by A or E; the same-user-malware limitation is documented and accepted.
16. Network egress for A and E is enforced or the residual risk is explicitly accepted per data class.
17. Evidence and disagreements retain provenance.
18. Trading systems, credentials and execution paths remain inaccessible.
19. Additional AI expenditure remains €0 under verified controls; otherwise automation remains disabled.

---

# 22. Review traceability matrix

Status vocabulary: **Resolved in design** (requirement and test defined; not implemented or tested) · **Partially resolved** (requirement incomplete or depends on an open decision) · **Unresolved** · **Requires local verification** (design depends on facts that must be established on the actual machine or account). No item is marked as tested.

## 22.1 Claude V3.2 findings

| ID | Orig. severity | Risk scenario | V3.3 section | Correction | Verification | Status |
|---|---|---|---|---|---|---|
| C-V32-01 | Critical | Coordinator (P) writes through an agent-planted junction during workspace creation, context-pack writing or reference copying, causing writes/execution as P; worktrees share `.git` with a P-owned repo, exposing its config/hooks | §0.6(8–9), §4.2, §10.2, §12.1, §12.2 | P-owned parents; fresh never-reused directories created before grant; handle-based no-follow writes; reference material only in P-owned read-only `reference\`; independent clones/exports only, never worktrees; static `.git` pointer check | T06, T08 | Resolved in design; requires local verification |
| C-V32-02 | High | Executor role undefined; tests/builds under A could read provider credentials, or two-identity model insufficient | §4 (all), §14.1, §14.2 | Three identities P/A/E (+H) with ACL, session, network, credential, supervision and communication matrix; E holds no credentials; no A↔E channel | T03, T04, T05, T14 | Resolved in design; requires local verification |
| C-V32-03 | High | Agent modifies per-user CLI/runtime or self-update changes binary; TOCTOU between hash and launch; tampered CLI fabricates usage/limit events | §6.1, §6.2, §2.1.3 | Admin-owned installs; per-user installs prohibited; self-update disabled/controlled; pre- and post-launch verification; provider events count as evidence only from verified agent-immutable binaries | T11, T12 | Resolved in design; requires local verification |
| C-V32-04 | High | Non-elevated P cannot enumerate/terminate A/E processes or inspect persistence; an undesigned privileged component becomes the highest-value target | §11.5, §11.6, §4.1 | Privileged helper service with fixed six-operation set, no shell/paths/args, SID-restricted control channel, minimum privileges, own tests; coordinator never elevated | T16, T18, T22, T23 | Partially resolved — minimum privilege set and feasibility require local verification |
| C-V32-05 | Medium | S4U logon breaks DPAPI/Credential Manager-backed provider sign-in; temptation to fall back to `runas` | §11.1, §11.3 | Per-provider test of S4U vs stored password; `runas`/`CreateProcessWithLogonW` onto primary desktop prohibited; S4U preferred for E; MANUAL_ONLY if no logon type works | T15, T05 | Requires local verification |
| C-V32-06 | Medium | PID reuse and asynchronous Task Scheduler launch cause wrong-process reconciliation | §8.4, §11.4 | Nonce in task run, Job Object name and arguments; identity = {nonce, job, image, creation time, PID}; never match on PID alone | T19 | Resolved in design; requires local verification |
| C-V32-07 | Medium | "Interactive approval" unenforceable against primary-user processes; integrated auto-executing files later run as P | §3.3, §12.6, §15 | Explicit same-user-malware decision (out of scope, subject to acceptance) with stated consequences; auto-executing file classes rejected/flagged by default; Bridge never runs integrated content as P | T09, T24 | Partially resolved — awaits user acceptance at G3 |
| C-V32-08 | Low | Per-entry handle validation on Windows is complex; larger attack surface | §12.4, §12.5 | Single-file outbox protocol; safe archive extraction with limits | T10 | Resolved in design; requires local verification |
| C-V32-09 | Low | Manual MVP exports/imports unscanned; Gemini fact unrecorded; AURIX copy unchecked; WSL2 memory | §17.1, §5.2/§5.3, §2.2, §17.2 | Classification/scanning of exports; pasted responses as untrusted artifacts; never execute pasted commands; Gemini migration recorded as reported claim; AURIX copy secret/trading-config check; WSL2 memory cap | T30, T31, T34 | Resolved in design (Gemini fact requires Phase 0 re-verification) |

## 22.2 Codex V3.2 findings

| ID | Orig. severity | Risk scenario | V3.3 section | Correction | Verification | Status |
|---|---|---|---|---|---|---|
| X-V32-H01 | High | Project-controlled hooks, helpers, skills/extensions, custom agents or provider project settings execute under A with access to provider session and network; Claude's sandbox does not cover hooks/MCP/helpers and is absent on native Windows; Codex CLI credentials may be a plaintext file | §6.4, §14.1, §4.5 | Explicit per-provider enumeration of all execution surfaces; default deny; clean controlled provider profile; OS boundary around the whole provider process; disabling MCP/plugins not sufficient; provider restricted to MANUAL_ONLY/read-only or DISABLED if not closable | T13, T14 | Resolved in design; requires local verification per provider |
| X-V32-M01 | Medium | Same-user malware could automate or manipulate approval UI; threat model undecided | §3.3, §15 | Decision: out of scope (subject to user acceptance), consequences stated; if user puts it in scope, Phase 3 requires a trusted user-presence factor (T24-B); A/E denied approval storage/IPC/process; replay prevention | T24, T24-B | Partially resolved — awaits user acceptance at G3 |
| X-V32-M02 | Medium | Broad egress accepted as risk exposes source code to arbitrary endpoints; source code sensitivity unclassified | §13 | Classes PUBLIC/SYNTHETIC/INTERNAL/RESTRICTED; source code default INTERNAL; E deny-all; A deny-by-default with narrow provider destinations; if unenforceable, automated tasks limited to PUBLIC/SYNTHETIC unless specific residual risk accepted | T20, T21 | Resolved in design; enforcement mechanism requires local verification |
| X-V32-M03 | Medium | Slot not reserved at dispatch intent; recovery after ambiguous crash permits an extra launch | §2.1.4, §8.4 | Atomic slot reservation with `DISPATCH_INTENT`; release only on proof no invocation started; ambiguous outcomes consume; no reset; launch counts separate from provider usage | T19 | Resolved in design (testable in Phase 1 with fake adapter) |

## 22.3 Prior V3.1 findings that either reviewer marked partially resolved in V3.2

| ID | Reviewer | V3.2 status | V3.3 section | V3.3 change | Verification | V3.3 status |
|---|---|---|---|---|---|---|
| C-V31-04 (cross-account supervisor/persistence) | Claude | Partially resolved | §11.5, §11.6 | Helper architecture and persistence operations specified | T16, T18, T22, T23 | Partially resolved — requires local verification |
| C-V31-15 (Gemini fact) | Claude | Partially resolved | §5.2, §5.3 | Recorded as reviewer-reported claim with source and date; Gemini consumer OAuth DISABLED | T01 | Resolved in design; requires Phase 0 re-verification |
| X-V31-H4 (provider route and zero-cost eligibility) | Codex | Partially resolved | §5, §2.1, §6.2 | Eligibility record expanded; Go-plan conflict recorded (D-3) | T01, T02 | Requires local/account verification |
| X-V31-M1 (Windows process containment) | Codex | Partially resolved | §11 | Launcher selection criteria, logon-type test, helper, Job Object limits, nonce identity | T15–T18 | Requires local verification |
| X-V31-M5 (approval authenticity, same-user malware) | Codex | Partially resolved | §3.3, §15 | Explicit decision with consequences; T24-B path | T24, T24-B | Partially resolved — awaits user acceptance at G3 |

All other V3.1 findings were assessed RESOLVED in design by both V3.2 reviews; their V3.2 requirements are carried forward unchanged or strengthened in V3.3.

---

# 23. Reviewer disagreement register

| # | Topic | Claude position | Codex position | V3.3 handling | Status |
|---|---|---|---|---|---|
| D-1 | Severity of write-side redirection / shared worktrees | Critical (C-V32-01) | Not raised as a separate finding; no Critical findings in the Codex review | Treated as release-blocking (RB-3) under §0.4 regardless of label; requirements in §12.1/§12.2 | Severity disagreement left open; gate consequence decided |
| D-2 | Project-controlled execution surfaces | Covered partly via binary immutability (C-V32-03) and auto-executing integrated files (C-V32-07) | Explicit High finding (X-V32-H01) | Adopted in full as §6.4 and RB-5; complements C-V32-03/07 | Resolved by adoption |
| D-3 | Codex CLI automation on ChatGPT Go | Secondary-source summary of OpenAI pricing: scripting listed for Plus/Pro/Business/Enterprise/Edu/API, Go not named; credits have auto top-up | OpenAI help: Codex available across plans including Go; CLI listed as a client | Recorded as conflict in §5.3; Codex remains a candidate only; Phase 0 exit requires primary-source resolution with date | **Open — requires Phase 0 primary-source verification** |
| D-4 | Same-user malware in threat model | Recommended declaring it out of scope and adding auto-executing-file controls | Required a decision; if in scope, a separate trusted user-presence factor | Decision proposed: out of scope, with explicit consequences and auto-exec controls; in-scope path (T24-B) defined; user must accept at G3 | **Open pending user acceptance** |
| D-5 | Prior-finding traceability | Mapped Codex prior findings by topic | Could not verify Claude's individual IDs because V3.2 contained only a summary | Both complete reports were supplied for this revision; IDs mapped in §22; recommend committing both reports to the repository (separate user decision) | Partially resolved |
| D-6 | Privileged helper | Required design now (High) | Did not raise; noted Job Object breakaway and that the launcher remains a Phase 0 decision | Helper designed in §11.5; Job Objects not sole proof (§11.6) | Resolved in design; requires local verification |

---

# 24. Items requiring local Windows or account verification

None of the following can be resolved by documentation. Each requires evidence from the actual machine or account in Phase 0 / 0.5 / 0.9:
1. Windows 11 edition and build; Windows Sandbox availability; WSL2 suitability (T32).
2. Whether non-interactive sessions for A and E pass desktop/clipboard/screen isolation (T05).
3. S4U vs stored-password logon against each provider CLI's credential storage (T15).
4. Whether a non-elevated P process can enumerate/terminate A/E processes (expected no) and the helper's minimum privilege set (T16, T22).
5. Job Object breakaway and alternate process-creation behavior (T16).
6. Exact NTFS ACL strings and their effect (T03, T04).
7. Handle-based no-follow read/write implementation in Python on Windows (T06, T07, T10).
8. Per-identity network egress enforcement mechanism (T20).
9. For each provider: execution surfaces and whether each can be disabled (T13); credential storage and exposure to child commands (T14); lockability of billing/overage/top-up settings (T11, T12); Windows sandbox behavior.
10. Codex on ChatGPT Go: CLI automation eligibility, credits and auto-top-up settings (D-3).
11. Claude subscription: exact permitted Bridge route.
12. Antigravity: CLI credit setting location and lockability.
13. SQLite version and durability settings on the target filesystem (T29).
14. Laptop behavior on sleep, lid-close, Modern Standby, Defender scanning and reboot (T32).

---

# 25. Review record and authorization

V3.3 consolidates the complete Claude and Codex independent reviews of the exact V3.2 commit `79e4d49a0ed64b3755eb2907d4c8c77564a1b86c`:
- **Claude:** APPROVED WITH CONDITIONS — 1 Critical, 3 High, 3 Medium, 2 Low (C-V32-01…09).
- **Codex:** APPROVED WITH CONDITIONS — 0 Critical, 1 High, 3 Medium, 0 Low (X-V32-H01, X-V32-M01…M03).

### Required independent review of V3.3

Claude and Codex must each:
- Read the complete V3.3 document at the **exact same commit SHA**.
- Review independently; neither reviewer should receive the other's V3.3 report before completing its own.
- Check every finding in §22 and mark it RESOLVED IN DESIGN, PARTIALLY RESOLVED, UNRESOLVED or REQUIRES LOCAL VERIFICATION, with section and test evidence.
- Challenge the feasibility of the three-identity model, the privileged helper, the single-file outbox, handle-based safe writes, the execution-surface enumeration, the network policy and the atomic slot reservation.
- Re-verify provider terms, plan eligibility, billing controls and sandbox behavior from current official primary sources, with dates.
- Identify new Critical/High/Medium/Low findings.
- State which phases, if any, could be considered for a separate user decision.
- Make no file changes, installs, authentication changes, provider requests, agent runs or trading-system access.

> ## REVIEW DRAFT — NOT APPROVED FOR IMPLEMENTATION
>
> - No implementation authorization is granted.
> - No provider authentication or provider requests are authorized.
> - No software installation or local execution is authorized.
> - No trading integration or trading execution is authorized.
> - Claude and Codex must independently review the exact same V3.3 commit before any phase decision.
> - Publishing this document does not authorize Phase 0, Phase 0.5, Phase 0.9, Phase 1 or any later phase.

End of specification.