# Escalation Policy

A failure means an unmet acceptance criterion backed by evidence, not just an unhelpful model response. Count failures for the same root issue only. Diagnose before increasing effort; no identical blind retries.

- L1: routine implementation.
- L2: first failed attempt/test; inspect diagnostics.
- L3: second failure for the same root cause; consider alternate model.
- L4: design/requirements conflict, or failed diagnosis requiring architecture review.
- L5: critical arbitration, irreconcilable constraints or continued unresolved failures; independent critique where possible, then human adjudication.

Preserve requirements, diffs, logs, test outcomes and hypotheses across escalation. Do not reduce safety verification to recover speed. Reset to L1 only for an independent task.
