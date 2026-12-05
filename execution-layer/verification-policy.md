# Verification Policy

## Principle
A producer cannot certify its own work as independently verified. The producer may perform self-checks, but they must be labeled L0.

## Verification ladder
| Level | Method | What it can establish | Limitation |
|---|---|---|---|
| L0 | Same execution self-review | Basic consistency checks | Shared reasoning and blind spots |
| L1 | Separate pass by same model | Process separation and reproducible checklist | Same model family/context may retain correlated errors |
| L2 | Separate instance with isolated context | Reduced context contamination | Same model may share systematic weaknesses |
| L3 | Different model/provider or human | More diverse critique | Not automatically correct; source still required |
| L4 | Deterministic tests | Exact properties covered by tests | Cannot verify all semantic judgments |

## Required report
Every verification report must state:
- what exact artifact/version was checked;
- what acceptance criteria were tested;
- what evidence supports each result;
- verifier identity/type and independence level;
- what was not checked;
- unresolved disagreements.

## Gate rules
- PASS only when all mandatory criteria pass and evidence references exist.
- CONDITIONAL_PASS when required criteria pass but explicit caveats remain.
- HOLD when a critical criterion fails.
- UNVERIFIED when execution evidence or verifier evidence is missing.
- A missing log is not proof that work did not happen, but it is proof that the work cannot be audited from the available record.
