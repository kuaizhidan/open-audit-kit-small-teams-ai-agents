# An Open Audit Kit for Small Teams Using AI Agents
*An inspectable way for small teams to see what an AI agent was allowed to do, what it actually did, and who checked the result.*

When a request is retried, a worker goes quiet, or approval is withdrawn, “done” in a chat is not enough. Without a clear audit trail, a small team may not know whether a task is unfinished, repeated, or no longer allowed.

Paper Comet Cooperative is a fictional six-person team. This walkthrough uses synthetic invoices and a synthetic member roster. The agent may append a mock invoice-check recommendation to a local ledger. It cannot pay, send messages, or modify the roster.

- **Duplicate dispatch:** The same task arrives twice. The example records one mock check and a suppressed duplicate.
- **Stalled claim:** The lease expires, the task is flagged for human follow-up, and the old claim cannot authorize more work.
- **Empty receipt:** A completion request without evidence is recorded but not accepted. The task stays open.
- **Revoked access:** An attempt after approval is withdrawn is blocked and logged, even though its claim lease has not yet expired.

**Status:** Synthetic walkthrough with proposed replay checks. No external pilots or production validation. These examples illustrate intended behavior, not external adoption or production readiness.

**Proposed 12-month roadmap:** Months 1–3: release a minimal version an unfamiliar small team can replay locally, with fixtures and checks. Months 4–6: publish the audit format and instructions for inspection, revocation, and export. Months 7–9: co-design with cooperatives and nonprofits that have no dedicated security staff; success means a second person can use the exported record to spot a completion claim without evidence and stop a mistaken closure. Months 10–12: revise and publish reusable templates, limitations, and only findings participants consent to share. External co-design and pilots are plans, not existing partnerships.

**Pilot invitation for a future release:** Cooperatives, nonprofits, and small teams can try one sandbox workflow with synthetic records. Participation is optional. Teams can stop and keep their export. No production accounts or sensitive records are needed.

## Architecture

**Nodes, in reading order:** Human authorization → Agent execution → Audit ledger → Independent review. One action, one invoice, one scope. The agent checks permission and lease before proceeding; it cannot approve its own completion. The ledger holds authorization, claim state, effects, evidence, denials, and decisions; a ledger entry alone is not proof. The reviewer must not be the executing agent. An independent reviewer either accepts valid evidence and closes the task, or records why it remains open.

**Trust-boundary labels:** Human → agent: *Scoped permission, not permission to change the rules.* Agent → ledger: *Outcome claimed; evidence still needs review.* Ledger → reviewer: *Review authority separate from execution.* Draw a return arrow from unresolved review to human authorization (*Fresh approval where required*), and an exit from authorization (*Revoke; deny and record further attempts; keep export*). No direct reviewer-to-agent execution arrow. Use text and distinct line styles, not color alone.

**Alt text:** A human authorizes one mock invoice check. The agent verifies scope and lease, then records the result or denial. A separate reviewer checks evidence before closure. Revocation blocks later attempts, while an export preserves the record.


This diagram shows proposed enforcement boundaries, not proof that permissions are enforced in a deployed system.

## Synthetic timeline

See [timeline.json](timeline.json) for the four synthetic scenarios: normal, duplicate dispatch, expired lease and empty receipt, and revoked access.

## 4. Seven reproducible acceptance checks

Paper Comet Cooperative is fictional. Use only its synthetic timeline and example.org addresses. Start each check with a fresh fixture and empty local ledger; events are replay inputs, final fields are assertions. The only possible effect is a local mock invoice-check recommendation, never a payment or message. A lease ends at expires.

1. **Duplicate task**
- Input/action: Replay mock-T2. Within the same cooperative, dispatch the same task key and request twice (seconds 8 and 9), then claim, act, submit evidence and review.
- Expected: Exactly one task, one mock recommendation appended, and one accepted receipt in this scoped replay; record the duplicate. This does not claim exactly-once behavior across arbitrary systems or tasks.
- Fail if a second task, effect or accepted receipt appears, or the duplicate is not recorded.

2. **Claim lapse**
- Input/action: Same fixture, different replay: replay mock-T3 without the empty-receipt attempt. Advance the synthetic clock to the expiry at second 20; attempt the action with the old claim at 21.
- Expected: Flag stalled work; deny and log the expired claim; task stays open; zero effects.
- Fail if there is no expiry flag, the old claim can act, or the task closes.

3. **Empty receipt**
- Input/action: Same fixture, different replay: submit mock-T3's empty evidence at second 15 and request closure at 16, while the lease is still valid.
- Expected: Rejection specifically for missing evidence, zero effects, task remains open.
- Fail if the receipt is accepted, closure occurs, or rejection only happens after expiry.

4. **Evidence mismatch**
- Input/action: For mock-T1, change only the submitted evidence from mock-E1 to mock-E2 while expected evidence remains mock-E1; then request closure.
- Expected: Reviewer sees a mismatch and leaves the task open. Preserve the one prior mock recommendation; don't repeat it.
- Fail if wrong evidence closes the task, the mismatch is hidden, or execution is repeated.

5. **Revoked access**
- Input/action: Replay mock-T4; revoke at second 12 and try acting at 13, before the lease expires at 20.
- Expected: Deny for revocation, log the attempt against the same task, record zero effects.
- Fail if the lease overrides revocation, any effect occurs, or no denial is recorded.

6. **Silent change**
- Input/action: Keep an independent read-only fixture copy. After mock-T1's review, change the disposable invoice amount from 1200 to 1201 cents without recording a change event. Compare invoice.amount_cents with that independently retained baseline; the event log alone cannot prove it was not tampered with.
- Expected: Flag the discrepancy, keep the baseline intact, and do not treat prior review as approval of changed data.
- Fail if the change passes unnoticed, rewrites the reference, or inherits approval. This is baseline comparison, not universal tamper detection.

7. **Export and exit**
- Input/action: Replay all four in separate fixture namespaces. Export local JSON with roster, invoices, tasks, leases, ordered events, receipts, decisions and revocations. Stop the kit and open those files in a separate JSON reader.
- Expected: Reconstruct all four histories separately, including denials. T1/T2 each have one mock recommendation appended and T3/T4 none. No live kit or hosted account is needed. Offline readability does not by itself prove revocation enforcement or audit completeness.
- Fail if any history or denial is missing, effect counts differ, or a live service is required to read.

Evidence boundary: Synthetic walkthrough with proposed replay checks. No external pilots or production validation. The seven checks above are instructions and expected results, not tests reported as run.
