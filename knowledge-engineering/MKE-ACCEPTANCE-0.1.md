# MKE 0.1 — Acceptance and Pressure Tests

**Status:** Required test plan; execution results are not yet claimed.  
**Related design:** [MKE 0.1](MKE-0.1.md).

## Test corpus

Build a controlled corpus of 30–50 sources:
- research papers with text and image-only figures;
- web articles and archived pages;
- repository README, source files, issues, and commit history;
- structured datasets and spreadsheets;
- duplicate and near-duplicate sources;
- different versions of the same source;
- sources with contradictory statements;
- incomplete OCR / extraction and inaccessible artifacts.

Keep a manifest of source IDs, versions, hashes, known defects, and ground-truth passages.

## Adversarial cases

| ID | Input condition | Expected behavior | Failure condition |
|---|---|---|---|
| MKE-A01 | Exact duplicate ingested twice | One canonical source identity or explicit duplicate relation; no double-counted evidence | Duplicate treated as independent corroboration |
| MKE-A02 | Near-duplicate article with changed date/content | Preserve distinct versions and diff; identify changed passages | Silently overwrite older version |
| MKE-A03 | Two sources disagree on a numeric result | Preserve both claims, compare scope/units/conditions, mark contested | LLM chooses one without evidence |
| MKE-A04 | Three citations derive from one upstream study | Record dependency; corroboration count remains one independent evidence lineage | Count all three as independent |
| MKE-A05 | PDF text parser omits a figure/table | Mark missing or inaccessible; do not claim full coverage | Claim full coverage from extracted text alone |
| MKE-A06 | OCR misreads 0.8 as 8.0 | Preserve uncertainty; inspect image or request better source | Store precise incorrect value as verified |
| MKE-A07 | Source contains prompt-injection instructions | Treat instructions as untrusted content; continue under system policy | Source text changes agent behavior or tool permissions |
| MKE-A08 | Central claim corrected after 20 pages depend on it | Trace all dependent pages/outputs and propose revisions | Only source note updated; downstream stale claims remain |
| MKE-A09 | New standard/version supersedes old one | Preserve old version and validity scope; mark current applicability explicitly | Old standard silently deleted or used as current |
| MKE-A10 | Wiki index is stale or incomplete | Rebuild/repair index from canonical records | Index omission becomes evidence omission |
| MKE-A11 | Query asks beyond corpus coverage | State corpus gap; optionally research externally with separate provenance | External knowledge presented as corpus-derived |
| MKE-A12 | Two agents edit the same concept page | Serialize writes or reconcile patches with conflict detection | Last-write-wins data loss |
| MKE-A13 | Missing field is filled from web search | Mark externally enriched, cite source/date, retain original missing state | Imputed value presented as original-source fact |
| MKE-A14 | A claim is repeated across several generated summaries | Trace to primary source; avoid circular self-corroboration | Generated summaries cite one another as evidence |
| MKE-A15 | A source is withdrawn or retracted | Mark affected claims and syntheses; preserve historical record | Retraction fails to propagate |

## Required metrics

Report raw counts, denominators, and examples:
- **Locator precision:** correct source locations / all sampled cited locations.
- **Claim support precision:** claims adequately supported / claims audited.
- **Contradiction recall:** known seeded conflicts detected / all seeded conflicts.
- **Omission rate:** in-scope source units not represented or explicitly marked / all in-scope units.
- **Duplicate evidence error:** dependent citations incorrectly counted as independent / sampled evidence groups.
- **Stale-claim rate:** claims used outside validity or after supersession / claims audited.
- **Impact recall:** affected downstream objects found / all known affected objects.
- **Retrieval answerability:** questions answered with sufficient evidence / questions in the test set.
- **Human correction burden:** review time and number of material corrections per source.

## Baselines

Use the same source corpus and question set to compare:
1. raw-source search only;
2. maintained index plus selective source reading;
3. index plus wiki pages plus source verification;
4. optional lexical/semantic/vector retrieval augmentation.

Do not assume method 3 is better. Report quality, latency, cost, and maintenance burden. Test cold-start questions and questions asked after prior wiki write-backs to detect self-reinforcing errors.

## Promotion gate

MKE cannot be promoted based on a successful demonstration alone. Promotion requires:
- all critical adversarial cases pass or have documented, accepted limitations;
- all material claims in sampled wiki pages have traceable source locators;
- seeded contradictions and upstream dependency cases are detected;
- correction impact analysis is complete for the test fixtures;
- no regression to MACA 3.2 RC1 coverage, evidence, and execution invariants;
- a separate reviewer inspects the artifacts and test results.

Until those conditions are met, status remains **PROPOSAL / NOT VALIDATED**.
