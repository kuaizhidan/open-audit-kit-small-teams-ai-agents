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
