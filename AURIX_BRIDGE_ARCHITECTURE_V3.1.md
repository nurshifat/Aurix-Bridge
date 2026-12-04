# AURIX BRIDGE — ARCHITECTURE V3.1
## Security-First, Zero-Additional-Spend, Bounded Multi-Agent Engineering Orchestration

**Version:** 3.1  
**Status:** Review draft — NOT approved for implementation  
**Base document:** V3.0 at commit `a3a9cbe3b76adc96f0fd3dd69b2149bf5ab41cf5`  
**Target platform:** Windows 11 (exact edition/build to be verified)  
**Coordinator language:** Python  
**Additional AI spending permitted:** €0  
**Trading integration:** Prohibited  
**Review basis:** Claude V3 review and independent V3 review (NOT APPROVED)

---

# 0. Revision purpose and decision

V3.1 consolidates the findings from two independent V3 reviews. It deliberately narrows the first implementation and strengthens the security, provider-eligibility, zero-spend, isolation, recovery and approval requirements.

**This revision is an architecture proposal, not implementation authorization.** No provider adapter, installation, authentication change, repository write workflow, dashboard or agent execution is authorized by this document.

The two reviews are treated as required engineering input. Where a provider's terms, account eligibility or technical behavior are uncertain, the default is **disabled / manual-only / no dispatch**.

## 0.1 Design decisions carried into V3.1

1. Python remains the single coordinator and policy authority.
2. V2 and V3.0 remain preserved; V3.1 is a separate revision.
3. No paid API, pay-as-you-go, credit purchase, automatic top-up, overage or silent paid fallback.
4. Subscription access is not assumed to authorize third-party orchestration.
5. Provider credentials and sessions must never be copied, extracted, brokered or shared between agents.
6. No trading account, Pocket Option, Telegram trading bot, trading credentials, production trading database or trade-execution path may be connected.
7. No agent may approve its own work or access the authoritative approval store.
8. Git worktrees are workspace organization, not a security boundary.
9. No second writer may start until the previous writer is proven stopped and its attempt reconciled.
10. The first MVP is one eligible provider, one isolated attempt workspace, bounded execution, durable evidence and human review.
11. Dashboard, broad multi-agent debate, free-hosted backups and general-purpose model routing are deferred.
12. If the required Windows isolation cannot be demonstrated, all agent writing/build/test execution remains disabled.

# 1. Purpose and scope

AURIX Bridge is intended to coordinate eligible AI tools as a local-first engineering team. It should reduce manual prompt copying while preserving human authority, provider terms, cost limits, evidence provenance and safe recovery.

Potential future capabilities:
- Assign bounded engineering tasks.
- Collect structured progress and evidence.
- Request independent review.
- Preserve disagreements rather than decide by majority vote.
- Pause safely on quota, authentication, policy or process uncertainty.
- Prepare handoff packages for a different eligible provider.
- Maintain an auditable record of task decisions and artifacts.

The Bridge is an engineering coordinator, not an autonomous authority. Agent-generated plans, commands, test results and completion claims are untrusted proposals until checked by coordinator policy and, where required, a human.

# 2. Non-negotiable constraints

## 2.1 €0 additional AI spend: fail-closed dispatch policy

The permitted additional AI expenditure is **€0**. This is a strict policy objective, not a claim that Bridge software can control every charge inside an external provider account.

The Bridge must never:
- Use paid API fallback or pay-as-you-go inference.
- Purchase credits or trigger top-ups.
- Switch silently to a different credential, account or billing mode.
- Treat an unknown quota or billing state as free.
- Dispatch when an overage/credit setting is unknown, stale, expired or changed.
- Reset a task's budget when it is handed to another provider.
- Use account rotation or multiple accounts to evade a provider limit.

### Required dispatch contract

A provider may receive a new task only when all are true:
1. Its exact adapter and authentication route are documented and approved.
2. Current official terms permit the intended use.
3. The user's account and plan eligibility are verified.
4. Billing and overage controls are verified as compatible with €0 additional spend.
5. A current user attestation exists and has not expired.
6. The quota/availability state is sufficiently authoritative and current.
7. The task's data classification is allowed for that provider.
8. The task and invocation budgets have remaining capacity.

If any check is false, unknown, stale, contradictory or unavailable: **block new dispatch and pause**.

### Attestation and revalidation

The evidence record must identify provider, account type (never credentials), exact authentication route, billing/overage settings checked, official policy links, date checked, checker, expiry/recheck date and unresolved uncertainty. The initial expiry interval must be conservative and explicitly approved before implementation. Revalidate before each new session and after any provider/account/settings change. A provider with no reliable way to verify a no-overage mode remains disabled.

An in-flight request may still consume provider quota after local cancellation. The Bridge must record this uncertainty, stop further dispatch, reconcile provider status where possible and never claim that local cancellation reverses provider-side usage.

No automatic credential substitution is allowed. API keys are not a fallback unless a specific genuinely free allowance, billing configuration, terms and data policy have separately been verified and approved. No provider setting may be changed without explicit user authorization.

## 2.2 Trading separation

AURIX Bridge must remain separate from AURIX Trading.

Prohibited connections and capabilities:
- Pocket Option website, API, browser session or account.
- Trading account credentials or cookies.
- Telegram trading-bot accounts, groups or signal feeds.
- Trade execution or order placement.
- Trading-session control or live trade decisions.
- Production trading database, logs containing trading secrets, or live trading environment.

The Bridge may assist with AURIX software engineering only through a separately authorized, isolated development copy containing no trading credentials, production data or execution capability. That authorization must specify repository, branch, allowed paths and permitted actions. No default access is granted.

## 2.3 Human authority and approval

The human user remains the sole authority for:
- Enabling a provider/authentication route.
- Changing spending or data policy.
- Approving task plans that create writing/build/test work.
- Enabling a writing phase.
- Approving exact protected actions.
- Advancing or revoking a phase gate.

Agents may propose tasks and approvals; they cannot grant them, change policy, modify the approval store, or grant themselves permissions.

# 3. Provider eligibility and adapter policy

No provider is considered eligible merely because its CLI or SDK exists.

For each provider, maintain an eligibility record:
- Official product and interface name/version.
- Exact executable or SDK entry point.
- Local installation evidence and version.
- Authentication type and account/plan type.
- Official terms/policy evidence for this exact automation pattern.
- Whether subscription credentials may be used in a third-party coordinator.
- Billing, overage and quota evidence.
- Data retention/training and processing-region profile.
- Supported operating systems and process behavior.
- Date checked, source URLs, reviewer and expiry.
- Decision: ENABLED, MANUAL_ONLY, DISABLED, or UNKNOWN.

**UNKNOWN is not eligible.** Keep a provider manual-only if its native product may be used by the user but third-party automation permission is unresolved. Do not copy or broker credentials to make an integration work.

| Candidate | V3.1 treatment |
|---|---|
| OpenAI Codex | Candidate for first adapter only after official interface, local install, account eligibility, billing controls and Windows process behavior are verified. Do not assume subscription usage is free or eligible. |
| Claude Code | Keep subscription-backed automation disabled/manual-only until the exact private Bridge use and authentication route are confirmed as permitted by current official Anthropic policy. Do not use an SDK/API-key route as a subscription workaround. |
| Gemini CLI | Keep automated OAuth integration disabled while third-party orchestration/piggybacking eligibility is unresolved. Verify current official policy and account route before any adapter. |
| Antigravity | Candidate only after local availability, supported headless interface, plan eligibility, quota and overage controls are verified. Variable quotas or optional credit overages must not be assumed safe. |
| Ollama/local models | Optional local runtime, not assumed capable. Restrict initial use to low-risk, non-authoritative assistance after security and hardware benchmarks. |
| Free hosted models | Not an eligible provider list. No hosted provider until named, policy-checked, billing-checked, data-reviewed and explicitly approved. |

Provider policies and product plans change. Recheck official documentation at the time of Phase 0; do not rely on old review statements as current proof.

# 4. Minimal architecture and MVP boundary

Python is the control plane. Keep the first implementation intentionally small.

## 4.1 MVP components

1. **Coordinator:** sole policy and dispatch authority.
2. **Single-provider adapter:** one verified eligible provider only.
3. **Run contract:** versioned immutable invocation and event schemas.
4. **Task/attempt store:** SQLite on a local filesystem.
5. **Attempt workspace:** isolated per task attempt.
6. **Process supervisor:** tracks process tree and confirms termination.
7. **Verification collector:** accepts artifacts and test reports as untrusted evidence.
8. **Human review step:** explicit review before any approved integration.

Defer the dashboard, general task planner, broad model router, multi-agent debate engine, free-hosted models and account-wide quota prediction. Add them only after the MVP demonstrates a concrete need and passes its gates.

Python 3.13, asyncio, SQLite and pytest remain candidates, subject to compatibility verification. Avoid unnecessary dependencies. Pin exact dependency versions and hashes before installation. No automatic dependency updates. FastAPI is deferred until a dashboard/API is justified and its security design is approved.

## 4.2 Fixed initial routing

Do not implement automatic complexity scoring or recursive agent planning in the MVP. Use a human-approved, fixed routing table. The coordinator enforces it; agents cannot change it.

The initial concurrency cap is one provider invocation at a time and one active writer globally. A task may have multiple attempts historically, but never more than one live writer.

# 5. Versioned adapter and invocation contract

Every adapter must implement a versioned contract, for example `adapter_contract_version = 1`.

A `RunSpec` must include:
- Immutable task ID and attempt ID.
- Provider, model and exact version when available.
- Exact executable identity and argument vector.
- Working directory and workspace identity.
- Permission/sandbox profile.
- Input/context artifact hashes and sensitivity labels.
- Invocation budget and deadline.
- Requested output schema.
- Creation timestamp and coordinator policy version.

A versioned event envelope must include:
- Event schema version and event ID.
- Task ID, attempt ID and provider.
- Event type and timestamp.
- Provider/process correlation IDs where available.
- Structured payload and provenance.
- Error class and retryability where known.
- Output-size and redaction metadata.

Adapter operations:
- `probe()`
- `capabilities()`
- `authenticate_status()`
- `start(RunSpec)`
- `events()`
- `cancel()`
- `collect()`
- Optional `resume()` only where officially supported and tested.

Cancellation is a request, not proof of termination. The supervisor must observe process exit and terminate/confirm the complete process tree before releasing writer ownership. Unknown event types, malformed streams, output truncation, partial results and nonzero exits must be represented explicitly. Exit code zero or an agent's success message is not sufficient proof of task completion.

Raw provider output must have defined maximum size, redaction, retention and provenance handling. Do not inspect undocumented credential/session files or reverse-engineer private usage endpoints.

# 6. Bounded task delegation and collaboration

Agent messages are untrusted claims. They are never executable instructions and never directly change coordinator state.

Initial hard limits must be configurable but conservative, globally enforced and approved before implementation:
- Delegation depth: **1** (no recursive delegation).
- Child tasks per parent: **0 by default**; any later nonzero allowance requires a phase revision and human approval.
- Challenge/review rounds: **1**.
- Provider invocations per task: **3 total across all providers and retries**.
- Retry count: **1**, included in the invocation total.
- One active provider invocation at a time.
- A wall-clock deadline per task, set before dispatch.
- A global daily invocation ceiling, set by the user before dispatch.

If any limit is reached, pause and request human direction. Handoff, retry or provider change must not reset task-wide budgets. No automatic recursive fan-out.

Task plans and any proposed writing/build/test tasks require human approval before dispatch. Agent outputs may propose child tasks, but the coordinator must reject them unless separately approved. The coordinator—not an agent—decides whether a message represents a genuine provider limit.

Message types may include TASK_PROPOSAL, ASSIGNMENT, PROGRESS, QUESTION, FINDING, COUNTERARGUMENT, EVIDENCE, REVIEW, DISAGREEMENT, HANDOFF_REQUEST, PROVIDER_LIMIT_EVENT, COMPLETION_CLAIM and FAILURE_CLAIM. Claims such as TASK_COMPLETED or LIMIT_REACHED are not trusted as facts.

## 6.1 Completion verification

An agent's completion claim is only a claim. The coordinator may mark an attempt verified only after checking:
1. Expected outputs exist and match the declared artifact manifest.
2. Artifacts are within the approved workspace and scope.
3. Required hashes and provenance are recorded.
4. Required tests were run by an approved test process and results are independently collected.
5. No forbidden path, credential, policy or protected file was changed.
6. Required independent review and human approval are complete.

A test report produced by the agent itself is untrusted until rerun in a fresh controlled environment.

## 6.2 Blind independent review

Where independent review is required, the reviewer initially receives the specification, base revision, exact diff/artifact hashes and relevant independently collected test evidence. It does not receive the implementer's self-assessment or defence until its initial findings are recorded. Preserve the original review and all challenge rounds.

# 7. Task states, ownership and fencing

Task states and attempt states are separate. All state transitions are coordinator-validated and transactionally recorded.

A single active-writer rule is insufficient if an old process survives a lease expiry. Every writer attempt therefore receives a monotonically increasing **fencing token**. The coordinator records the current token and accepts artifacts or integration requests only from the current attempt/token. A stale attempt can never be accepted or integrated after a newer token is issued.

Lease expiry is not proof that a process stopped. Before retry/handoff:
1. Stop dispatch.
2. Request cancellation.
3. Confirm process-tree termination using the supervisor.
4. If termination cannot be proven, keep the task BLOCKED and do not start another writer.
5. Preserve the complete attempt workspace and manifest.
6. Reconcile database state, artifacts and provider-side uncertainty.
7. Only then issue a new fencing token and attempt.

Preserve tracked, untracked and relevant ignored files, hashes, base revision, workspace manifest and process metadata before retry. Never silently overwrite or discard uncertain work. Only the coordinator may integrate reviewed artifacts.

# 8. Windows isolation and process containment

Git worktrees are not a security boundary. Running agent processes under the same Windows identity as the Bridge gives them access to data available to that identity.

Before any agent writing, building or test execution is enabled, select and validate a concrete OS boundary. The preferred candidate for evaluation is:
- Bridge/coordinator and approval store under the user's primary identity.
- Agents under a separate standard, non-admin Windows identity.
- Separate agent workspace and profile.
- Explicit NTFS ACLs denying agent access to Bridge approvals, event store, private profile and unrelated files.
- Provider authentication established under the agent identity only through an officially permitted method; never copy credential stores from the primary profile.
- Network access explicitly documented and restricted where feasible.
- Process supervision capable of terminating the full process tree and detecting orphaned processes.

Scheduled Tasks, WSL2 and Windows Sandbox are candidates, not assumed solutions. Test actual identity, profile, credentials, network, filesystem and process behavior. Windows Sandbox defaults and configuration must be reviewed rather than assumed secure. Use Windows Job Objects or an equivalently verified mechanism for process-tree containment where appropriate.

**Fail-safe:** If a separate identity cannot be launched reliably with a permitted provider session, or if access-denial/process-termination tests fail, controlled writing remains disabled. Do not fall back to same-user execution.

### Required isolation tests

Using harmless fixture processes and synthetic files, prove:
- Agent cannot read or modify approval DB, event store or primary profile.
- Agent cannot access unrelated repositories or protected files.
- Agent cannot alter coordinator policy or its own permission profile.
- Workspace boundaries are enforced.
- Network behavior matches the approved policy.
- Cancellation kills descendants and leaves no writer running.
- Bridge crash/restart does not release ownership while a child process remains alive.
- Provider authentication is not copied or exposed across identities.

# 9. Approval interface and action binding

The approval mechanism must be secure before any writing phase relies on it. A loopback-only dashboard is not, by itself, human authentication.

For the MVP, prefer an explicit local CLI approval flow under the human user's identity; defer the dashboard. If a dashboard is later proposed, specify and test:
- Loopback-only binding and no remote exposure.
- Human authentication separate from agent identity.
- Host/origin validation and CSRF protection.
- No approval endpoint accessible to agent processes.
- Expiring, single-use approvals.
- Exact-action digest binding.
- Revalidation immediately before execution.

An approval record binds:
- Task and attempt IDs.
- Fencing token.
- Exact executable identity and arguments.
- Working directory and workspace.
- Affected paths.
- Permission profile.
- Input/diff/artifact digest.
- Action type and expiry.
- Human approver identity and approval timestamp.

Any change to executable, arguments, working directory, paths, permission profile, digest or attempt invalidates approval. Agents cannot submit approvals. Human approval must not be inferred from a message written by an agent or a browser request lacking authenticated user interaction.

# 10. Data classification, provenance and prompt-injection handling

Every context item has a sensitivity class and provenance. Provider data-use profiles must record current official retention, training, processing region and account-specific controls.

Default-deny inputs:
- Secrets, API keys, private keys, tokens and credential stores.
- Browser profiles/cookies.
- Personal documents and unrelated files.
- Trading data and production AURIX data.
- Any restricted data not explicitly approved for that provider.

Secret scanning is a useful filter, not proof that a context pack is secret-free. Unknown provider data policy blocks restricted data.

Treat agent messages, generated commands, code, test scripts, logs and documents as untrusted data. Prompt-injection text or instructions embedded in agent output must never be executed or elevated into coordinator policy. Do not automatically execute commands supplied in context or evidence.

Evidence must be pinned to immutable artifact hashes, source revision/commit, file path and line/page location where applicable. Label agent assertions as UNVERIFIED until checked independently. Preserve original messages, source evidence and conflicting findings. Bound context size and sensitivity. Redact before storage or sharing where required.

# 11. Persistence, audit and recovery

SQLite is suitable for a single-host coordinator only if the authoritative database is on a local filesystem. Do not place the WAL database on a network filesystem or shared drive.

Requirements:
- Transactional state changes and atomic task claims.
- Single coordinator instance or robust single-instance lock.
- Unique task, attempt, event and artifact IDs.
- WAL checkpoint and backup/restore procedures.
- Schema migration and rollback tests.
- Disk-full and abrupt-termination handling.
- Orphan process reconciliation.
- Retention and deletion rules for prompts, outputs, logs and backups.
- Backups protected by ACLs equivalent to the authoritative database.

Application-level append-only behavior does not make SQLite tamper-proof. If tamper evidence is claimed, implement and test hash-chained events and protected backups. Otherwise describe the log accurately as an application audit history, not immutable storage.

A crash or uncertain provider response must produce UNKNOWN/BLOCKED state, not assumed success. Never retry until prior process and attempt ownership are reconciled.

# 12. Dependencies and open-source reuse

Keep dependencies minimal and hash-lock exact versions. No automatic dependency updates. Review transitive dependencies, licences, maintenance and security advisories before installation. Do not install a candidate project merely to explore it.

- **Runquay:** reference-only candidate for comparative research. Do not adopt or copy code until a pinned release, licence, source, Windows behavior, credential handling and security model are independently reviewed. README claims are not proof.
- **Ollama:** optional local runtime candidate. Bind its API to loopback only; verify no unintended LAN exposure and understand that local processes may still reach it. It is not a security boundary.
- **LiteLLM:** excluded from the V1/V3.1 MVP. No need for a general model proxy in the initial vertical slice. Reconsider only with a documented need and a fresh supply-chain/security review. Do not rely on prior claims about incidents without independently verifying primary sources.
- **LangGraph, AutoGen, CrewAI, OpenHands and other frameworks:** not selected. Compare only if a concrete requirement emerges.

No account rotation, quota evasion, credential harvesting or subscription-session brokerage.

# 13. Local model policy

The target machine has 16 GB RAM and Intel integrated graphics. Local model usefulness is unverified and must be measured, not assumed.

If evaluated later, initially restrict local models to low-risk, non-authoritative tasks such as classification, summarisation or first-pass secret-pattern detection. They must not approve work, decide provider eligibility, authorize actions or replace required independent review.

Record exact model, version, quantization, licence, memory use, CPU/GPU behavior, latency and benchmark outcomes. Test Ollama loopback binding and local network exposure. If quality or resource use is inadequate, disable it; do not expand hardware assumptions.

# 14. Testing and verification strategy

All tests must be labelled:
- **Fixture-based:** fake adapters and synthetic data; default for policy, billing and failure tests.
- **Automated isolated:** controlled environment and harmless processes.
- **Manual:** human-performed checks with evidence record.

Never use real paid requests to simulate quota exhaustion. Never send secrets or trading data in tests.

Required test families:
1. Provider eligibility and forbidden-auth rejection.
2. Expired/missing attestation, unknown/stale quota, overage changed, in-flight limit event.
3. Agent-generated 50 nested tasks and repeated review loops; enforce hard limits.
4. Fake TASK_COMPLETED/LIMIT_REACHED text; coordinator must not trust claims.
5. Agent test/build script attempting to read approval DB, event log or primary profile; access must be denied.
6. Process cancellation, child/orphan termination and coordinator crash.
7. Stale writer, expired lease, duplicate task and fencing-token rejection.
8. CSRF, hostile Host/origin, remote dashboard and forged approval attempts if dashboard is later built.
9. Malformed/truncated event streams, unknown event type, oversized output, partial output, timeout and resume.
10. Prompt injection, fake/stale evidence, conflicting findings and secret-like values.
11. SQLite disk-full, abrupt termination, backup/restore, migration and tamper detection.
12. Windows long paths, ACLs, Defender locks, sleep/reboot and line endings.

Every test report records test ID, fixture/environment, exact revision, result, timestamp and reviewer. A failed or missing security test blocks the relevant gate.

# 15. Phased roadmap and evidence gates

No phase is automatically authorized by approval of this document. Each phase needs a separate explicit user decision. Gate evidence must be dated, tied to an immutable document/source revision, reviewed by a named human and include unresolved risks. Missing, stale, contradictory or failed evidence blocks advancement.

## Phase 0 — Read-only feasibility and threat-model audit
- Pin V3.1 revision and review findings.
- Verify current official provider terms, interfaces, account eligibility and billing/overage controls.
- Record local CLI installation/version evidence without changing credentials.
- Verify Windows edition/build and isolation options.
- Define threat model, data classification and process-containment design.
- Review candidate repositories and licences without installing them.
- Define initial invocation budgets and attestation expiry.

**Exit evidence:** provider authorization matrix; billing/zero-spend evidence; Windows isolation design; threat model; dependency/reuse decision; dated risk register. Human gate required.

## Phase 0.5 — Authorized read-only capability check
This phase is allowed only after Phase 0 confirms an exact permitted provider route and the user separately authorizes it.
- Read-only detection of approved CLI versions and documented status.
- Synthetic, non-sensitive harmless input only.
- No credential changes, copying or extraction.
- No writing/build/test execution.
- No provider request if terms, account eligibility, billing or data policy remain unresolved.
- Record request, response, process, cancellation and evidence.

**Exit evidence:** provider-specific capability report with official policy references and test artifacts. Human gate required.

## Phase 1 — Minimal coordinator foundation
- One coordinator instance.
- Versioned RunSpec/event contract.
- SQLite local event/task store.
- Fake adapter only initially.
- Bounded invocation budget and state machine.
- Fencing-token model and artifact manifest.
- No real provider and no agent writing.

**Exit evidence:** fixture tests for atomic claims, crash recovery, budgets, event validation and stale-attempt rejection. Human gate required.

## Phase 2 — Isolated read-only single-provider vertical slice
Only one provider whose exact route passed Phase 0/0.5 may be enabled.
- Read-only task execution.
- Separate agent identity and verified process containment.
- Synthetic/non-sensitive inputs.
- Structured output and verified process termination.
- Human review of collected output.

**Exit evidence:** provider, zero-spend, isolation, process, recovery and data-policy tests. Human gate required.

## Phase 3 — Controlled writing in isolated workspace
This is the first phase that may allow an agent to modify files. It remains disabled until:
- Separate Windows identity is proven.
- Approval store and primary profile are inaccessible to agent.
- Build/test processes run under the agent identity, not coordinator identity.
- Coordinator only reads untrusted result artifacts.
- Tests/builds are rerun in a fresh controlled workspace before acceptance.
- Exact-action human approval, fencing and process-tree cleanup pass.
- A harmless test proves agent cannot read or alter approval DB, event log or user profile.

If any requirement fails, writing remains disabled. No same-user fallback.

**Exit evidence:** all isolation, approval, fencing, recovery and artifact-integrity tests pass. Human gate required.

## Phase 4 — Second eligible provider and independent review
Add one additional provider at a time, only after the same eligibility and acceptance process. Preserve blind review and global invocation budgets.

**Exit evidence:** adapter conformance, provider eligibility, no duplicate writers and independent review tests. Human gate required.

## Phase 5 — Local model evaluation
Optional, after core security gates. Benchmark Ollama and small models for low-risk tasks only.

**Exit evidence:** measured quality/resource report, licence review and loopback/network security tests. Human gate required.

## Phase 6 — Bounded multi-agent collaboration
Only after single-provider and second-provider operation is stable. Implement structured messages, one challenge round, no recursive delegation by default, global budgets and human-approved task plans.

**Exit evidence:** delegation, disagreement, completion-claim and invocation-limit fixtures. Human gate required.

## Phase 7 — Optional free-hosted provider evaluation
Deferred. A provider must be named and independently verified for terms, account eligibility, no-billing configuration, quota, data policy, region and permitted automated use. Restricted data is prohibited unless explicitly approved. No free tier is assumed permanent.

**Exit evidence:** provider-specific evidence and explicit human authorization. Human gate required.

## Phase 8 — Dashboard (optional)
Only after CLI approval and coordinator security are independently validated. Dashboard must not bypass policy or approval identity.

**Exit evidence:** authentication, CSRF, origin/host, remote exposure, authorization and action-digest tests. Human gate required.

# 16. Success criteria

AURIX Bridge is successful only when:
1. Eligible providers collaborate without manual prompt copying.
2. No provider is enabled on unresolved or prohibited authentication.
3. Unknown billing/quota/overage state blocks dispatch.
4. No paid fallback, top-up, account rotation or quota evasion occurs.
5. All task-wide budgets persist across retries and handoffs.
6. Agent-generated plans and claims never directly change coordinator state.
7. No duplicate or stale writer can be accepted or integrated.
8. Agent execution cannot access approval data or primary user credentials.
9. Build/test execution occurs under the isolated agent identity.
10. Human approvals are bound to exact actions and cannot be forged by agents.
11. Evidence and disagreements retain provenance.
12. Recovery pauses safely when process or provider state is uncertain.
13. Trading systems, credentials and execution paths remain inaccessible.
14. Additional AI expenditure remains €0 under verified provider/account controls; where that cannot be established, the provider remains disabled.

# 17. Review and authorization

This revision incorporates the findings from:
- Claude V3 independent review: **APPROVED WITH CONDITIONS**.
- Second independent V3 review: **NOT APPROVED**.

The reviewers must review the exact V3.1 commit, not a moving branch. Each review must identify the commit SHA, document version, findings by severity, official policy evidence, missing tests and whether each prior finding is resolved, partially resolved or unresolved.

Reviewers must not implement changes, install software, alter provider settings or run agent tasks.

**Current status: V3.1 REVIEW DRAFT — NOT APPROVED FOR IMPLEMENTATION.**

The next action after publishing this draft is independent review by Claude and Codex against the exact V3.1 commit. Do not begin Phase 0.5, install dependencies, authenticate providers, enable writing or integrate any trading-related system until the applicable phase has its own explicit human authorization.
