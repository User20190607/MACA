# Execution Layer Rollout Plan

## EL-0 — Protocol freeze
- Keep MACA 3.1 unchanged.
- Adopt execution statuses, run record schema, and verification levels.
- Add explicit simulated-vs-executed distinction to reports.

## EL-1 — Observable Chat workflow
- Each role pass emits an input/output handoff record.
- Coordinator records run IDs and artifacts.
- Same-model checks are labeled L0/L1, never independent.
- Missing evidence yields UNVERIFIED.

## EL-2 — Deterministic support
- Validate YAML/JSON schemas.
- Run coverage manifest completeness checks.
- Check required evidence and omission-audit references.
- Preserve run history and artifact hashes.

## EL-3 — Independent execution
- Add separately invoked model instances or external agents.
- Isolate context where practical.
- Record provider/model/version and exact task payload.
- Add blinded evaluation samples to reduce anchoring.

## EL-4 — Heterogeneous evaluation
- Add a different model/provider or human reviewer.
- Compare disagreements against original source.
- Measure reviewer agreement and error detection, not just majority vote.

## EL-5 — Real swarm runtime
- Only after EL-0 to EL-4 are tested, introduce message transport, task queue, retries, timeouts, permissions, and shared memory.
- Keep communication protocol and execution runtime separately testable.

## Success criteria
- No role marked EXECUTED without a traceable run record.
- No role marked VERIFIED based solely on self-review.
- Coverage gate blocks incomplete manifests.
- Every failure/retry/correction is traceable.
- Independent verification states its actual independence level.
