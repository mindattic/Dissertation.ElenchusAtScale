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
| DEAS-T3 | 2026-11-27 | feature | open | Chapters 7 and 8 drafted in full, and the abstract and front matter describe the finished manuscript | — |
| DEAS-T4 | 2026-11-27 | feature | open | Research notes live in this repo, Appendix A open items are closed or stated as limitations, and one whole-manuscript review pass is recorded | — |
| DEAS-T5 | 2026-11-27 | feature | open | Program or venue chosen, manuscript formatted to its rules, exported, published and submitted | — |
| DEAS-T6 | 2026-11-27 | feature | open | Chapter 7, The Design of an Empirical Test, drafted from its outline (7.1 to 7.6) | — |
| DEAS-T7 | 2026-11-27 | feature | open | Chapter 8, Conclusion, drafted from its outline (8.1 to 8.4) | — |
| DEAS-T8 | 2026-11-27 | feature | open | Abstract, authorship statement and abbreviations describe the finished manuscript; README word counts current | — |
| DEAS-T9 | 2026-11-27 | feature | open | The research notes the ledger relies on are in references/research-notes, not linked into Gadfly by paths that no longer resolve | — |
| DEAS-T10 | 2026-11-27 | feature | open | Every open item in Appendix A sections A.6 to A.9 is closed with a verified source or stated as a limitation | — |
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
