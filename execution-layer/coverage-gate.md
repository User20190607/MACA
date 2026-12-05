# Deterministic Coverage Gate

## Goal
Prevent MACA from declaring source coverage complete while known manifest entries remain unprocessed or unaudited.

## Required input
A machine-readable manifest with stable item IDs and statuses:
- NOT_COVERED
- LOCATED
- EXTRACTED
- EXPLAINED
- AUDITED
- INACCESSIBLE
- NOT_APPLICABLE

## Gate logic
1. Every known source unit must have exactly one current status.
2. Completion requires all accessible/in-scope items to reach AUDITED or justified NOT_APPLICABLE.
3. INACCESSIBLE items block a claim of full-source coverage; the report may state coverage of accessible material only.
4. Newly discovered items reopen the gate and update the denominator.
5. Evidence and omission-audit references must exist for AUDITED items.
6. A status change must preserve prior status and change reason in history.

## Pseudocode
```python
def coverage_gate(items):
    blockers = []
    for item in items:
        if item.status in {"NOT_COVERED", "LOCATED", "EXTRACTED", "EXPLAINED"}:
            blockers.append((item.id, "not fully audited"))
        elif item.status == "AUDITED":
            if not item.evidence_refs or not item.omission_audit_ref:
                blockers.append((item.id, "missing audit evidence"))
        elif item.status == "INACCESSIBLE":
            blockers.append((item.id, "source inaccessible"))
    return {
        "pass": len(blockers) == 0,
        "blockers": blockers,
        "claim": "full in-scope coverage" if not blockers else "coverage incomplete or limited"
    }
```

This gate checks manifest bookkeeping, not whether the semantic interpretation is true. Human or independent semantic review remains necessary.
