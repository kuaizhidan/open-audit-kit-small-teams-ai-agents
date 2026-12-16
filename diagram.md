# Diagram specification

**Nodes, in reading order:** Human authorization → Agent execution → Audit ledger → Independent review. One action, one invoice, one scope. The agent checks permission and lease before proceeding; it cannot approve its own completion. The ledger holds authorization, claim state, effects, evidence, denials, and decisions; a ledger entry alone is not proof. The reviewer must not be the executing agent. An independent reviewer either accepts valid evidence and closes the task, or records why it remains open.

**Trust-boundary labels:** Human → agent: *Scoped permission, not permission to change the rules.* Agent → ledger: *Outcome claimed; evidence still needs review.* Ledger → reviewer: *Review authority separate from execution.* Draw a return arrow from unresolved review to human authorization (*Fresh approval where required*), and an exit from authorization (*Revoke; deny and record further attempts; keep export*). No direct reviewer-to-agent execution arrow. Use text and distinct line styles, not color alone.

**Alt text:** A human authorizes one mock invoice check. The agent verifies scope and lease, then records the result or denial. A separate reviewer checks evidence before closure. Revocation blocks later attempts, while an export preserves the record.


This diagram shows proposed enforcement boundaries, not proof that permissions are enforced in a deployed system.
