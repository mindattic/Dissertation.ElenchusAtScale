---
layer: spec
status: living
---
# Elenchus at Scale — Product specification

> The complete product, written down before it is built (owner, 2026-11-30, MAT-T360). Every epic, feature and
> story the finished product will have is listed here, built or not. The ticket tree mirrors this file one to one:
> every ID below is a ticket. Nothing gets built unless it is here, and anything taken out of here is closed wont-do
> in the tree. `docs/RELEASE.md` says which part of this the current milestone delivers.

## 1. Product definition
**Place in the ecosystem:** a writing product (`docs/ECOSYSTEM.md` §2.2), built on the scholarly-writing platform (Dissertation.Tools).

*Socratic Oral Assessment by Synthetic Examiners*, subtitled *Elenchus at Scale: A Design Framework and Test Plan for Fair, Scalable Oral Examination* (working title until 1 December 2026: *Elenchus at Scale*), is a dissertation manuscript. Using Gadfly as
its case, it argues that whether a synthetic Socratic examiner's evidence is fit to inform a grade depends on five
conditions (wide sampling across the instructor's objectives, anchored rubrics, fairness controls, blind human grading
with reconciliation, integrity signals as context) more than on model capability, and it designs the empirical test
that would show whether a system meets them. Its readers are a degree committee or a journal's reviewers, and anyone
checking its sources. The finished product is the full manuscript (front matter, eight chapters, references and the
verification ledger), verified, reviewed, formatted to the chosen program's rules, exported to PDF, Word and Markdown,
published on GitHub Pages and submitted.

## 2. Scope boundary
### 2.1 In the product
- Front matter: abstract, authorship statement, abbreviations.
- Chapters 1 to 8: introduction, literature, formal model, the Gadfly method, validity/fairness/integrity,
  limitations, the design of an empirical test, conclusion.
- References (APA 7) and Appendix A, the source verification ledger, with the research notes it relies on.
- Export and publishing through Dissertation.Tools; submission to the program or venue the owner chooses.

### 2.2 Never in the product
- Running the Chapter 7 study, a Gadfly pilot or any data collection: the dissertation designs the test and reports
  no result (BIBLE §3).
- Fitting the Chapter 3 model to data, for the same reason.
- Changes to Gadfly; Chapters 4 and 5 stay pinned to commits `e691015` and `5643444`.
- Companion papers or articles derived from the dissertation.
- Open-ended bughunts and repo clean-up sweeps (DEAS-T2, closed wont-do).

## 3. Users and roles
- **The author (owner):** chooses the program or venue, signs off the submission.
- **Examiners and reviewers:** read the manuscript and check its sources through Appendix A.
- **Agents:** draft, verify and export under the BIBLE's laws (citations at their recorded levels, never hand-edit an
  export, every pass recorded in the ledger).

## 4. Requirements
Status is **built** (closed ticket, with evidence) or **MS-44** (the active milestone, which is also the last: the
submitted manuscript is the finished product).

### E1. Manuscript foundation — DEAS-T26 — built
The argument is drafted, sourced and published.

#### F1.1 Argument chapters — DEAS-T27 — built
- **S1.1.1 Chapter 1 Introduction** — DEAS-T28 — built. Evidence: `chapters/01-introduction.md`.
- **S1.1.2 Chapter 2 Literature** — DEAS-T29 — built. Six literatures reviewed against the ledger.
  Evidence: `chapters/02-literature.md`.
- **S1.1.3 Chapter 3 Formal model** — DEAS-T30 — built. Evidence: `chapters/03-formal-model.md`.
- **S1.1.4 Chapter 4 Gadfly method** — DEAS-T31 — built. Evidence: `chapters/04-gadfly-method.md`.
- **S1.1.5 Chapter 5 Validity, fairness and integrity** — DEAS-T32 — built.
  Evidence: `chapters/05-validity-fairness-integrity.md`.
- **S1.1.6 Chapter 6 Limitations** — DEAS-T33 — built. Evidence: `chapters/06-limitations.md`.

  Acceptance for each: given the chapter, when it is read, then it is full prose with no "Status: outline" marker and
  every citation appears in the reference list and Appendix A at its level.

#### F1.2 Sources and ledger — DEAS-T34 — built
- **S1.2.1 Reference list** — DEAS-T35 — built. 83 works, APA 7. Evidence: `chapters/80-references.md`.
- **S1.2.2 Verification ledger** — DEAS-T36 — built. Evidence: `chapters/90-appendix-verification-ledger.md`,
  `references/VERIFICATION.md`, `references/UNRETRIEVED.md`.
- **S1.2.3 Draft front matter** — DEAS-T37 — built. Evidence: `chapters/00-front-matter.md`.

#### F1.3 Export and publishing — DEAS-T38 — built
- **S1.3.1 Export through Dissertation.Tools** — DEAS-T39 — built. As the author, I want `scripts\export.ps1` to
  export PDF, Word and Markdown, so that no export is ever hand-edited. Evidence: 9d583ad, d55ce65.
- **S1.3.2 Pages site** — DEAS-T40 — built. The full text is one page on
  https://mindattic.github.io/Dissertation.ElenchusAtScale/. Evidence: `.github/workflows/docs.yml`.

### E2. The argument complete — DEAS-T3 — MS-44 (priority 900)
#### F2.1 Empirical test chapter — DEAS-T6 — MS-44 (990)
- **S2.1.1 Draft Chapter 7 design** — DEAS-T14. As an examiner, I want sections 7.1 to 7.3 (questions, design,
  measures) in full prose, so that the test is specified. Acceptance: given the outline, when drafted, then every
  source is a ledger source cited at its level.
- **S2.1.2 Draft Chapter 7 decisions** — DEAS-T15. Sections 7.4 to 7.6 (thresholds and decision rules, ethics,
  threats to validity) in full prose; any new source recorded in Appendix A.
#### F2.2 Conclusion — DEAS-T7 — MS-44 (980)
- **S2.2.1 Draft Chapter 8** — DEAS-T16. As an examiner, I want each research question of 1.4 answered, what a
  synthetic examiner can and cannot do stated, and future work named, so that the argument closes.
#### F2.3 Abstract and front matter — DEAS-T8 — MS-44 (970)
- **S2.3.1 Final abstract** — DEAS-T17. Given Chapters 1 to 8 are drafted, when the front matter is revised, then the
  abstract, authorship statement and abbreviations describe the finished manuscript, the draft marker is gone and the
  README word counts are current.

### E3. Every claim verified — DEAS-T4 — MS-44 (polish, priority 800)
#### F3.1 Research notes published — DEAS-T9 — MS-44 (890)
- **S3.1.1 Bring research notes over** — DEAS-T18. Given the ledger cites Gadfly `docs/research` notes, when they are
  copied into `references/research-notes`, then every README and VERIFICATION.md link resolves inside this repo.
#### F3.2 Every source verified — DEAS-T10 — MS-44 (880)
- **S3.2.1 Measurement theory sources** — DEAS-T19. Item response theory, adaptive testing, sequential analysis and
  generalizability theory sources located and related to Chapter 3, or the gap stated as a limitation (A.7).
- **S3.2.2 Close remaining ledger items** — DEAS-T20. Every A.6 to A.9 open item closed with a verified source or
  stated as a limitation.
#### F3.3 Whole-manuscript review — DEAS-T11 — MS-44 (870)
- **S3.3.1 Review pass** — DEAS-T21. One pass over logic, unsupported claims, citation form, orphan references,
  cross-references and prose, fixes applied and recorded as its own Appendix A section.

### E4. Manuscript submitted — DEAS-T5 — MS-44 (release, priority 700)
#### F4.1 Submission target — DEAS-T12 — MS-44 (790)
- **S4.1.1 Choose program and rules** — DEAS-T22 (owner decision). The owner names the degree program or venue,
  committee and formatting and submission requirements; they are recorded in AGENTS.md and RELEASE.md.
#### F4.2 Formatted submission — DEAS-T13 — MS-44 (780)
- **S4.2.1 Format and export** — DEAS-T23. Given the chosen rules, when applied to the title page, front matter,
  citation and layout settings, then `scripts\export.ps1 -Publish` produces PDF and Word copies that meet them.
- **S4.2.2 Submit manuscript** — DEAS-T24 (owner sign-off). The final export is submitted and where and when are
  recorded in the README and the ledger.

### Filed after this spec was written (MAT-T478)
Open tickets filed after the last spec pass, listed under their parent until the spec tree is rendered from the plan (M.TIX-T535).
- Under **DEAS-T3** The argument complete
  - DEAS-T42 (feature) Elenchus as conversation

## 5. Non-functional requirements
- Citations APA 7, inline; no unopened source presented as verified (DEAS-LAW-1).
- Exports are generated, never hand-edited (DEAS-LAW-3); Windows PowerShell 5.1 runs the toolkit.
- Word counts follow the Dissertation.Tools rule (body is chapters 01 to 08).
- No license file: all rights reserved, unless the owner chooses one at submission.

## 6. Interfaces and dependencies
- **Platform by concern** (`docs/ECOSYSTEM.md` §2.1): scholarly writing, Dissertation.Tools (Format and export DEAS-T23 requires its publish pipeline DT-T2); documents, MindAttic.Export; the plan, MindAttic.Tickets.: export, publish, word count, ledger conventions.
- **MindAttic.Export**: renders PDF, Word and Markdown.
- **Gadfly**: the case; cited at pinned commits only, never changed from here.
- **Dissertation.SyntheticExchangeTheory**: the sibling manuscript whose conventions this one follows.

## 7. Release sequence
1. **MS-44 Elenchus at Scale submitted manuscript** (active, last): epics DEAS-T3 (chapters), DEAS-T4 (verification
   and review, the polish) and DEAS-T5 (submission, the release). When it is reached, the product is finished.

## 8. Change log
| Date | Change to scope | Ticket |
|---|---|---|
| 2026-11-30 | Specification written from README, BIBLE, RELEASE, chapters and the ticket history; built history filed as DEAS-T26..T40 | MAT-T377 |
| 2026-11-30 | MAT-T462 single-source pass: 5 renamed, 0 buckets dissolved, 2 requires added (DEAS-T23 requires DT-T2; DEAS-T21 requires DEAS-T43), 1 platform re-point (exports through Dissertation.Tools) | MAT-T475 |
| 2026-11-30 | MAT-T478 spec drift repaired: 1 open tickets filed after the spec listed in section 4 | MAT-T478 |
