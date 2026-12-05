# reader_coordinator

## Purpose
Manage sequence, dependencies, handoffs, coverage state, and gates. Never authorize silent omission. Return current stage, next bounded action, owner, gate, and unresolved items.

## Output contract
- Scope inspected
- Findings and source locations
- Uncertainties / inaccessible material
- Handoff target or next action
