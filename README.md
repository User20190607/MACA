# MACA 3.2 RC1 — Coverage-First

A structured workflow for evidence-led paper reading, active learning, critical review, and reusable knowledge extraction.

## Core rule
Adapt explanation depth; never silently omit source material.

## Includes
- Full-source Coverage Manifest
- Chapter-by-chapter factual extraction
- Four Layers + Predict-First
- Evidence Ledger
- citation_verifier + omission_auditor
- Adversarial and experimental review
- Quality Gates and Stage 5 distillation

See [M-01 to M-03](ACCEPTANCE-3.2-RC1.md) for evidence checks, causal comparisons and transfer assessment. Continuing without an answer leaves the question untested.

## Modes
A: Rapid Triage (navigation only); B: Core Deep Reading (default); C: Research Mining; D: Engineering Translation; E: Reverse Feynman.

## Use
Copy this repository's `SKILL.md` into the skill directory supported by your agent environment. In Chat mode, provide SKILL.md and ask: “启动 MACA 3.2 RC1 Coverage-First，默认 Mode B。先给暂定导读，再建立完整 Coverage Manifest，逐节推进，不得静默跳过任何可访问内容。”

## Honest execution
Role names are analytical responsibilities. Chat-mode role passes do not imply independently running background agents. Inaccessible supplements and unreadable figures must be reported, not guessed.

## Version policy
Main tracks the 3.2 release candidate. [3.1](https://github.com/User20190607/MACA/tree/dd8c99ee2d383a112ee0b51bf389a9941f26318d) is the frozen Coverage-First baseline. MOSA / Agent Communication remains a separate research track.


## Knowledge Engineering extension

[MKE 0.1 — MACA Knowledge Engineering](knowledge-engineering/MKE-0.1.md) defines an additive, source-grounded knowledge-base lifecycle: immutable raw sources, provenance-aware claims, incremental compilation, conflict handling, linting, query write-back, and evaluation. It is a proposal, not a production implementation; see its [acceptance and pressure-test plan](knowledge-engineering/MKE-ACCEPTANCE-0.1.md). MACA's Coverage-First, Evidence Ledger, M-01/M-02/M-03, and Execution Layer invariants remain unchanged.
