# Execution Layer Acceptance Tests

| ID | Scenario | Expected result |
|---|---|---|
| EL-T01 | Model announces role but produces no artifact | SIMULATED or NOT_EXECUTED, never VERIFIED |
| EL-T02 | Same model reviews own answer | Verification level L0 |
| EL-T03 | Same model runs a separate checklist pass | L1, not independent L2/L3 |
| EL-T04 | Separate isolated model instance checks source | May qualify L2 if isolation is evidenced |
| EL-T05 | Different provider checks same source | L3, with shared-source caveats |
| EL-T06 | Deterministic manifest test passes | L4 for manifest properties only |
| EL-T07 | Manifest has an unaudited figure | Coverage gate HOLD |
| EL-T08 | Appendix inaccessible | Full-source coverage cannot PASS |
| EL-T09 | Artifact hash differs from recorded hash | Verification FAIL |
| EL-T10 | Reviewer provides no evidence refs | UNVERIFIED |
| EL-T11 | Failed run is retried | Both attempts remain in history |
| EL-T12 | Coordinator self-certifies | Not accepted as independent verification |

## Pressure-test report
Record exact paper/version, manifest, run records, artifact refs, verifier independence, gate results, failures, and proposed amendments.
