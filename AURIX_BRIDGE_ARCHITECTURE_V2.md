# AURIX BRIDGE — ARCHITECTURE V2
## Consolidated Review Edition

**Status:** Draft for independent architecture review  
**Implementation authorization:** NOT GRANTED  
**Target environment:** Windows 11, local-first  
**Additional API spending:** €0 — mandatory  
**Relationship to AURIX:** Separate project; no trading-system access

---

## 1. Project objective

AURIX Bridge is a local orchestration system that coordinates independent AI coding and research agents.

Its purpose is to let the user submit a task once, have Bridge assign work to suitable agents, exchange structured findings, compare results, preserve disagreements, and return a consolidated result.

The intended providers are:

- Claude Code
- OpenAI Codex
- Google Gemini CLI
- Google Antigravity

The actual provider roster is conditional on verified installation, supported automation interfaces, account eligibility, authentication permissions, and the zero-additional-spend requirement.

Bridge must not assume that every provider can be used through the same authentication or execution method.

### 1.1 Strict financial requirement

The user does not authorize additional API spending.

Permitted:
- Free API access with an explicit, verified free allowance.
- Existing subscriptions only where the provider explicitly permits the proposed automation and authentication method.
- Manual agent interaction when automated authentication is not supported.

Prohibited:
- Pay-as-you-go API calls.
- Paid API fallback.
- Automatic credit purchases or top-ups.
- Credit overages.
- Silent changes from subscription authentication to API billing.
- Any action that could incur additional charges without explicit authorization.

When an allowance is exhausted, Bridge must pause, wait, or use another eligible provider. It must never bypass the restriction.

**A free API allowance is not the same as a subscription entitlement.** These must be recorded separately.

---

## 2. Scope and prohibited operations

### In scope
- Local task coordination.
- Agent discovery and health checks.
- Structured task delegation.
- Research and code analysis.
- Controlled code changes in isolated workspaces.
- Independent reviews and challenge rounds.
- Task history and audit logs.
- Quota and availability monitoring.
- Human approval workflows.
- Recovery after interruptions.

### Explicitly prohibited
- Access to Pocket Option accounts or trading sessions.
- Access to Telegram trading bots or trading credentials.
- Placing, modifying, or closing trades.
- Browser automation against trading platforms.
- Access to AURIX production databases or runtime credentials.
- Sending external messages or performing external write actions without separate authorization.
- Unrestricted access to the user's files or credentials.

AURIX Bridge must remain a separate project with separate credentials, repository, configuration, and runtime.

---

## 3. Agent responsibilities

Roles are configurable. No provider is automatically trusted.

### Claude Code
Primary architecture and implementation agent:
- Architecture proposals.
- Technical planning.
- Code implementation when authorized.
- Documentation.
- Technical investigation.

### OpenAI Codex
Independent engineering and verification agent:
- Code analysis.
- Independent implementation review.
- Test design.
- Bug investigation.
- Verification of changes.

### Gemini CLI
Conditional Google agent:
- Research.
- Alternative architecture proposals.
- Requirements analysis.
- Independent challenge.

Its availability and eligibility must be verified before inclusion.

### Google Antigravity
Conditional Google agent:
- Independent investigation.
- Workflow analysis.
- Implementation feasibility.
- Research and technical review.

The documented `agy` interface and any SDK must be tested separately.

### Agent independence

Bridge must preserve:
- Which agent produced each finding.
- Which source or commit supports it.
- Whether another agent agrees.
- Whether a finding remains unresolved.

Agents must not silently overwrite each other's conclusions.

---

## 4. Architecture overview

The initial design uses one local Python coordinator.

Core components:

1. Task Manager
2. Provider Registry
3. Provider Adapters
4. Context and Result Store
5. Quota and Availability Manager
6. Permission and Approval Manager
7. Recovery Manager
8. Append-only Event History
9. Local CLI

A web dashboard may be added later. It is not a prerequisite for the first working version.

SQLite is the initial local persistence layer.

The system should remain a single-user local application until there is a measured reason to introduce distributed services or a message broker.

---

## 5. Agent adapter contract

Each provider requires its own versioned adapter.

A generic `run(prompt) -> result` interface is insufficient.

Every adapter must support the following logical operations:

- `probe()` — detect installation, version, authentication state and availability.
- `capabilities()` — report supported output formats, permissions, streaming, resume, cancellation and approvals.
- `start(run_spec)` — start a task and return a Bridge attempt ID and provider session ID where available.
- `status()` — report current execution state.
- `events()` — stream normalized events while retaining raw provider events.
- `cancel()` — request graceful cancellation.
- `resume()` — resume only when the provider officially supports it.
- `approval_response()` — process an authorized approval response where supported.
- `collect()` — return and validate the final structured result.

The adapter must retain:
- Provider name.
- Provider version.
- Session ID.
- Attempt ID.
- Raw event data.
- Exit code.
- Final provider status.
- Structured result.
- Error classification.
- Workspace base and resulting commit identifiers.

### Completion rule

An exit code of zero is not sufficient evidence of completion.

A task can be marked successfully completed only when:
1. A valid terminal provider event exists.
2. The structured result is present.
3. The result passes schema validation.
4. The workspace state is recorded.
5. The attempt has no unresolved execution state.

Otherwise, the attempt must remain incomplete or require review.

A manual adapter must be available as a fallback.

---

## 6. State management

Bridge must maintain three separate state machines.

### 6.1 Agent state

Examples:
- Not installed
- Installed
- Authentication required
- Authenticated
- Available
- Busy
- Rate limited
- Quota exhausted
- Authentication failed
- Unsupported version
- Unavailable
- Unknown

### 6.2 Task state

Example lifecycle:

`PENDING → ASSIGNED → AWAITING_REVIEW → AWAITING_APPROVAL → DONE`

A task may also become:
- PAUSED
- BLOCKED
- ABANDONED

### 6.3 Attempt state

Each execution attempt has its own record.

Examples:
- CREATED
- STARTING
- RUNNING
- INTERRUPTED
- CANCEL_REQUESTED
- CANCELLED
- TIMED_OUT
- FAILED
- UNKNOWN
- SUCCEEDED
- NEEDS_REVIEW

A retry creates a new attempt. It never erases the previous attempt.

---

## 7. Communication and shared context

Agents communicate through Bridge, not unrestricted direct access to one another.

Every message must contain:
- Task ID.
- Sender.
- Intended recipient.
- Timestamp.
- Message type.
- Provenance.
- Sensitivity classification.
- Evidence references.
- Explicit distinction between trusted instructions and untrusted data.

Agent findings, repository files and external documents must be treated as untrusted input.

When one agent reviews another agent's work:
- Findings are quoted and clearly identified as data.
- The reviewing agent operates read-only.
- The original finding and its author are preserved.
- The receiving agent cannot use another agent's text to authorize commands, change paths or approve actions.

Full conversation transcripts should not be shared by default. Share relevant, bounded context packs instead.

---

## 8. Authentication, quotas and billing

This is a critical system requirement.

Every provider must have a separate authentication and billing profile.

Bridge must distinguish:
- Subscription authentication.
- Free API allowance.
- Paid API billing.
- Google Cloud or other cloud credentials.
- Authentication expiration.
- Provider rate limits.
- Daily or monthly quota exhaustion.
- Unknown provider errors.

No cached OAuth credentials may be copied, extracted or reused outside provider-supported mechanisms.

The Bridge must not assume that a vendor subscription can be automated through an external orchestrator. That must be verified against the provider's current rules.

### Environment protection

Each child process receives only explicitly allowed environment variables.

Unexpected billing-related API keys must not be passed to a provider process.

For example, the Bridge must guard against a Claude process unintentionally switching from subscription authentication to API-key billing.

### Quota rules

- No automatic paid fallback.
- No automatic credit overages.
- No automatic top-ups.
- No invented reset times.
- No retry loops after known quota exhaustion.
- Unknown quota conditions must remain UNKNOWN.

The user must be able to see why an agent stopped and what evidence supports the classification.

---

## 9. Workspace isolation and Git

Git worktrees provide workspace separation, not a complete security boundary.

Each task and attempt receives a unique workspace and branch.

Requirements:
- No two active writing attempts may own the same task.
- Review agents must be read-only.
- The coordinator controls branch creation and merge operations.
- Agents must not rewrite shared Git history.
- No automatic merge.
- No automatic overwrite of user changes.
- Every change must be associated with a task and attempt ID.

Use a separate Bridge repository and workspace.

For stronger isolation, evaluate a separate low-privilege Windows account, WSL2 or Windows Sandbox. The operating system or sandbox—not just the prompt—must enforce restrictions.

---

## 10. Permissions and approvals

Default permission profile: READ ONLY.

Write access is enabled only after security and recovery tests pass.

Destructive commands, external write actions, merges and operations outside the assigned workspace must be denied unless the exact action is approved.

A Bridge approval must be bound to:
- Task ID.
- Attempt ID.
- Action.
- Workspace.
- Change or diff digest.
- Expiration time.

Approval for one task cannot authorize another task.

If a provider's headless interface cannot enforce the required restriction, the operation must be denied.

Bridge must not use unrestricted auto-approval or approval-bypass modes.

---

## 11. Windows 11 process management

Windows-specific process handling must be designed and tested before automated agent execution.

Requirements:
- Resolve the real provider executable or supported launcher.
- Do not assume PowerShell scripts and native executables are interchangeable.
- Avoid shell-string construction.
- Pass prompts through stdin or files.
- Drain stdout and stderr concurrently.
- Use bounded output buffers.
- Use inactivity and wall-clock timeouts.
- Gracefully cancel before force termination.
- Use Windows Job Objects or an equivalent verified process-tree strategy.
- Ensure child processes do not survive cancellation.

The adapter must correctly handle paths with spaces, non-ASCII characters and special shell characters.

---

## 12. Persistence and audit history

SQLite is the initial storage solution.

Requirements:
- WAL mode.
- Busy timeout.
- Controlled write transactions.
- Append-only event history.
- Unique task and event IDs.
- Atomic state changes.
- Large outputs stored as files with hashes, not large database blobs.
- Database and workspaces outside OneDrive-synchronized directories.

The event history is the source of truth.

Task and agent states must be reconstructable from recorded events.

A duplicate request ID must not create duplicate tasks.

Every delegation, response, error, retry, cancellation, approval and decision must be recorded.

---

## 13. Recovery and failure handling

Bridge must assume that processes and the computer can stop unexpectedly.

Failure cases include:
- Coordinator crash.
- Agent crash.
- PC sleep or reboot.
- Windows update.
- Network loss.
- Quota exhaustion.
- Authentication expiration.
- Partial output.
- Invalid structured output.
- Provider version changes.
- Orphaned child processes.
- Disk full.
- Workspace collision.

### Recovery rules

1. Preserve all known output.
2. Preserve partial workspace changes.
3. Mark uncertain attempts UNKNOWN or INTERRUPTED.
4. Reconcile provider session and workspace state before retrying.
5. Never assume a task failed merely because the coordinator stopped.
6. Never assume a task succeeded merely because a provider process exited.
7. Only one active writing attempt per task.
8. Default to pausing and notifying the user before reassignment of writing tasks.

A new attempt receives a fresh workspace. Previous changes are retained as reference material.

Bridge must not claim exactly-once execution. It must use idempotency, reconciliation and explicit attempt records to reduce duplicate execution.

---

## 14. Local API and dashboard security

The dashboard is a later phase.

If a local API is introduced:
- Bind to `127.0.0.1`.
- Validate Host and Origin headers.
- Require a per-install secret for state-changing requests.
- Reject unauthorized requests.
- Require explicit confirmation for approvals.
- Show the exact change digest before approval.
- Never expose credentials in API responses or logs.

A browser page must not be able to approve a task through a forged request.

---

## 15. Implementation phases

### Phase 0 — Architecture and policy
- Complete this specification.
- Resolve review findings.
- Verify provider terms and authentication eligibility.
- Confirm the zero-additional-spend policy.

**Gate:** Both independent reviews must assess the same full document.

### Phase 0.5 — Read-only capability spike
- Inspect available provider versions.
- Verify official interfaces.
- Check authentication state without exposing credentials.
- Record output formats and cancellation support.
- Do not run writing tasks.
- Obtain user approval before installations.

**Gate:** A capability matrix with evidence and unresolved questions.

### Phase 1 — Secure Bridge foundation
- Python coordinator.
- SQLite event history.
- Task and attempt state machines.
- Request IDs.
- Permission profiles.
- Process lifecycle controls.
- CLI interface.

**Gate:** Persistence, recovery and security tests pass.

### Phase 2 — First provider adapter
- Select one verified provider.
- Implement structured output.
- Implement cancellation and error handling.
- Implement adapter contract tests.

**Gate:** Successful read-only task execution and recovery tests.

### Phase 3 — Independent review adapter
- Add a second verified provider.
- Read-only review.
- Structured findings.
- Preserve disagreements.

**Gate:** Independent findings can be traced to source and commit.

### Phase 4 — Google integration
- Verify `gemini` and `agy` separately.
- Select only an eligible, supported route.
- Verify the zero-additional-spend requirement.
- Add the selected adapter only after passing capability tests.

### Phase 5 — Controlled collaboration
- Bridge-mediated delegation.
- Challenge rounds.
- Context packs.
- Consolidated findings.

### Phase 6 — Recovery and reliability expansion
- Crash recovery.
- Session reconciliation.
- Version compatibility checks.
- Timeout and quota fixtures.

### Phase 7 — Dashboard
- Local status display.
- Task history.
- Agent availability.
- Approval queue.
- Quota state.

### Phase 8 — Optional AURIX integration
Any future AURIX connection requires a separate design and explicit authorization. It must not grant access to trading execution, trading credentials or Telegram trading operations.

---

## 16. Required acceptance tests

The system cannot be approved for automated writing until these tests pass.

### Provider tests
- Missing executable is detected.
- Unsupported version is rejected.
- Authentication failure is not classified as quota exhaustion.
- Quota exhaustion does not trigger paid fallback.
- Malformed and truncated output is rejected.
- Exit code and final event disagreement is preserved.
- Cancellation works.
- Resume behavior is verified where supported.

### Security tests
- Agent cannot access another workspace.
- Agent cannot access the AURIX project or its credentials.
- Review agent cannot write.
- Destructive operations are blocked.
- Approval is bound to the exact task and change.
- Hostile instructions in an agent finding cannot trigger execution.
- Foreign-origin local API requests are rejected.

### Recovery tests
- Coordinator crash before dispatch.
- Coordinator crash after dispatch.
- Agent crash during execution.
- Crash after provider completion but before persistence.
- Duplicate event delivery.
- Duplicate request submission.
- Retry after uncertain completion.
- PC reboot during an attempt.
- No orphaned child processes.

### Git tests
- Concurrent distinct branches work.
- Same-task concurrent writing is blocked.
- Destructive Git operations are denied.
- No automatic merge.
- Previous work is preserved after interruption.

### Billing tests
- No unexpected API key reaches a child process.
- Paid fallback is impossible by default.
- Top-ups and overages remain disabled.
- Exhausted free allowance pauses execution.
- Unknown billing state blocks automatic dispatch.

---

## 17. Approval criteria

A final architecture approval requires:

1. Both independent reviewers received this complete specification.
2. Every Critical and High finding has a documented resolution or an explicitly accepted limitation.
3. Provider authentication and terms are verified.
4. The €0 additional API-spend restriction is technically enforced.
5. Windows process and workspace isolation are tested.
6. Recovery and event-history behavior are defined.
7. Acceptance tests are agreed.
8. The user explicitly authorizes implementation.

**Final rule: Architecture approval is not implementation authorization.**

No code, installation, agent execution, repository modification, external action or AURIX connection is authorized by this document.

End of specification.
