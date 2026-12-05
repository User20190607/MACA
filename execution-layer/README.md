# MACA Execution Layer (EL) — Proposal v0.1

## Purpose
Make MACA execution observable and auditable. The system must not treat a role declaration or self-reported completion as proof that work occurred.

## Relationship to MACA 3.1
- MACA 3.1 remains the frozen cognitive/research protocol.
- Execution Layer (EL) is a separate, additive architecture proposal.
- EL records actual tool/model/human actions, artifacts, verification, and failures.
- MOSA remains a separate research track for memory and inter-agent communication.

## Core invariants
1. Every task has an ID, owner, input references, expected outputs, and acceptance criteria.
2. Every execution record distinguishes EXECUTED, SIMULATED, NOT_EXECUTED, and BLOCKED.
3. A role name is not an execution identity.
4. A completion claim requires inspectable artifacts or independently verifiable observations.
5. Self-review is not independent verification.
6. Independent verification must disclose its independence level and shared dependencies.
7. Missing logs or artifacts mean UNVERIFIED, not PASS.
8. Preserve failures, retries, corrections, and superseded outputs; never silently overwrite history.

## Execution independence levels
- L0 — Self-review: same model/agent reviews its own output.
- L1 — Separated pass: same model, separate stage/context/instructions, explicit artifact handoff. Useful but not independent in the strong sense.
- L2 — Independent instance: separate execution instance, with isolated context and blinded or bounded input where feasible.
- L3 — Heterogeneous verification: different model/provider or independent human reviewer.
- L4 — Deterministic verification: tests, parsers, schema validators, hashes, exact comparisons, or domain-specific deterministic checks.
These levels are not a simple quality ranking. L4 is excellent for properties that can be formalized; it cannot judge every semantic claim. L2/L3 can still share blind spots.

## Execution statuses
- EXECUTED: action occurred and a trace/artifact is available.
- SIMULATED: role responsibilities were emulated by another single execution主体; not a separate agent.
- NOT_EXECUTED: no action was performed.
- BLOCKED: attempted but blocked by missing access, source, tool, or dependency.
- UNVERIFIED: action is claimed or implied but evidence is insufficient.
- VERIFIED: a stated acceptance criterion was checked by a named verification process and evidence is attached.
Never equate EXECUTED with VERIFIED.

## Minimum lifecycle
1. Plan task and acceptance criteria.
2. Register inputs and source versions/hashes.
3. Execute with traceable actor and tool/model identity when available.
4. Save immutable output artifacts and execution record.
5. Verify outputs against criteria using the strongest suitable independent method.
6. Record outcome, caveats, and unresolved risks.
7. Update MACA coverage/evidence ledgers only from traceable outputs.

## First implementation target
Do not build a complex distributed swarm immediately. First implement a local, inspectable execution ledger and deterministic gate checks around MACA's Coverage Manifest and Evidence Ledger. Then connect real independent agents/runtimes.

## Non-goals
- EL does not itself spawn agents.
- EL does not guarantee truth merely because logs exist.
- EL does not claim that multiple model calls are independent if they share context, weights, tools, or upstream outputs.
