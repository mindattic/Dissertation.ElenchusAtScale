---
codex: 1
project: Dissertation.ElenchusAtScale
code: DEAS
layer: stories
status: living
updated: 2026-11-22
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# Dissertation.ElenchusAtScale — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Priority backlog
_Nothing recorded yet._

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| DEAS-T1 | 2026-11-22 | docs | closed | Start the permanent ticket log in the ticket database | — |
| DEAS-T2 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: open-ended bughunt, out of scope |
| DEAS-T3 | 2026-11-27 | feature | open | The argument is complete: the empirical test design, the conclusion, the abstract and front matter, and the elenchus as a conversation | — |
| DEAS-T4 | 2026-11-27 | feature | open | Every claim is verified to the level it is cited at, the research notes travel with the manuscript, and the whole manuscript has been reviewed | — |
| DEAS-T5 | 2026-11-27 | feature | open | The manuscript is submitted to a chosen program in its required format | — |
| DEAS-T6 | 2026-11-27 | feature | open | Chapter 7, The Design of an Empirical Test, drafted from its outline (7.1 to 7.6) | — |
| DEAS-T7 | 2026-11-27 | feature | open | Chapter 8, Conclusion, drafted from its outline (8.1 to 8.4) | — |
| DEAS-T8 | 2026-11-27 | feature | open | Abstract, authorship statement and abbreviations describe the finished manuscript; README word counts current | — |
| DEAS-T9 | 2026-11-27 | feature | open | The research notes behind every citation are kept and published with the manuscript | — |
| DEAS-T10 | 2026-11-27 | feature | open | Every open verification item is closed: each source is verified or the claim that needed it is withdrawn | — |
| DEAS-T11 | 2026-11-27 | feature | open | One review pass over the complete manuscript for logic, citations, cross-references and prose, recorded as its own ledger section | — |
| DEAS-T12 | 2026-11-27 | feature | open | The owner chooses the degree program or venue and its formatting and submission requirements | — |
| DEAS-T13 | 2026-11-27 | feature | open | Manuscript formatted to the chosen requirements, exported, published to exports/ and Pages, and submitted | — |
| DEAS-T14 | 2026-11-27 | docs | open | Draft Chapter 7 sections 7.1 to 7.3 (questions, design, measures) in full prose from the outline, citing only ledger sources at their recorded levels | — |
| DEAS-T15 | 2026-11-27 | docs | open | Draft Chapter 7 sections 7.4 to 7.6 (thresholds and decision rules, ethics, threats to validity) in full prose; record any new source in Appendix A | — |
| DEAS-T16 | 2026-11-27 | docs | open | Draft Chapter 8 (answer to each research question of 1.4, what a synthetic examiner can and cannot do, conditions not capability, future work) in full prose | — |
| DEAS-T17 | 2026-11-27 | docs | open | Revise the abstract, authorship statement and abbreviations in 00-front-matter.md for the finished Chapters 1 to 8, remove the draft marker, and update README status and word counts (Measure-Words.ps1) | — |
| DEAS-T18 | 2026-11-27 | docs | open | Copy the research notes this dissertation cites from Gadfly docs/research into references/research-notes, fix README links and VERIFICATION.md pointers, and note the move in the ledger | — |
| DEAS-T19 | 2026-11-27 | docs | open | Locate and verify item response theory, adaptive testing, sequential analysis and generalizability theory sources and relate the Chapter 3 model to them, or state the gap as a limitation (A.7) | — |
| DEAS-T20 | 2026-11-27 | docs | open | Close or state as limitations the remaining A.6 to A.9 open items: paywalled figures, abstract-only sources Chapter 2 leans on, AI Act provisions, gaze aversion, calibration expiry, reference transcript, bibliographic details | — |
| DEAS-T21 | 2026-11-27 | docs | open | Review the complete manuscript for logic, unsupported claims, citation form, orphan references, cross-references and prose; apply fixes and record the pass as a new Appendix A section | — |
| DEAS-T22 | 2026-11-27 | chore | open | Ask the owner for the degree program or venue, committee and formatting and submission requirements, and record them in AGENTS.md and docs/RELEASE.md | — |
| DEAS-T23 | 2026-11-27 | docs | open | Apply the chosen formatting requirements (title page, front matter, citation and layout rules in export.json and the chapters), run scripts\export.ps1 -Publish, and check the PDF and Word copies | — |
| DEAS-T24 | 2026-11-27 | chore | open | Submit the final export through the chosen program or venue and record where and when in README and the ledger (owner sign-off) | — |
| DEAS-T25 | 2026-11-27 | feature | wont-do | MS-44 check #1 (exists) fails: Final export published | portfolio reset: covered by the milestone's own tasks; the check passes when they are done (steward does not re-propose a declined check ticket) |
| DEAS-T26 | 2026-11-30 | docs | closed | The argument of the dissertation is drafted: front matter, Chapters 1 to 6, references and the verification ledger, exported and published | built: 3244fc1 extracted from Gadfly, chapters/ |
| DEAS-T27 | 2026-11-30 | docs | closed | Chapters 1 to 6 drafted in full prose with APA citations at their ledger levels | built: 3244fc1 extracted from Gadfly, chapters/ |
| DEAS-T28 | 2026-11-30 | docs | closed | Chapter 1 states the problem, the five conditions and the research questions (1.4) | built: chapters/01-introduction.md |
| DEAS-T29 | 2026-11-30 | docs | closed | Chapter 2 reviews the six literatures against the verification ledger | built: chapters/02-literature.md |
| DEAS-T30 | 2026-11-30 | docs | closed | Chapter 3 gives a formal model of evidence-gathering by questioning | built: chapters/03-formal-model.md |
| DEAS-T31 | 2026-11-30 | docs | closed | Chapter 4 describes the Gadfly method as of commits e691015 and 5643444 | built: chapters/04-gadfly-method.md |
| DEAS-T32 | 2026-11-30 | docs | closed | Chapter 5 examines validity, fairness and integrity against the five conditions | built: chapters/05-validity-fairness-integrity.md |
| DEAS-T33 | 2026-11-30 | docs | closed | Chapter 6 states limitations and answers objections | built: chapters/06-limitations.md |
| DEAS-T34 | 2026-11-30 | docs | closed | Every citation has a reference entry and a recorded verification level | built: 3244fc1 extracted from Gadfly, chapters/ |
| DEAS-T35 | 2026-11-30 | docs | closed | The reference list holds the 83 cited works in APA 7 | built: chapters/80-references.md |
| DEAS-T36 | 2026-11-30 | docs | closed | Appendix A records each source verification level and every correction | built: chapters/90-appendix-verification-ledger.md, references/VERIFICATION.md |
| DEAS-T37 | 2026-11-30 | docs | closed | Front matter with a draft abstract, authorship statement and abbreviations | built: chapters/00-front-matter.md |
| DEAS-T38 | 2026-11-30 | docs | closed | The manuscript exports through Dissertation.Tools and publishes to GitHub Pages | built: 9d583ad, d55ce65 |
| DEAS-T39 | 2026-11-30 | docs | closed | scripts\export.ps1 exports PDF, Word and Markdown through MindAttic.Export, configured by export.json | built: 9d583ad, d55ce65, scripts/export.ps1 |
| DEAS-T40 | 2026-11-30 | docs | closed | The full text is published as one page on GitHub Pages | built: .github/workflows/docs.yml, docs/elenchus-at-scale.md |
| DEAS-T41 | 2026-11-30 | docs | closed | Export the current manuscript (V1, 49,719 words) to exports/ as PDF, Word and Markdown so the owner can read it; owner request 2026-11-30 (MAT-T462) | c60598a |
| DEAS-T42 | 2026-11-30 | docs | open | Revise the formal model and method so the examiner holds a Socratic conversation: turn = acknowledgement + challenge, threads on one claim, stated premises for constructed contradictions, student-initiated questions, reflection allowed, warm tone, spoken bridges | — |
| DEAS-T43 | 2026-11-30 | docs | open | Chapters 03 and 04 rewritten for threads, acknowledgement, stated premises (Prop. 3.2), student questions (reverses correction 43), reflection vs Nisbett-Wilson, tone, spoken Close; short additions to 02 and 06; ledger corrections; rebuild the compiled manuscript | — |
| DEAS-T44 | 2026-12-01 | docs | closed | The paper gets a memorable title line, a descriptive subtitle and coined terms that invite reading, as Vision Down, Build Up does | 91e40fe |
| DEAS-T45 | 2026-12-01 | docs | open | Chapter 5: add 5.2.3 documenting the 1 Dec 2026 depth/Premise-move batch (GAD-T958/T959/T971/T1003/T1004/T1006/T1007/T1011/T1013) | — |
| DEAS-T46 | 2026-12-01 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| DEAS-T47 | 2026-12-01 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| DEAS-T48 | 2026-12-04 | chore | closed | Retire the Dissertations umbrella repo: carry over docs/elenchus-at-scale.md and the Elenchus at Scale exports (docx, md, pdf), the only files that existed only there | ffffe45 |
| DEAS-T49 | 2026-12-09 | docs | closed | Dissertation absorbs the design lessons from building and auditing Gadfly: elenctic endings and minimum depth, standing-claims memory, repair as fairness, conversational register as hypothesis H2, dialogue-order grading as H4, failure honesty and operational validity threats; contradictions in 3.2, 3.5, 3.8, 4.3, 5.4.2 and M4 reconciled | 08964f9 |
| DEAS-T50 | 2026-12-11 | chore | closed | Export under the repo name (ELENCHUS-AT-SCALE / elenchus-at-scale.md), not the manuscript's brochure title (SOCRATIC-ORAL-ASSESSMENT) | staged |
| DEAS-T51 | 2026-12-11 | docs | closed | Bring the manuscript to the owner's writing standard of record (Dissertation.Tools DT-T30): pure academia with no tooling or project narrative in the text; factual, not dry, interest allowed where the evidence earns it; evidence for and against at equal weight; no conclusion the cited research does not support (otherwise state it as a hypothesis); full APA 7 citations with locators and confirmed DOIs only; commit export.json's outputDirectory change to exports/bundles and re-export with -Publish so exports live in the repo, not ePub | 50541fa |
| DEAS-T52 | 2026-12-11 | chore | open | Nightly growth (owner 2026-12-11): a scheduled 03:00 session researches the shared Dissertation.Tools SCRATCHPAD leads, adds verified findings, and grows this manuscript under the DT-T30 writing standard, re-exporting with -Publish so older versions stay in exports/bundles/Archives; standing ticket for those commits | — |
| DEAS-T53 | 2026-12-11 | chore | closed | Commit export.json's outputDirectory to exports/bundles and re-export so archived versions live in the repo, not the shared ePub cache | staged |
| DEAS-T54 | 2026-12-11 | docs | closed | Owner confirms the Section 7.5 study-ethics choices as written (study examinations count toward no grade; integrity signals hidden from graders during study grading); close the ledger's open item | 437fa0b |
