# AURIX BRIDGE — ARCHITECTURE V3.2
## Security-First, Zero-Additional-Spend, Evidence-Gated Multi-Agent Engineering Orchestration

**Version:** 3.2  
**Status:** Independent-review draft — NOT approved for implementation  
**Base:** V3.1 commit `dfadfb8514a83f40a0ec495042e2b9049e5916e1`  
**Branch:** `architecture/v3.2-review`  
**Target:** Windows 11; edition/build and security capabilities to be verified  
**Coordinator:** Python  
**Additional AI spending:** €0 maximum  
**Trading integration:** Prohibited  
**Review basis:** Claude and Codex independent reviews of the exact V3.1 commit

---

# 0. Revision purpose, scope and decision

V3.2 consolidates the independent Claude and Codex reviews of V3.1. It adds concrete requirements for desktop/session isolation, safe artifact ingestion, Git trust boundaries, provider configuration integrity, credential exposure, durable dispatch recovery, process containment, immutable approvals and provider-internal usage limits.

This is an architecture proposal only. It does not authorize implementation, installation, provider authentication, real provider requests, agent execution, repository writing workflows or any trading-system access.

**Default rule: if a required security property, provider permission, billing condition or test result is unknown, stale, contradictory or cannot be demonstrated, the capability remains disabled.**

## 0.1 How review disagreements are handled

Claude classified several attack paths as Critical; Codex found no Critical findings and classified related paths as High or Medium. V3.2 does not erase this difference or pretend the reviewers reached identical severity conclusions.

For gate design, V3.2 treats the following as **release-blocking security conditions regardless of label**:
- Agent interaction with the primary user's interactive desktop.
- Agent-controlled Git configuration or repository content reaching coordinator-identity execution.
- Agent modification of provider billing/authentication/permission settings.
- Unsafe artifact ingestion across Windows identity boundaries.
- Provider credentials readable by untrusted commands running as the agent.
- Uncertain process ownership, duplicate dispatch or unverified termination.

The final severity label remains a review judgement; the gate consequence is explicit and conservative.

## 0.2 Design principles

1. Python is the single coordinator and policy authority.
2. V2, V3.0 and V3.1 remain preserved and unchanged.
3. No paid API, pay-as-you-go, credit purchase, automatic top-up, overage or silent paid fallback.
4. Subscription access is not assumed to authorize third-party orchestration.
5. Provider credentials are never copied, extracted, brokered or shared between identities.
6. No trading account, Pocket Option, browser trading session, Telegram trading bot, trading credentials, production trading database or trade-execution path may be connected.
7. No agent can approve its own work or access the authoritative approval store.
8. An agent-writable repository is untrusted input. The coordinator must not run Git or repository tooling inside it.
9. Artifact collection must not follow agent-controlled links/reparse points or trust path strings alone.
10. No second writer starts until the previous attempt is proven stopped and reconciled.
11. Provider internal fan-out and opaque usage are treated as bounded only when the adapter can actually enforce or observe them; otherwise dispatch is blocked or the task is restricted to manual use.
12. The initial deliverable may be a manual-adapter MVP if no provider route qualifies for safe automation.
13. Dashboard, broad debate, free-hosted backups and general-purpose model routing remain deferred.

# 1. Purpose and scope

AURIX Bridge is intended to coordinate eligible AI tools as a local-first engineering team, reducing manual prompt copying while preserving human authority, provider terms, zero-spend controls, security boundaries and reliable recovery.

Potential future capabilities:
- Assign bounded engineering tasks.
- Collect structured progress and evidence.
- Request independent review.
- Preserve disagreements rather than decide by majority vote.
- Pause safely on quota, authentication, policy, process or billing uncertainty.
- Prepare handoff packages for a different eligible provider.
- Maintain an auditable record of decisions, attempts and artifacts.

The Bridge is an engineering coordinator, not an autonomous authority. Agent-generated plans, commands, code, tests and completion claims are untrusted proposals until checked by coordinator policy and, where required, a human.

# 2. Non-negotiable constraints

## 2.1 €0 additional AI spend — fail-closed dispatch

The permitted additional AI expenditure is **€0**. This is a strict policy objective, not a claim that Bridge software can control every charge inside an external provider account.

The Bridge must never:
- Use paid API fallback or pay-as-you-go inference.
- Purchase credits or trigger top-ups.
- Switch silently to a different credential, account or billing mode.
- Treat unknown quota, billing or overage state as free.
- Dispatch when an overage/credit setting is unknown, stale, expired or changed.
- Reset a task budget when it is handed to another provider.
- Rotate accounts or credentials to evade provider limits.
- Assume a provider's user-interface toggle controls a separate CLI's own credit setting.

A provider may receive a new task only when all are true:
1. Exact adapter, executable and authentication route are documented and approved.
2. Current official terms permit the intended use.
3. The user's exact account and plan eligibility are verified.
4. Billing and overage controls are verified as compatible with €0 additional spend.
5. Provider-side settings that affect billing and permissions are protected from agent modification and integrity-checked.
6. A current user attestation exists and has not expired.
7. Quota/availability evidence is sufficiently authoritative and current.
8. Task data classification is allowed for that provider.
9. Task, invocation, time and output budgets have remaining capacity.
10. The adapter can enforce its required per-invocation limits or explicitly marks the route ineligible.

If any check is false, unknown, stale, contradictory or unavailable: **block new dispatch and pause**.

### Attestation and revalidation

The evidence record identifies provider, account type (never credentials), exact route, billing/overage settings, official policy links, date checked, checker, expiry/recheck date and unresolved uncertainty. The initial expiry interval must be approved before implementation. Revalidate before each new session and after any provider/account/settings change.

An in-flight request may still consume quota after local cancellation. Record this uncertainty, stop further dispatch, reconcile provider status where possible and never claim local cancellation reverses provider-side usage.

No automatic credential substitution is allowed. API keys are not a fallback unless a genuinely free allowance, billing configuration, terms and data policy have separately been verified and approved. No provider setting may be changed without explicit user authorization.

### Evidence when provider quota is not queryable

Do not invent a numeric remaining-quota value or imply that a process-launch count equals provider usage. The Phase 0 provider record must state exactly what evidence is available:
- Provider-exposed structured quota/status, if officially available.
- Current account/billing/overage setting evidence.
- Any provider limit/error events observed.
- User attestation and its timestamp.
- Whether internal usage is opaque.

If provider usage is opaque, only a provider route with independently verified hard no-overage controls and explicit user acceptance of that limitation may be considered. If billing risk cannot be bounded, the provider remains disabled. Unknown is never re-labelled as safe.

## 2.2 Trading separation

AURIX Bridge must remain separate from AURIX Trading.

Prohibited connections and capabilities:
- Pocket Option website, API, browser session or account.
- Trading account credentials, cookies or session data.
- Telegram trading-bot accounts, groups, signals or credentials.
- Trade execution, order placement or live trade decisions.
- Trading-session control.
- Production trading database or logs containing trading secrets.

The Bridge may assist with AURIX software engineering only through a separately authorized, isolated development copy containing no trading credentials, production data or execution capability. Authorization must specify repository, branch, allowed paths and permitted actions. No default access is granted.

Agent processes must not share the primary user's interactive desktop, window station or desktop session. This is a mandatory trading-separation control, not merely an NTFS permission check.

## 2.3 Human authority

The human user remains the sole authority for:
- Enabling a provider/authentication route.
- Changing spending or data policy.
- Approving task plans that create writing/build/test work.
- Enabling a writing phase.
- Approving exact protected actions.
- Advancing or revoking a phase gate.
- Accepting a documented residual risk.

Agents may propose tasks and approvals; they cannot grant them, change policy, modify approval storage or grant themselves permissions.

# 3. Provider eligibility and adapter policy

A CLI or SDK existing does not establish eligibility.

For every provider, maintain an eligibility record:
- Official interface, version and exact executable path.
- Local installation evidence and version.
- Authentication type and exact account/plan type.
- Official terms for the exact automation pattern.
- Whether third-party orchestration is permitted.
- Billing, overage, top-up and quota evidence.
- Whether provider-side settings can be locked against agent modification.
- Data retention/training and processing-region profile.
- Native Windows sandbox/command-execution behavior.
- Whether commands, MCP servers, plugins or subagents share provider credentials.
- Internal turn/subagent controls and usage observability.
- Date checked, official source URLs, reviewer, expiry and decision.

Decision values: ENABLED, MANUAL_ONLY, DISABLED, UNKNOWN. UNKNOWN is not eligible.

| Candidate | V3.2 treatment |
|---|---|
| OpenAI Codex | Candidate only after current official documentation confirms the exact CLI automation route, ChatGPT Go account eligibility, billing/credit auto-top-up controls, Windows sandbox behavior and credential boundary. If any condition is unresolved, manual-only or disabled. |
| Claude Code | Subscription-backed third-party orchestration remains disabled/manual-only until the exact use is confirmed permitted. The review reports that native Windows command execution may be unsandboxed; any writing role must prove an adequate OS boundary (WSL2 is a candidate, not an assumed fix). Do not use an SDK/API-key route as a subscription workaround. |
| Gemini CLI | Do not assume consumer Gemini CLI OAuth is available or may be used through a third-party orchestrator. Recheck current official migration/terms. |
| Antigravity CLI | Disabled until plan eligibility, CLI-specific overage settings, admin-protected configuration, quota, internal fan-out and authentication behavior are verified. |
| Ollama/local models | Optional local runtime for low-risk non-authoritative tasks only after benchmark and loopback/network review. |
| Free hosted models | No provider is pre-approved. Each must be named and independently checked for terms, billing, data, region, quota and no-overage controls. |

Provider policies and product plans change. Recheck primary official sources at Phase 0; prior review statements are leads, not current proof.

# 4. Minimal architecture and MVP boundary

Python remains the control plane. Keep the first implementation deliberately small.

## 4.1 MVP components

1. Coordinator and policy engine.
2. One adapter contract; begin with a fake adapter.
3. Versioned immutable RunSpec/event schemas.
4. SQLite task/attempt/event store on a local filesystem.
5. Separate attempt workspaces.
6. Process supervisor and crash reconciliation.
7. Safe artifact-ingestion boundary.
8. Human review and manual-adapter path.

Defer dashboard, general task planner, broad model router, multi-agent debate, free-hosted models and model-selection heuristics. Add them only after a concrete need and phase approval.

Python 3.13, asyncio, SQLite and pytest remain candidates subject to compatibility verification. Keep dependencies minimal and hash-lock exact versions before installation. No automatic updates. FastAPI is deferred until a dashboard/API is justified.

## 4.2 Two viable MVP outcomes

**Automated single-provider MVP:** permitted only if at least one provider passes all terms, account, zero-spend, isolation, credential and process gates.

**Manual-adapter MVP:** if no provider qualifies, Bridge still implements task records, RunSpec, budgets, event/audit history, manual prompt export/import, artifact provenance, approval workflow and fake-adapter tests. The user manually carries prompts to a provider in its own approved first-party interface. Bridge must not automate sign-in, copy session tokens or scrape private provider state. Manual operation does not authorize trading data or secrets to be shared.

The manual MVP is the planned safe fallback, not a failure of the architecture.

## 4.3 Fixed initial routing

No automatic complexity scoring or recursive agent planning in the MVP. Use a human-approved fixed routing table. One active provider invocation at a time and one active writer globally.

# 5. Versioned adapter, dispatch and event contract

Every adapter implements a versioned contract, for example `adapter_contract_version = 1`.

A RunSpec includes:
- Immutable task ID and attempt ID.
- Coordinator-issued fencing token.
- Provider, model and exact version where available.
- Canonical executable identity, arguments and adapter configuration digest.
- Working directory and coordinator-assigned attempt workspace.
- Permission/sandbox profile.
- Explicit allowlisted environment profile identifier and digest.
- Input/context artifact hashes and sensitivity labels.
- Invocation, internal-turn (where enforceable), output and deadline budgets.
- Requested output schema.
- Creation timestamp and coordinator policy version.

A versioned event envelope includes:
- Event schema version and event ID.
- Task ID, attempt ID and coordinator-issued fencing token.
- Provider and process correlation identifiers where available.
- Event type and timestamp.
- Structured payload and provenance.
- Error class/retryability where known.
- Output-size, truncation and redaction metadata.

Agent-supplied tokens are untrusted claims. The coordinator compares all events and artifacts with the authoritative attempt record and current token.

Adapter operations may include probe, capabilities, authentication status, start, events, cancel and collect. Optional resume is allowed only if officially supported and tested.

## 5.1 Executable and environment integrity

Do not rely on ambient PATH lookup or shell interpretation. Resolve the executable to a canonical path; verify binary hash/signature/version as appropriate immediately before launch. For script-based CLIs, bind the runtime executable, script path, package/version and integrity evidence.

The approved action also binds:
- Exact argument vector.
- Canonical working directory.
- Allowlisted environment block and digest.
- Relevant provider configuration digest.
- Inherited-handle policy.
- MCP/plugin/project configuration policy.
- Permission/sandbox profile.

Disable project-provided MCP/plugin configuration by default. Enable only individually reviewed and pinned entries. Any change after approval invalidates approval.

## 5.2 Durable dispatch protocol

Starting an external process cannot be atomic with a SQLite transaction. Therefore define a conservative intent protocol:

1. Validate policy, eligibility, budgets, workspace, configuration hashes and current fencing token.
2. In a transaction, write a unique `DISPATCH_INTENT` event and attempt state, including immutable RunSpec digest and dispatch nonce.
3. Durably commit the intent before process creation.
4. Create the process through the selected supervisor/launcher.
5. Record observed process/job/session identifiers and `PROCESS_STARTED` in a new durable transaction.
6. Collect events and results; record all terminal states durably.
7. If the coordinator crashes at any ambiguous point, mark the attempt UNKNOWN/BLOCKED and reconcile processes before any retry. Never blindly relaunch.

Set and verify SQLite durability settings explicitly. Use `synchronous=FULL` for dispatch/ownership records unless a documented, tested alternative is approved. Record journal mode, synchronous setting, filesystem assumptions and SQLite version. Backups must use a supported consistent backup procedure and account for WAL/sidecar state; do not copy only the main database file while live.

## 5.3 Cancellation and process identity

Cancellation is a request, not proof of termination. Record cancellation requested, supervisor response, process/job identifiers, observed exits and any unknown descendants. Do not release writer ownership or retry until the supervisor proves the approved process boundary is empty.

Coordinator crash behavior must be explicit: default candidate is kill all provider/agent processes in the attempt containment boundary, mark attempt INTERRUPTED/UNKNOWN, preserve evidence and require reconciliation before restart. The exact mechanism is a Phase 0 decision.

# 6. Bounded delegation and provider-internal usage

Agent messages are untrusted claims and never directly change coordinator state.

Initial conservative limits:
- Delegation depth: 1; no recursive delegation.
- Child tasks: 0 by default.
- Challenge/review rounds: 1.
- Provider invocations per task: 3 total across providers and retries.
- Retry count: 1, included in total invocation budget.
- One active provider invocation at a time.
- Fixed task wall-clock deadline.
- User-defined daily invocation ceiling.
- Maximum input/context and output sizes set before dispatch.

These are Bridge-level ceilings, not proof of provider usage ceilings.

## 6.1 Define the accounting unit

Each adapter must document what its counter measures:
- Process launches.
- Top-level CLI sessions.
- Provider API requests/model turns, if officially observable.
- Internal subagent/tool turns, if officially observable.
- Provider-reported quota/credit consumption.

Never call a process launch a model request. Never claim an internal-turn cap if the provider does not expose or enforce it.

Where supported, set provider-side maximum turns, disable internal subagents where possible, enforce wall-clock and output limits, and record provider-reported usage. If internal fan-out is opaque, record usage as UNKNOWN. If no independently verified no-overage boundary exists, block automated dispatch. Agent-written claims about usage are not evidence.

Task plans and proposed writing/build/test tasks require human approval before dispatch. Handoff and retries do not reset task-wide budgets.

## 6.2 Completion verification

Agent completion or limit messages are claims only. Coordinator verification requires:
1. Expected outputs exist and match the artifact manifest.
2. Artifacts are within approved scope.
3. Hashes, provenance, attempt identity and fencing token match.
4. Required tests are rerun in a fresh controlled environment.
5. No forbidden path, credential, policy or protected file changed.
6. Independent review and human approval are complete where required.

# 7. Attempt ownership, fencing and immutable snapshots

Every writer attempt receives a monotonically increasing coordinator-issued fencing token. Bind it into:
- Attempt record.
- RunSpec.
- Event envelope.
- Artifact manifest.
- Approval record.
- Coordinator acceptance/integration decision.

Agent-supplied token values never establish authority. The coordinator checks token and attempt identity against its current authoritative state.

Each attempt gets a unique workspace. An old attempt must not be able to modify a later attempt or preserved evidence. After a process is confirmed stopped, copy validated artifacts into coordinator-owned immutable staging, hash them, record a manifest and remove agent write access to the prior workspace. Profile-level instruction/memory files and caches must be reset or checked against a baseline before reuse; if this cannot be reliably controlled, use a fresh isolated profile or disable provider reuse.

Approval applies to a coordinator-owned immutable snapshot, not a mutable live workspace. Execute or integrate only from the approved snapshot. Any content or environment change invalidates approval.

# 8. Windows isolation, desktop separation and process containment

A separate Windows user account and NTFS ACLs are necessary but not sufficient. Agent processes must not share the primary user's interactive desktop/session/window station.

## 8.1 Desktop/session boundary

Agent processes must run non-interactively in a separate session/window station, never on the user's interactive desktop. A scheduled task configured to run whether the agent user is logged on or not is a candidate only; it must be tested. Do not use `runas` or `CreateProcessWithLogonW` in a way that places agent processes on the primary user's interactive desktop.

The test must prove agent fixture processes cannot:
- Enumerate or interact with primary desktop windows.
- Send input to a primary-user test window.
- Read or write the primary clipboard.
- Capture the primary screen.
- Access primary browser profiles, Telegram Desktop profile, AURIX folders or unrelated private data.

A separate account does not prove desktop isolation. If the test cannot be passed, all agent process execution that could interact with the desktop is disabled.

Provider sign-in should use a provider-approved non-interactive/device-code flow where supported. Do not invent a login mechanism or persistently expose an interactive primary desktop to an agent.

## 8.2 Identity, ACL and profile

Preferred candidate:
- Coordinator and approval store under primary user identity.
- Agent under a separate standard, non-admin Windows identity.
- Explicit NTFS ACLs for coordinator state, workspaces, profile and protected files.
- Provider authentication under agent identity only through an approved route.
- No credential-store copying.
- No elevation for the Bridge coordinator.
- One-time administrator setup, if required, is a separate, itemized and user-approved phase.

Windows edition/build must be recorded. Windows Sandbox is not assumed available; verify edition support. WSL2 is a candidate boundary, not a guarantee. Claude's native Windows sandbox status must be recorded per current official documentation.

## 8.3 Process supervisor and containment

Phase 0 must select and document the actual launcher/supervisor. Specify:
- Agent user SID and logon/session type.
- Profile loading and environment construction.
- Window station/desktop behavior.
- Job Object or equivalent containment.
- Child-process inheritance and breakaway policy.
- Whether processes can be created through alternate mechanisms such as WMI.
- Kill-on-close and coordinator-crash behavior.
- How the primary coordinator can terminate and enumerate agent processes across identities.
- How scheduled tasks, Run keys, Startup entries and other persistence are detected and removed.
- Exact process identity, including runtime executable and CLI script/package.

A Job Object is not assumed to capture every possible child process. Test ordinary children, alternate process creation, breakaway attempts and persistence. If a privileged helper is needed, its narrow purpose, code, ACL and attack surface require separate review. The Bridge itself must never run elevated.

Before retry, require zero surviving processes under the agent identity within the defined scope, no active scheduled task or persistence entry capable of relaunching the attempt, and a reconciled attempt record. If that cannot be proven, BLOCKED.

## 8.4 Network boundary

Phase 0 must choose between an enforced per-agent network policy and a documented accepted risk. Do not assume Windows Firewall filters per user in the required way. Do not apply a system-wide block that disrupts the user's normal computer use.

Document reachable destinations, DNS/proxy behavior, local network exposure and whether the agent can reach unrelated endpoints. If filtering is chosen, test a blocked synthetic destination. If filtering cannot be enforced, record the residual exfiltration risk and keep sensitive data out of agent context. No trading endpoints or trading data are permitted.

# 9. Provider configuration, billing integrity and credentials

## 9.1 Protect billing and permission settings

Provider CLI settings may be writable by the same agent identity that launches the CLI. This can undermine the €0 policy if an agent changes overage, billing, authentication precedence or permission settings.

Requirements:
- Identify every provider setting that affects billing, credit overage, authentication, tools, permissions and sandbox mode.
- Where supported, enforce critical settings through administrator-owned managed policy or files that the agent identity cannot modify.
- For other providers, use administrator-owned/read-only configuration only where the provider supports that configuration model.
- Compute approved configuration hashes and check them before every dispatch.
- On any mismatch, unexpected file, missing setting or inability to enforce a setting, block dispatch and raise a review event.
- A provider whose overage setting cannot be locked against agent modification remains disabled.
- No broad administrator rights for the Bridge or agent.

For Claude, evaluate official managed-settings mechanisms and force the intended subscription login route only if current documentation supports it. For Antigravity and Codex, verify the exact CLI-level billing and top-up settings rather than relying on an application UI toggle. Do not assume any particular configuration key remains valid; pin source and date.

## 9.2 Credential boundary for commands

A separate agent identity protects the primary user's profile, but does not automatically protect the provider credential readable by the agent identity. Shells, build/test commands, MCP servers and child processes running as that same identity may be able to read provider CLI auth files or OS credential stores.

Before enabling any provider-launched command execution, prove whether untrusted child commands can access or export the provider's authentication material. Do not pass access tokens through inherited environment variables. Use provider deny rules only as defense in depth, not proof.

If the provider CLI and untrusted command execution share an identity/credential boundary and that credential cannot be protected, the provider may be restricted to read-only/manual use; build/test/writing execution remains disabled. Do not extract tokens or copy credentials into another process to work around this limitation.

## 9.3 Output secret scanning and incident response

Scan/redact all agent output before storage, display, logging or forwarding to another provider. Scan context packs, files, diffs, events, stderr/stdout and artifact manifests. Secret scanning is imperfect; do not promise complete prevention.

A detected token/credential-like value triggers:
1. Stop new dispatch and pause the affected provider.
2. Quarantine the output and prevent forwarding.
3. Record an incident without copying the secret into logs.
4. Notify the user to assess provider sign-out/revocation/rotation through the provider's official controls.
5. Resume only after human review and a fresh eligibility check.

# 10. Safe artifact ingestion and Git trust boundary

Agent workspaces are untrusted. A coordinator process running under the primary identity must never run Git or repository tooling inside a repository or `.git` directory writable by the agent.

## 10.1 Patch-only handoff

The agent exports a patch and a manifest as untrusted data. The coordinator:
- Accepts only explicitly allowed paths.
- Rejects all paths under `.git/`.
- Rejects symbolic links, submodules, junctions and all unexpected reparse points.
- Rejects changes to `.gitattributes`, `.gitmodules`, hooks and other prohibited repository metadata unless a separately reviewed exception is approved.
- Rejects absolute paths, traversal, alternate data streams and path aliases outside the allowlist.
- Does not use `safe.directory=*`.
- Does not trust Git status/diff output produced by the agent as authoritative.

The coordinator validates the patch as data, then applies it only in a clean clone/worktree owned by the coordinator, with Git hooks, fsmonitor, external diff, filters and ambient config disabled or pinned to a reviewed configuration. No repository command runs against the agent-writable repository. A clean clone is created from a pinned trusted base commit.

## 10.2 Safe artifact collection

Do not perform a path check and later open the path by name; this creates a time-of-check/time-of-use race. Do not recursively follow agent-controlled directory entries.

The collector must:
- Enumerate entries without following links/reparse points.
- Reject reparse points, junctions, symbolic links, mount points and unsupported file types.
- Open files using a handle-based strategy that verifies the opened object's identity and location; do not rely on string-prefix checks alone.
- Reject alternate data streams and unexpected hard-link behavior unless explicitly handled and tested.
- Copy accepted bytes into coordinator-owned staging only after validation.
- Hash the copied bytes and bind them to task, attempt and fencing token.
- Ensure the agent cannot modify the coordinator-owned snapshot after collection.
- Apply output size limits and secret scanning before storage/forwarding.

The exact Windows API/library implementation is a Phase 0 design item. If safe handle-based validation cannot be implemented and tested, artifact ingestion is disabled.

## 10.3 Required hostile fixtures

Test:
- A junction to a sentinel directory accessible only to the coordinator.
- Junction replacement between enumeration and open.
- Symlinks and other reparse points.
- Alternate data streams and path traversal.
- Git hooks, `core.fsmonitor`, `core.hooksPath`, external diff, filter drivers and hostile `.gitattributes`.
- Junctions and links in patch content.
- A `safe.directory` wildcard.
- A canary proving no planted code executes.
- A patch attempting to change protected paths or repository metadata.

All hostile fixtures must be rejected without reading protected sentinel content or executing planted code.

# 11. Human approval and immutable action execution

For MVP, prefer a local interactive CLI approval under the primary human identity; dashboard remains deferred.

A human approval must be an interactive, single-use confirmation that displays the canonical action digest and affected paths. A non-interactive process under the primary user identity must not be able to approve automatically. Define whether primary-account malware is outside the threat model; OS identity alone does not prove human intent.

Approval binds:
- Task ID, attempt ID and fencing token.
- Immutable coordinator-owned snapshot digest.
- Canonical executable path and binary/script/package integrity.
- Exact arguments and working directory.
- Allowlisted environment and digest.
- Provider configuration digest.
- Inherited handles and permission/sandbox profile.
- Affected paths and action type.
- Expiry, nonce/single-use identifier and approver identity.

Sanitize terminal display: escape ANSI/control sequences and flag bidirectional/invisible Unicode controls. The approval screen must display the immutable snapshot, not a live agent workspace. Changing the workspace after approval must not affect the action. Reusing an approval must fail.

If a dashboard is proposed later, require loopback-only binding, authentication, Host/Origin checks, CSRF protection, no agent-accessible IPC, expiry, single-use tokens and digest binding.

# 12. Persistence, audit and recovery

SQLite is suitable for a single-host coordinator only on a local filesystem. Do not use a network/shared filesystem for the authoritative WAL database.

Requirements:
- Transactional state changes and atomic task claims.
- Single coordinator instance or robust single-instance lock.
- Unique task, attempt, event, dispatch nonce and artifact IDs.
- Durable pre-launch dispatch-intent protocol.
- Explicit journal and synchronous settings, verified at startup.
- WAL-aware backup/restore procedure.
- Schema migration/rollback tests.
- Disk-full and abrupt-termination handling.
- Orphan process reconciliation.
- Retention/deletion rules for prompts, outputs, logs and backups.
- Backups protected by ACLs equivalent to the authoritative database.
- Hash-chained event log only if tamper-evidence is claimed and tested.

A crash or uncertain provider response produces UNKNOWN/BLOCKED, not assumed success. Never retry until prior process and attempt ownership are reconciled. The database is not described as tamper-proof merely because it is append-only at the application layer.

# 13. Dependencies and open-source reuse

Keep dependencies minimal, exact-version pinned and hash-locked. No automatic updates. Review transitive dependencies, licences, maintenance and advisories before installation.

- **Runquay:** reference-only; no adoption or copied code until pinned source, licence, Windows behavior, credentials and security model are reviewed.
- **Ollama:** optional local runtime; loopback-only binding must be verified. It is not a security boundary.
- **LiteLLM:** excluded from MVP. Reconsider only with a documented need and fresh supply-chain review.
- Other orchestration frameworks remain unselected until a concrete requirement exists.

No account rotation, quota evasion, credential harvesting or subscription-session brokerage.

# 14. Local model policy

The target laptop has 16 GB RAM and Intel integrated graphics; local model usefulness is unverified. Benchmark before use.

If evaluated, initially restrict local models to low-risk, non-authoritative classification, summarisation or first-pass secret-pattern detection. They cannot approve work, determine provider eligibility, authorize actions or replace independent review.

Record exact model/version/quantization/licence, memory use, CPU/GPU behavior, latency and benchmark outcomes. Verify Ollama loopback binding and network exposure. Disable if quality or resource use is inadequate.

# 15. Testing and verification

All tests are labelled fixture-based, automated-isolated or manual. Never use real paid requests to simulate quota exhaustion. Never send secrets or trading data in tests.

Required test families:
1. Provider eligibility, exact plan, terms, no-overage settings and forbidden-auth rejection.
2. Missing/expired attestation, stale/unknown quota, billing/config hash mismatch and top-up change.
3. Agent-generated nested tasks, review loops, internal fan-out and total invocation ceilings.
4. Fake TASK_COMPLETED/LIMIT_REACHED text; coordinator must not trust claims.
5. Desktop/session/window/clipboard/screen isolation.
6. Agent attempts to access browser profiles, Telegram profile, AURIX folders, primary profile, approval DB and event store.
7. Git hooks/config/filter/fsmonitor/junction/symlink and hostile patch fixtures; prove no planted code executes.
8. Artifact ingestion reparse-point, TOCTOU, alternate-stream and protected-sentinel tests.
9. Provider configuration tampering and hash mismatch.
10. Synthetic provider credential read/export attempts by child commands, shell, build/test and MCP fixture processes.
11. Secret redaction in every output channel and incident response.
12. Process cancellation, orphan/persistence detection, cross-account termination and coordinator crash.
13. Dispatch-intent crash injection before commit, after commit/before launch, after launch/before PID record, and after response/before result record.
14. SQLite FULL durability configuration, WAL backup/restore, disk-full and crash recovery.
15. Stale attempt events/artifacts, fencing-token forgery and old workspace writes.
16. Approval display escape/bidi characters, changed executable/environment/config, workspace mutation and replayed approval.
17. Malformed/truncated event streams, unknown event, oversized output, timeout and resume.
18. Network boundary and synthetic blocked destination.
19. Windows edition/build, long paths, Defender locks, sleep/reboot and line endings.
20. Bridge never runs elevated; admin setup, if any, is explicit and separate.

Each test records test ID, fixture/environment, exact revision, result, timestamp, reviewer and evidence hash. Failed or missing security tests block the relevant gate.

# 16. Phased roadmap and evidence gates

No phase is automatically authorized by approval of this document. Each phase needs a separate explicit user decision. Gate evidence must be dated, pinned to exact source/document revisions, reviewed by a named human and include unresolved risks. Missing, stale, contradictory or failed evidence blocks advancement.

## Phase 0 — Read-only feasibility and threat-model audit

Allowed scope: documentation review, local read-only inventory and threat-model design. No installs, provider authentication changes, provider requests, agent runs or writing.

Deliver:
- Provider eligibility matrix for exact plans/routes, including ChatGPT Go, Claude Pro, Gemini/Antigravity; verify official terms and current dates.
- Codex Go eligibility and any credit/auto-top-up controls from primary official sources.
- Provider-specific billing/permission settings and whether admin-locking is supported.
- Native Windows sandbox and command execution behavior per provider.
- Credential boundary analysis for child commands.
- Windows edition/build and desktop/session isolation feasibility.
- Actual process launcher/supervisor design, cross-account stop/enumeration and persistence checks.
- Network filtering decision and residual risk.
- Safe artifact-ingestion API/design and Git patch-only trust boundary.
- SQLite durability/dispatch-intent protocol.
- Manual-adapter MVP acceptance criteria.
- One-time administrator setup plan, listing every change and privilege requirement.
- Dependency/reuse and data classification decision.

**Exit evidence:** complete dated matrix and threat model; unresolved high/blocking risks listed; human gate.

## Phase 0.5 — Authorized read-only capability check

Only after Phase 0 and a separate explicit user authorization. Exact provider route must be permitted, eligible and pass billing/data gates. Harmless synthetic input only. No credential copying, writing, build/test execution or trading access. If any condition remains unknown, do not make a provider request.

## Phase 0.9 — One-time administrator setup (only if needed)

Separate, optional, explicit gate. Bridge itself never runs elevated. Before any change, present an itemized list of accounts, ACLs, managed settings, scheduled tasks, firewall rules, WSL2/Sandbox changes and rollback steps. User must approve each class of change. Record setup evidence and verify coordinator/agent remain non-admin. If unnecessary, skip.

## Phase 1 — Fake-adapter foundation

One coordinator, versioned schemas, SQLite local store, fake adapter, task state machine, budgets, durable dispatch-intent simulation, fencing and safe artifact fixtures. No real provider and no agent writing. Human gate required.

## Phase 2 — Isolated read-only provider or manual adapter

If a provider route passes every gate, one provider may be used read-only with proven session isolation, configuration lock, credential policy, process containment and zero-spend evidence. Otherwise use manual-adapter MVP with the user carrying prompts through the provider's own permitted interface. Human gate required.

## Phase 3 — Controlled writing (disabled by default)

Requires all of:
- Separate standard identity and non-interactive desktop/session isolation proven.
- Approval store and primary profile inaccessible.
- Provider billing/permission configuration locked and hash-checked.
- Credential boundary proven for every command/tool that can execute.
- Git patch-only integration and hostile repository fixtures pass.
- Artifact ingestion rejects reparse points and TOCTOU attacks.
- Immutable snapshots and action-digest approval pass.
- Process termination, persistence detection and crash recovery pass.
- Tests/builds run under a separately constrained execution identity, not coordinator identity.
- Fresh rerun and human review before integration.

If any condition fails, writing remains disabled. No same-user fallback.

## Phase 4 — Second provider and independent review

Add one provider at a time after the complete eligibility and security gate. Blind review and global budgets remain enforced.

## Phase 5 — Local model evaluation

Optional low-risk evaluation only after core gates. Benchmark and verify loopback/network controls.

## Phase 6 — Bounded multi-agent collaboration

Only after stable single-provider/manual operation. Structured messages, one challenge round, no recursive delegation by default, hard global budgets and human-approved task plans.

## Phase 7 — Optional free-hosted providers

Deferred. A provider must be named and verified for terms, account eligibility, billing isolation, no-overage controls, quota, data policy and region. No restricted data by default. Human gate.

## Phase 8 — Optional dashboard

Only after CLI approval/coordinator security is validated. Dashboard cannot bypass approval identity or policy. Full authentication, origin, CSRF, IPC and digest tests required.

# 17. Success criteria

AURIX Bridge is successful only when:
1. Eligible providers collaborate without manual prompt copying where permitted; otherwise manual-adapter mode remains honest and usable.
2. No provider is enabled on unresolved or prohibited authentication.
3. Unknown billing/overage/config state blocks dispatch.
4. No paid fallback, top-up, account rotation or quota evasion occurs.
5. Task-wide budgets persist across retries and handoffs.
6. Provider internal usage is accurately bounded or marked opaque; opaque unsafe routes remain disabled.
7. Agent processes cannot interact with the primary desktop, clipboard or screen.
8. Coordinator never executes agent-planted repository code.
9. Artifact ingestion cannot escape the workspace through reparse points or races.
10. Provider billing/permission settings cannot be modified by agents.
11. Provider credentials are not exposed to untrusted child commands.
12. No stale or duplicate writer can be accepted or integrated.
13. Dispatch intent and recovery survive crashes without duplicate launch.
14. Human approvals bind immutable exact actions and cannot be forged/replayed by agents.
15. Evidence and disagreements retain provenance.
16. Trading systems, credentials and execution paths remain inaccessible.
17. Additional AI expenditure remains €0 under verified provider/account controls; otherwise provider automation remains disabled.

# 18. Review record and authorization

V3.2 consolidates these reviews of the exact V3.1 commit `dfadfb8514a83f40a0ec495042e2b9049e5916e1`:

- **Claude:** APPROVED WITH CONDITIONS; identified three Critical findings and additional High/Medium/Low findings. Required changes include desktop/session isolation, Git trust boundary, provider billing configuration protection, process containment, immutable workspaces, output secret redaction, provider eligibility, internal fan-out limits and approval snapshot integrity.
- **Codex:** APPROVED WITH CONDITIONS; identified four High and five Medium findings. Required changes include safe artifact ingestion, credential boundary for child commands, durable dispatch intent/SQLite durability, explicit Windows process containment, fencing tokens in schemas, approval environment binding and honest provider-usage accounting.

The severity labels differ. V3.2 retains the underlying scenarios and makes the gate consequences conservative rather than choosing a lower label by vote.

### Required independent review of V3.2

Claude and Codex must each:
- Read the complete V3.2 document at the exact commit SHA.
- Review independently; one reviewer should not be given the other's report before completing its own review.
- Check every prior finding and mark RESOLVED, PARTIALLY RESOLVED or UNRESOLVED with section/test evidence.
- Challenge feasibility of the Windows desktop/session boundary, credential isolation, Git patch-only process, reparse-point-safe artifact collection, process supervisor and dispatch-intent protocol.
- Verify provider terms, plan eligibility, billing controls and sandbox behavior from current official primary sources with dates.
- Identify any new Critical/High/Medium/Low findings.
- State which phases, if any, are safe to begin.
- Make no file changes, installs, authentication changes, provider requests, agent runs or trading-system access.

**Current status: V3.2 REVIEW DRAFT — NOT APPROVED FOR IMPLEMENTATION.** Publishing this document does not authorize Phase 0, Phase 0.5, Phase 0.9, installation, provider authentication, real provider requests, agent execution, writing or trading-related integration. Phase 0 read-only work also requires a separate explicit user decision. The first permitted implementation candidate is Phase 1 with a fake adapter only, after its own gate.
