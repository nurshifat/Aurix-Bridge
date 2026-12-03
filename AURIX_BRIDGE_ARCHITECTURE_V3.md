# AURIX BRIDGE — ARCHITECTURE V3
## Full Multi-Agent Collaboration, Local and Free Hosted Backups

**Version:** 3.0
**Status:** Draft — pending independent review
**Platform:** Windows 11
**Primary language:** Python
**Additional AI spending:** €0
**Trading integration:** Prohibited

---

# 1. Purpose

AURIX Bridge is a local-first multi-agent orchestration platform.

Its purpose is to allow the user's existing AI tools and eligible backup models to collaborate as one coordinated engineering team.

The system should enable agents to:
- Discuss technical problems.
- Propose and challenge architecture.
- Assign work to other agents through the coordinator.
- Implement separate tasks.
- Review each other's work independently.
- Share evidence and findings.
- Detect disagreements.
- Recover from interrupted tasks.
- Hand work to another eligible agent when a provider becomes unavailable.
- Maintain a complete history of decisions and changes.

The user should not need to manually copy prompts and results between agents.

Python is the central coordinator and authority.

# 2. Non-negotiable constraints

## 2.1 Zero additional spending

The permitted additional AI expenditure is €0.

The Bridge must never:
- Use paid API fallback.
- Purchase credits.
- Trigger automatic top-ups.
- Switch silently to a paid authentication method.
- Use pay-as-you-go inference.
- Treat an unknown provider allowance as free.
- Continue dispatching after a confirmed free quota is exhausted.

Zero-spend protection has three independent layers:

**Layer A — Bridge enforcement**
- Explicit provider allow-list.
- Authentication eligibility checks.
- Environment-variable filtering.
- No API-key fallback unless independently verified as genuinely free.
- Dispatch blocked when cost status is unknown.

**Layer B — Provider configuration**
- Use provider-supported subscription-only settings where available.
- Verify billing and overage settings.
- Do not modify provider settings without user approval.

**Layer C — User account attestation**
- User confirms that paid overages, credit consumption and automatic top-ups are disabled where applicable.
- Record confirmation date and expiry.
- Block dispatch if the attestation expires.

The Bridge cannot claim that it can technically prevent every possible charge inside an external provider account. Its guarantee is limited to controls it can enforce and provider/account settings that have been independently confirmed.

## 2.2 Separation from trading

AURIX Bridge is independent of AURIX Trading.

Prohibited:
- Pocket Option access.
- Trading account credentials.
- Telegram trading-bot access.
- Trade execution.
- Trading-session control.
- Production trading database access.

It may assist with software development, documentation and testing of AURIX only through a separately authorized development workflow.

## 2.3 Human authority

Agents cannot:
- Approve their own actions.
- Modify Bridge security policies.
- Change their own permissions.
- Modify the authoritative approval database.
- Commit directly to protected branches.
- Authorize new provider spending.

The human user remains the final authority.

# 3. Agent ecosystem

## 3.1 Existing AI subscriptions

| Agent | Intended role | Eligibility requirement |
|---|---|---|
| Claude Code | Architecture and complex reasoning | Permitted official CLI and verified subscription authentication |
| OpenAI Codex | Implementation and code review | Verified supported interface and account eligibility |
| Google Gemini | Research and independent reasoning | Official permitted access and verified zero-cost eligibility |
| Antigravity | Additional Google coding agent | Verified CLI, authentication and permitted automation |

The architecture supports these agents, but it does not assume every integration is permitted.

An agent that fails the provider eligibility gate remains disabled or manual-only.

## 3.2 Local models

Initial local runtime candidate: Ollama.

Model families to benchmark:
- Qwen.
- Gemma.
- DeepSeek open-weight models.
- Other compatible models.

The Bridge must record exact model identifiers, versions, quantization, licence and benchmark results.

Local models are a backup capability, not an assumed replacement for high-end reasoning models.

## 3.3 Free hosted models

Free hosted models may be integrated only after verifying:
- Provider and model identity.
- Current free allowance.
- Account eligibility.
- Authentication requirements.
- Billing restrictions.
- Data retention and training policy.
- Rate limits and reset behavior.
- Terms permitting the proposed automated use.

An unknown or exhausted free tier must be disabled.

# 4. Python architecture

Python is the central control plane.

Initial technology candidates:
- Python 3.13, subject to compatibility verification.
- asyncio for asynchronous orchestration.
- FastAPI for the local dashboard API.
- Pydantic for structured validation.
- SQLite for persistent state.
- pytest for automated tests.
- GitPython or controlled Git subprocesses.
- Ollama local HTTP interface.
- Windows process and permission controls.

The exact dependency versions must be pinned after the compatibility audit.

## 4.1 Core Python modules

1. Coordinator.
2. Agent Registry.
3. Provider Adapter Manager.
4. Task Planner.
5. Task Scheduler.
6. Model Router.
7. Communication Engine.
8. Quota and Usage Manager.
9. Handoff Manager.
10. Verification Engine.
11. Security and Approval Engine.
12. Recovery Manager.
13. Event and Audit Store.
14. Dashboard API.

The coordinator is the sole authority for dispatch and permissions.

# 5. Agent adapter contract

Each provider adapter must implement a common interface:

- `probe()`
- `capabilities()`
- `authenticate_status()`
- `start()`
- `events()`
- `cancel()`
- `collect()`

Optional capabilities:
- `resume()`
- `approval_response()`

`status()` must be derived from events where practical, rather than duplicating state.

Every adapter must report:
- Provider.
- Model.
- Version.
- Authentication type.
- Process identifier.
- Provider session identifier, if available.
- Start and completion timestamps.
- Exit code.
- Structured output.
- Errors.
- Usage information when officially available.

Exit code zero does not automatically mean a task succeeded.

# 6. Full collaboration engine

Agents communicate through the Bridge's structured message system.

They do not access one another's private credentials or sessions.

Every message contains:
- Message ID.
- Task ID.
- Attempt ID.
- Sender.
- Recipient.
- Timestamp.
- Message type.
- Provenance.
- Sensitivity classification.
- Evidence references.
- Content.
- Parent message ID.

Supported message types:
- TASK_ASSIGNMENT
- TASK_ACCEPTED
- TASK_REJECTED
- PROGRESS_UPDATE
- FINDING
- QUESTION
- COUNTERARGUMENT
- EVIDENCE
- REVIEW
- DISAGREEMENT
- HANDOFF_REQUEST
- LIMIT_REACHED
- TASK_COMPLETED
- TASK_FAILED

Example workflow:
1. User submits an engineering task.
2. Claude proposes an architecture.
3. Codex independently evaluates the architecture.
4. The coordinator compares their findings.
5. A task planner divides work into independently verifiable tasks.
6. Eligible agents receive assignments.
7. Agents communicate findings through Bridge.
8. Conflicting conclusions trigger an evidence-based challenge.
9. A separate reviewer evaluates implementation.
10. The coordinator checks tests and approval requirements.
11. The user receives a report with unresolved issues.

The coordinator must preserve disagreements and original evidence. It must not assume that majority agreement establishes correctness.

## 6.1 Blind independent review

The initial reviewer receives:
- Specification.
- Base commit.
- Exact diff.
- Relevant test results.

The reviewer does not initially receive the implementer's self-assessment or defence.

Original review findings remain immutable even after a challenge round.

# 7. Task management

Task states:
- CREATED
- PLANNED
- QUEUED
- RUNNING
- REVIEW_PENDING
- BLOCKED
- DONE
- FAILED
- CANCELLED
- ABANDONED

Attempt states must be separate from task states.

Each task can have multiple attempts, but only one active writer.

Every state transition must be validated.

A task can become DONE only after the configured verification and approval requirements are satisfied.

Agent state must use separate dimensions:
- Installation.
- Authentication.
- Billing eligibility.
- Availability.
- Quota.

# 8. Task assignment and model routing

The router considers:
- Task complexity.
- Required capabilities.
- Benchmark performance.
- Provider eligibility.
- Known quota status.
- Concurrency limits.
- Data sensitivity.
- Workspace permissions.
- Cost restrictions.

Initial routing suggestions:

| Work | Preferred capability |
|---|---|
| Complex architecture | Strong verified reasoning agent |
| Implementation | Verified coding agent |
| Independent code review | Different coding agent |
| Research | Eligible research-capable agent |
| Simple classification | Small local model |
| Documentation | Local or eligible hosted model |
| Security review | Independent strong reviewer |
| Final verification | Independent review plus automated tests |

These are initial defaults, not permanent model rankings.

Start with a per-provider concurrency cap of one.

# 9. Usage and quota management

Usage statuses:
- AVAILABLE
- BUSY
- RATE_LIMITED
- AUTH_REQUIRED
- QUOTA_EXHAUSTED
- UNKNOWN
- DISABLED

The system must distinguish:
- Provider-confirmed usage.
- Provider-reported rate limits.
- Estimated availability.
- Unknown usage.

Do not invent usage percentages or reset times.

The quota manager must not inspect undocumented credential or session files.

Use official provider interfaces and published information.

# 10. Handoff and recovery

When an agent reaches a limit:
1. Stop assigning it new tasks.
2. Record the event and timestamp.
3. Save task state and outputs.
4. Preserve the workspace.
5. Confirm the previous process has stopped.
6. Find an eligible replacement.
7. Create a structured handoff package.
8. Require the replacement to acknowledge the handoff.
9. Transfer task ownership.
10. Verify the resulting work independently.

If no eligible replacement exists, pause the task.

Never use paid fallback.

Never launch a second writer while the previous writer may still be active.

Before starting any provider process, persist a dispatch-intent event.

If the coordinator crashes:
- Mark uncertain attempts UNKNOWN.
- Check for orphan processes.
- Reconcile using official provider interfaces.
- Do not assume exactly-once execution.
- Do not retry until the previous process is confirmed stopped.

Before retrying, preserve tracked, untracked and relevant ignored files, hashes, workspace manifest and base commit.

# 11. Security and Windows isolation

Git worktrees alone are not a security boundary.

The Phase 0 audit must select and test an operating-system isolation mechanism.

Recommended baseline for evaluation:
- Dedicated standard, non-admin Windows account for agents.
- Separate Bridge data and approval storage.
- Explicit NTFS permissions.
- Provider-level sandboxing as an additional layer.
- Separate workspaces for attempts.

WSL2 and Windows Sandbox may be evaluated only after testing their actual permissions, networking, filesystem access and provider compatibility.

Agents must not access:
- Personal profile credentials.
- Bridge approval database.
- Other agents' private workspaces.
- AURIX production data.
- Trading credentials.

The coordinator alone controls Git integration.

# 12. Data protection

Every provider must have a data-use profile.

Record:
- Whether inputs may be used for training.
- Data retention.
- Data processing location, where known.
- Provider access method.
- Sensitivity classes allowed.

Default exclusions:
- `.env` files.
- API keys.
- Private keys.
- Credential folders.
- Browser profiles.
- Personal documents.
- Trading data.
- Unrelated repositories.

Run secret scanning on context packs before dispatch.

Restricted data must not be sent to a provider without explicit authorization.

Unknown data-use policy means the provider cannot receive restricted data.

# 13. Approval security

Approval must come from an identity that agents cannot use.

A canonical approval record includes:
- Task ID.
- Attempt ID.
- Exact action.
- Executable identity.
- Arguments.
- Working directory.
- Affected paths.
- Permission profile.
- Input or diff digest.
- Expiration.
- Approving human identity.

Agents must not have permission to:
- Run approval commands.
- Write to the approval database.
- Modify the event log.
- Change their own permission profile.

The approval must be revalidated immediately before execution.

Any change to the approved action invalidates the approval.

No automatic protected-branch merge.

# 14. Persistence and audit

SQLite is the initial persistence layer.

Requirements:
- WAL mode.
- Transactional state changes.
- Unique task and attempt IDs.
- Atomic task claims.
- Single coordinator instance or recoverable lease.
- Append-only event history.
- Artifact hashes.
- Backup and restore.
- Schema migration tests.
- Disk-full handling.
- Orphan reconciliation.

Use a staged artifact lifecycle to avoid partial writes being treated as completed work.

# 15. Windows operational reliability

Test and document:
- Windows long paths.
- Git line endings.
- Defender and antivirus file locks.
- Process groups.
- Graceful cancellation.
- Orphan process cleanup.
- Sleep and reboot behavior.
- Windows Update interactions.
- Disk-full recovery.

Do not assume CTRL_BREAK or cancellation behavior is identical across CLIs.

Test each provider separately.

# 16. Reusable open-source projects

These are candidates, not mandatory dependencies.

### Runquay
https://github.com/dibyapp/runquay

Investigate:
- Windows support.
- Agent orchestration.
- Provider adapters.
- Task queues.
- Checkpoint recovery.
- Quota handoffs.
- Credential safety.
- Licence and maintenance.

Possible role: reusable components or architecture reference.

### Ollama
https://github.com/ollama/ollama

Possible role:
- Local model execution.
- Local inference API.
- Offline backup.

### LiteLLM
https://github.com/BerriAI/litellm

Possible role:
- Optional API-compatible model routing.
- Usage observability.
- Compatible provider integration.

It is not a subscription credential bridge and does not guarantee zero billing.

### Reuse decision process

Before adopting any repository:
1. Inspect source.
2. Verify licence.
3. Check maintenance and release history.
4. Review open security issues.
5. Test Windows compatibility.
6. Inspect credential handling.
7. Verify required functionality.
8. Document why reuse is better than a small native implementation.

Do not introduce a dependency merely because it has many features.

# 17. Testing and verification

All provider tests must support fake adapters and recorded fixtures.

Every test must be labelled:
- Automated.
- Fixture-based.
- Manual.

No real paid request may be used to simulate quota exhaustion.

Test provider installation, authentication, structured output, streaming, cancellation, recovery, quota exhaustion and paid-fallback prevention.

Test collaboration, disagreement, independent review, handoffs, duplicate submissions, concurrent task claims and interrupted tasks.

Test security against self-approval, Bridge database access, credential access, workspace escape, secret leakage, stale approvals and destructive Git operations.

# 18. Model benchmarking

Create a representative benchmark suite for AURIX Bridge engineering work.

Measure:
- Correctness.
- Code test pass rate.
- Security issue detection.
- Reasoning quality.
- Evidence quality.
- Reproducibility.
- Hallucination rate.
- Latency.
- Memory usage.
- CPU/GPU usage.
- Tokens per second.

Use identical test inputs where comparisons are intended.

The initial machine has 16 GB RAM and Intel integrated graphics. Begin with smaller quantized local models and benchmark before increasing model size.

Do not treat AI consensus as proof of correctness.

# 19. Implementation phases and gates

Every phase requires a documented exit gate.

## Phase 0 — Repository and provider audit
- Review V2 and both independent reports.
- Inspect candidate GitHub repositories.
- Verify licences and maintenance.
- Inspect installed tools.
- Check Windows edition and build.
- Verify provider terms and account eligibility.
- Decide the initial isolation approach.
- Define the provider data-use matrix.

**Exit gate:** Approved repository, provider, security and isolation matrix.

## Phase 0.5 — Read-only capability spike
- Detect installed CLIs.
- Record versions.
- Inspect official authentication status.
- Verify permitted usage.
- Test harmless requests only where authorized.
- Record structured output.
- Test cancellation and limit handling.
- Do not change credentials or provider settings.
- Do not modify Bridge production files.

**Exit gate:** Evidence-backed provider eligibility report.

## Phase 1 — Python foundation
- Coordinator.
- Agent registry.
- Adapter contract.
- SQLite event store.
- Task and attempt state.
- Single-instance protection.
- Security boundary.

**Exit gate:** State, persistence, isolation and recovery tests pass.

## Phase 2 — First verified agent
Integrate one permitted provider.

**Exit gate:** Authentication, dispatch, output, cancellation, recovery and billing checks pass.

## Phase 3 — Additional subscription agents
Add eligible agents individually.

**Exit gate:** Every adapter passes the same acceptance tests.

## Phase 4 — Local models
Integrate Ollama and benchmark suitable models.

**Exit gate:** Resource, quality and local security tests pass.

## Phase 5 — Free hosted backups
Integrate only verified free providers.

**Exit gate:** Free eligibility, data-use and no-paid-fallback checks pass.

## Phase 6 — Full collaboration
Implement shared messaging, task delegation, disagreements, review and handoff.

**Exit gate:** Multi-agent tests pass without duplicate writers or lost evidence.

## Phase 7 — Controlled writing
Enable limited writing only after the security and recovery requirements are met.

**Exit gate:** Human-only approvals, exact-action binding and isolation tests pass.

## Phase 8 — Dashboard
Build monitoring for agents, tasks, usage, handoffs, errors, reviews and audit history.

**Exit gate:** Dashboard cannot bypass coordinator permissions.

# 20. Success criteria

AURIX Bridge V3 is successful when:
1. Multiple eligible agents collaborate without manual prompt copying.
2. Agents can independently review and challenge each other.
3. Tasks survive usage limits and interruptions.
4. Local models provide real backup capability.
5. Free hosted models cannot silently become paid.
6. Provider terms are respected.
7. Agents cannot forge human approvals.
8. Duplicate active writers cannot corrupt tasks.
9. Important decisions have evidence and audit history.
10. Trading credentials and execution paths remain inaccessible.
11. Additional AI expenditure remains €0.
12. The system pauses safely when no eligible agent is available.

# 21. Review and authorization

This document must be reviewed independently by Claude Code and Codex.

Each review must identify:
- Document version and commit.
- Critical, High, Medium and Low findings.
- Unsupported assumptions.
- Provider eligibility risks.
- Security and isolation weaknesses.
- Recovery and concurrency weaknesses.
- Reuse decisions for candidate repositories.
- Missing tests.

The reviewers must not implement changes.

**Current status: DRAFT — NOT APPROVED FOR IMPLEMENTATION.**

Approval of the architecture does not automatically authorize installation, authentication changes, repository modifications or provider integration.

The user must separately authorize Phase 0.5 and subsequent implementation phases.
