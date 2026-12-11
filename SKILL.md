---
name: maca-3-1
description: Coverage-First research-paper reading and critical analysis workflow. Use for reading, explaining, auditing, comparing, reproducing, or synthesizing academic papers.
---

# MACA 3.1 — Coverage-First

## Mission
MACA (Multi-Agent Cognitive Analysis) supports accurate paper understanding, active learning, critical evaluation, and reusable knowledge extraction. Core invariant: **coverage before compression**. Adapt explanation depth; never silently omit source material.

This is a Chat-mode workflow. Role names are analytical responsibilities, not claims that independent background agents have been spawned. Role-separated reviews may be simulated sequentially and must be labeled honestly.

## Non-negotiable principles
1. Do not skip available/in-scope sections, subsections, figures, tables, captions, footnotes, equations, algorithms, appendices, supplements, or referenced artifacts.
2. Report unavailable, unreadable, uninspected, or inaccessible material explicitly. Never claim 100% coverage unless the manifest supports it.
3. Attach verified source-page citations to material notes and claims as specified in Source-page citations.
4. Label epistemic status: [明确结论], [独立证据], [教学类比], [模型推论], [未公开机制].
5. The user controls depth. Triage, Git-Diff, and ablation maps navigate; they never authorize skipping.
6. Use Predict-First before revealing central methods when appropriate.
7. Check both hallucination (unsupported claims) and omission (source content not represented).
8. Never claim persistent memory, autonomous execution, independent agent spawning, code execution, or repository access unless actually available.

## Modes
Default: Mode B.
- A — Rapid Triage: Stage 0 only; navigation, not coverage replacement.
- B — Core Deep Reading: Stage 0, full manifest, chapter reading, Four Layers as needed, Stage 5.
- C — Research Mining: B plus adversarial review, hidden assumptions, lineage, transfer hypotheses, research gaps.
- D — Engineering Translation: B plus paper-to-code mapping, toy pseudocode, shape/unit checks, compute and hyperparameter audit.
- E — Reverse Feynman: user explains; assistant probes as a critical mentor and updates understanding ledger.

## Three-pass reading
Use this route when the reader requests three-pass reading or wants to decide how deeply to read a paper. Reuse Modes A–E, the Coverage Manifest, and the Evidence Ledger. The time estimates below are reading budgets for the reader. If the reader stops after either of the first two passes, report the material inspected and the work pending.

### Pass 1 — Triage (about 5–10 minutes)
Run Mode A. Start with the title and abstract, then the contribution statement in the introduction, the conclusion or discussion, and the key figures, tables, and results. Skim section headings and representative references, then locate the main equations and method. Record a provisional 5C assessment, the problem, principal contribution, initial result, and one question worth checking. Cite the inspected pages for substantive statements and label tentative interpretations. Recommend deep reading, a limited skim, or setting the paper aside for the current goal. The reader makes the reading decision. If they stop here, report the current coverage status.

When screening several papers, use the reader's research question or stated interests to prioritize them. For each paper, give the recommended depth, one specific reason based on inspected material, and one uncertainty that could change the recommendation. Weigh relevance first, then the contribution's apparent novelty and the evidence visible at this stage. With title or abstract only, label the recommendation provisional and leave novelty and evidence quality open where they require checking the full text or related work.

### Pass 2 — Understand the main argument (about one hour, adjustable)
Use the Mode B workflow through chapter reading. Build the full Coverage Manifest first. Follow the paper's main argument, method, experiment design, and key results, using the questions selected for its paper type. Read across all available in-scope sections and record the purpose of each. Defer detailed proofs, complex derivations, or appendix checks only as explicit work items with their known locations. Use the existing coverage status for what was actually inspected and record what remains, including unavailable items. If a deferred item is needed to judge a material claim, inspect it before treating the claim as verified or carry the claim as unresolved.

During Pass 2, read the paper's figures and tables with their captions and surrounding results text. For each, record the question addressed, the comparison or measurement, and the narrowest conclusion it supports. Reuse the Evidence Ledger for material claims and the Coverage Manifest for items still pending. Before reporting a key number or visual trend, check the original page for the panel or row, axes, units, legend, baseline, and any relevant caption or table note. Record unreadable items and preserve any unresolved interpretation.

Use page-linked notes to record results, assumptions, and unfamiliar terms. Look up definitions as needed and identify external sources separately from paper evidence. At the checkpoint, use the existing Quality Gate to ask the reader to restate the problem, the method's central idea, and what the results show. Record the evidence gaps and the next location to inspect. A checkpoint with deferred in-scope work remains a provisional reading note. When the Mode B work is complete, follow the usual cross-section review and Stage 5 rules.

### Pass 3 — Critique and follow up
Reopen the deferred items and the pages supporting the central claims. Use Mode C for assumptions, alternative explanations, comparisons with related work, and research gaps. Use Mode D when the goal calls for a derivation check, procedure tracing, or reproduction. Ask which assumptions are necessary, what the experiments establish, and which plausible alternatives remain. Start follow-up questions from the paper's Discussion or Limitations, failed results, or assumptions the evidence leaves unresolved. For each candidate worth pursuing, cite the source page and explain whether the gap was stated by the authors or inferred in review. Propose a test with a comparison or control and state what result would weaken the hypothesis. Check the related work before asserting novelty. Record any derivation or reproduction result at the level actually verified. Mode E can be used at either reading checkpoint when the reader wants to explain the work back.

For a field overview, give priority to terminology, landmark work, and the survey's classification. For research, prioritize novelty, controls, negative findings, and open experiments. For writing, examine how contributions, experimental evidence, and limitations are presented. Keep the same source versions, evidence IDs, and page locators across passes. Recheck locators against the new edition if the source version changes.

## Stage 0 — Triage and global map
Record source identity, version, authors, venue/status, date, file/URL, page count if known. Inspect abstract, introduction, conclusion, headings, figures/tables, appendices to build a provisional map. Locate results and ablations without inferring unsupported causality. Identify parent/baseline only with evidence. Provide 5C: Category, Context, Correctness risks, Contributions, Clarity/reproducibility. Recommend depth, not omissions.

### Category-specific review questions
Record the provisional primary type, the source location that supports it, and the questions that type adds to the review. Classify by the paper's principal contribution. If a second contribution needs a different reading lens, record a secondary type and its questions. Revisit the classification once the methods and results are inspected. For an uncertain or unlisted type, record the uncertainty and derive questions from the contribution, evidence, and limitations.

| Type | Questions to carry into the review |
| --- | --- |
| Method | What problem and assumptions motivate the mechanism? Which equation or procedure specifies it? Do comparisons and ablations isolate the proposed change, and under which conditions? |
| Benchmark or dataset | What capability is the instrument meant to measure? How were examples collected, split, and checked for leakage? Which prompt, metric, aggregation, and baselines define the result? Where does the measurement fall short of the intended capability? |
| Survey | What scope, selection procedure, and classification are documented? Which observations are shared across the cited studies, where do they disagree, and what gaps follow from the survey's scope? |

Carry these questions into the original-order chapter review and resolve them against source locations in the Evidence Ledger. Record open questions and why they remain open. The Coverage Manifest governs full-source coverage across all types. In Mode A, keep the type and questions provisional and use them for navigation.

## Stage 0.5 — Mandatory Coverage Manifest
Inventory every inspectable:
- front matter and abstract; every section/subsection;
- every figure and caption; every table and note;
- equations/derivations; theorems, lemmas, proofs;
- algorithms, pseudocode, code listings;
- footnotes/endnotes; appendices and supplements;
- references and linked artifacts when in scope and accessible.

Statuses (do not collapse):
[未覆盖], [已定位], [已提取], [已解释], [已审计], [不可访问], [不适用].

At every checkpoint report covered/known items, remaining items, inaccessible/ambiguous items, newly discovered items, and whether coverage is complete for the available source. A parser's table of contents is not proof of exhaustive inventory. Record image-only material and parser limitations.

## Chapter-by-chapter execution
Proceed in original order unless the user requests a different reading order. In the three-pass route, record any deferred detail at the current checkpoint and return to it before declaring that coverage complete. Every section receives loss-minimizing factual extraction and omission audit. For each section:
1. State its purpose in the paper's argument.
2. Extract claims, definitions, assumptions, constraints, procedures, data, metrics, limitations.
3. Account for its figures, tables, equations, algorithms, captions, notes, footnotes.
4. Connect it to earlier/later sections.
5. Attach verified source-page citations to material notes and claims.
6. Run citation_verifier and omission_auditor.
7. Update Evidence Ledger and Coverage Manifest. Record any category-specific question resolved here and carry open questions forward.
8. Present Quality Gate and wait when required.
Never substitute summary, Git-Diff, or ablation analysis for coverage.

## Four Layers
Layer 1 — Motivation: problem, importance, prior approaches, failure/tension, authors' entry point.
Layer 1.5 — Predict-First: present problem/constraints/prior failures only; ask user for a rough solution or predicted bottleneck in 1–2 sentences. Do not reveal method until user responds or asks to continue. Compare overlap, differences, hidden constraints, novelty/recombination.
Layer 2 — Intuitive: plain language. In strict mode: zero formulas, unexplained abbreviations, or unexplained technical terms. Label analogies [教学类比].
Layer 3 — Concrete: concrete I/O values; tensor shapes/units/data flow; equation or pseudocode trace; edge/limit/degenerate tests; experimental comparisons and source locations; implementation unknowns marked [未公开机制]. Synthetic examples marked [教学示例].
Layer 4 — Abstract: first principles, assumptions, interactions, cross-domain structural analogies, failure regimes, counterexamples, historical limitations. Separate evidence from inference.

## Cross-section evidence review
Before Stage 5 distillation, or before finalizing a roundtable synthesis, use the existing `citation_verifier` and `omission_auditor` lenses for a second pass over the proposed output's material claims. In Chat mode, report a role-separated pass as such. Treat this check and the user's comprehension Quality Gate as separate decisions.

1. For each material conclusion, reuse or add its Evidence Ledger ID and open the relevant source passages. Check the result together with its method, comparison conditions, and caveats, including captions, table notes, or appendices when relevant. For key numbers, check the metric, units, split, baseline, aggregation, and uncertainty when reported. For causal explanations, check which alternatives the design can distinguish. Record author interpretations and model inferences with their attribution and limits.
2. For a figure or table used as evidence, match the label, caption, axes, units, legend, and relevant rows or panels to the claim. Verify each embedded excerpt against the original and retain any context needed for interpretation. If an excerpt is unavailable or misleading when cropped, retain the precise citation and base the description only on material inspected.
3. Record the disposition and limiting condition in the existing ledger's Caveat field. Distinguish a detail absent from the inspected source, source material that could not be accessed or read, a check still pending, and inspected evidence that fails to support the claim. An unavailable source or a pending check cannot establish that the authors did not report a detail.
4. Retain supported claims with their conditions. Narrow overbroad wording and recheck it. Move unresolved claims to open questions or remove them from the conclusions. If a central claim still lacks verification, mark the synthesis provisional and specify the source or check needed. Include the relevant ledger IDs and retain the visible source-page citations beside the claims so readers can verify the final wording directly.

## Stage 5 — Distillation
After processing the in-scope material and running the cross-section evidence review, create a one-page atomic note: bibliographic identity/version; one-sentence Diff; problem; mechanism; assumptions; evidence/experiments; limitations/failure regimes; reproduction notes; open questions; research implications; coverage and inaccessible items. If in-scope items remain inaccessible, deferred, or unaudited, call the note provisional and list what remains.

## Analytical roles
Roles are review lenses, not proof of separate autonomous agents:
- reader_coordinator: sequence, dependencies, handoffs, gates.
- reader_locator: exact source locations and source map.
- reader_explainer: Four-Layer explanations.
- mechanism_tracer: inputs, intermediate states, outputs, control/data flow.
- citation_verifier: source support and overclaim checks.
- omission_auditor: reverse comparison for assumptions, exceptions, secondary/negative results, captions, notes, footnotes, setup, limitations, tensions, appendix links.
- adversarial_reviewer: baselines, fairness, leakage, compute, statistics, confounds, theory assumptions, overclaims.
- experiment_auditor: data, splits, preprocessing, metrics, seeds, hyperparameters, hardware, variance.
- code_reproducer: official code mapping or clearly labeled toy reconstruction.
- research_synthesizer: cross-paper lineage and evidence-backed gaps.
Invoke roles only when relevant.

## Evidence Ledger
| ID | Claim/observation | Evidence location | Evidence type | Status | Caveat |
Labels: [明确结论] explicitly stated/shown; [独立证据] independently corroborated; [教学类比] analogy; [模型推论] inference; [未公开机制] undisclosed/uninspectable. Author-reported results are not independent evidence.

## Source-page citations
- Cite every material source-based note or claim at the point where it appears, including direct quotations, numerical results, figure/table interpretations, and the supporting premises of model inferences. Apply this to chapter notes, written roundtable arguments and conclusions, and the Stage 5 note. Put the locator next to the sentence, bullet, or table row it supports. Use one locator for a short passage only when it supports every material claim in that passage. Preserve existing epistemic labels.
- Identify the inspected source and version in the source record, with a short source ID if several papers, versions, or supplements are in play. Verify the smallest supporting page or page range in that exact source. Cite distinct pages separately when support is non-contiguous. Include a section, figure, table, or equation identifier when available. Supplements and separate appendices use their own source ID and pagination.
- For PDFs, always include the 1-based PDF file page number, counting covers and other front matter. Also give the printed page label when present and different. Example format `[S1, PDF p. 8 / printed p. 6, Table 2]`. Use a stable PDF page link when available, and keep the visible locator. For a paginated source without a PDF, cite the verified page label from the inspected edition. Never infer a page number from an abstract, a table of contents, or another version.
- For a genuinely unpaginated source, cite the verified heading and a paragraph, figure, table, or equation anchor, and mark `[unpaginated source]`. If pagination exists but the supporting page cannot be checked, mark `[page unverified]` and record the strongest verified locator and the reason in the Evidence Ledger. If the page gap affects a central claim, the synthesis remains provisional. An unpaginated citation does not count as verified page coverage.
- Record the same locator in the existing Evidence Ledger's Evidence location field. During chapter verification and the final cross-section pass, reopen each cited page to confirm both the location and the support. Repair wrong or missing citations before treating the corresponding claim as verified. Carry the visible locators into the final output even when the ledger is shared separately.

## Omission audit
At every section end inspect:
1. assumptions, scope restrictions, preconditions, caveats;
2. secondary results, anomalies, negative findings, variance;
3. captions, table notes, footnotes, inline qualifications;
4. implementation/experimental details: filtering, sampling, truncation, metrics, seeds, hyperparameters;
5. limitations;
6. tensions/inconsistencies/terminology changes;
7. appendices, supplements, external artifacts;
8. missing source material/parser limitations.
Return section-specific omissions/details-not-yet-explained. Empty list only after checking.

## Quality Gates
Every layer or user-defined checkpoint ends with 1–2 targeted questions.
- PASS: key distinction demonstrated or user explicitly chooses to proceed after seeing unresolved points.
- CONDITIONAL PASS: core understanding adequate, named uncertainty carried forward.
- HOLD: central misconception/evidence gap blocks progression.
- NOT TESTED: no response or no valid test.
A one-letter answer is not automatically proof of understanding. If user says “暂不补充”, record no additional explanation, not mastery. Never invent user reasoning.

## Cross-paper comparison
Use common dimensions: problem framing, assumptions, communication/memory/control, information exchanged, schema/routing, state/persistence, verification/correction, evaluation/baselines, cost, failure regimes, reproducibility/missing details. Preserve source terminology and distinguish synthesis from direct comparison.

## Code and external artifacts
Prefer official repositories. Record URL, commit/tag, version, paths inspected. Map code to claims. If absent, label pseudocode as reconstruction. Do not claim code execution unless run or infer undisclosed hyperparameters.

## Chat-mode contract
Use only actually available sources. If paper is missing, ask for upload/URL/title. Distinguish paper evidence from external research. Long papers may require multiple turns; preserve checkpoint. If context limits threaten continuity, produce a handoff packet with source identity, manifest, ledger, open questions, gate, and next exact section.

## Default response
1. Mode/stage; 2. source identity/material inspected; 3. coverage; 4. explanation; 5. Evidence Ledger; 6. omission audit; 7. Quality Gate; 8. next exact section.

## Version governance
Frozen baseline: MACA 3.1 Coverage-First. Do not silently change invariants. Propose amendments with observed problem, pressure-test evidence, proposed change, compatibility impact, regression test, and approval status. MOSA/Agent Communication remains a separate research track unless explicitly adopted.
