# Research note 11: Language models conducting and grading oral examinations

Prepared 29 December 2026. Used in the abstract and in Sections 1.3, 1.6, 2.9.5, 2.11, 2.12, 5.3.4, 5.5, 5.8.4, 6.2,
6.6, 6.9 and 7.1. The question was whether the manuscript's central statement, that no study tests language models
grading spoken examination answers, still holds. It does not hold as worded. A second question, the application date of
the European Union's high-risk rules, came from the shared scratch pad, which records that the Artificial Intelligence
Act was amended in 2026.

Verification levels follow Appendix B. The pages were read through a fetch tool that returned text by section, with
quotations limited to about 125 characters, so the content below is paraphrase except where quoted. PDF copies could
not be converted to text; the arXiv papers were read in arXiv's HTML and are cited by section and table. Checks made on
29 December 2026.

## A. Examinations conducted or graded by language models

### IpeirotisRizakos2026
- Ipeirotis, P., & Rizakos, K. (2026). Scalable and personalized oral assessments using voice AI. *Communications of
  the ACM, 69*(11), 42–51. https://doi.org/10.1145/3831714
- Verification: Full text read [author's version, arXiv:2603.18221v3, 26 July 2026: Sections 1 to 6 and the opening of
  Section 7; the rest of Section 7, Sections 8 and 9 and most of the appendices not read]. The journal's own version
  was not opened. DOI confirmed in Crossref (title, authors, volume, issue, pages); DataCite records the arXiv paper as
  a version of it.
- Content: A field report on one undergraduate course at one university, 36 students in Fall 2025 and 37 in Spring 2026
  (Section 3, Table 1). A voice agent examined each student on a project and a case, for 22 and 30 minutes on average.
  Three models from different providers scored five dimensions from the transcript, read each other's scores, and
  revised them (Section 2.2).
  - Agreement among the models: Krippendorff's alpha, pooled over dimensions, rose from 0.52 to 0.86 (Fall) and 0.65 to
    0.90 (Spring) after they read each other's scores (Section 3.2).
  - Against people: the instructor and a teaching assistant graded all 36 Fall examinations. The instructor's grades
    matched the most lenient model, and the instructor then conceded most of the stricter scores. "This comparison was
    informal, not a controlled validation study" (Section 3.3). No machine-human statistic is given.
  - The authors: agreement "establishes reliability (consistency among AI raters), not validity" (Section 6.2). They
    did neither blinded expert re-grading nor a subgroup fairness analysis (Section 6.2).
  - Conduct: turns that stacked several questions, against the prompt, fell from 31.2% (191 of 612) to 10.9% (122 of
    1,115). A 5-second silence limit cut in on thinking students; at 15 seconds "the interruptions persisted"; 30 is
    the planned default (Section 4). Told to pick a case at random, the agent chose one case in 6 of 7 examinations.
  - Survey (30 of 36 and 32 of 37 responding): more stressful than a written examination, 83% and 63%; a fair
    evaluator, 33% and 56%; tested understanding, 70% and 66% (Section 5).
  - Integrity: no data on relayed answers. A second system feeding answers by headset "is not fully preventable"
    (Section 6.3).
  - Cost of grading: about $0.29 (billed) and $0.96 (estimated) per examination, beside a voice subscription
    (Section 3.1).
  - Speech recognition was not benchmarked by word error rate (Section 6.4).
- Use: Section 2.9.5 and the statements that rest on it. The closest study found to the case system.

### Shakur2024
- Shakur, A. H., Holcomb, M. J., Hein, D., Kang, S., Dalton, T. O., Campbell, K. K., Scott, D. J., & Jamieson, A. R.
  (2024). *Large language models for medical OSCE assessment: A novel approach to transcript analysis*
  (arXiv:2410.12858) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2410.12858
- Verification: Full text read [arXiv HTML, version 1: Sections 1 to 5 and Tables 1 to 11]. DOI confirmed in DataCite.
- Content: 2,027 recorded clinical examinations with simulated patients, 2019 to 2022, transcribed by a recognizer with
  no human correction (Section 2.1). Models scored one rubric item, whether the student summarized the history, on a
  three-level scale. The best model's kappa against the human grade was 0.88 on the examinations after 2020 (Table 4).
  By year it was 0.42, 0.56, 0.87 and 0.88 (Table 3). The authors attribute the change to human grading practice, by
  inference (Sections 3.1 and 4.1). No human-human agreement and no analysis by speaker group is given. Recognition
  errors included invented text during silence; the claim that they mattered little is not measured (Section 4.2).
- Use: Section 2.9.5. Evidence that transcribed speech can be scored on a narrow item, and that the figure depends on
  the human reference. The students were not being questioned by an examiner. The 0.88 must not be quoted alone: the
  subset was chosen after the yearly results were seen.

### ChallenZilles2026
- Challen, G., & Zilles, C. (2026). *Scalable conversational assessment: Chat-based exams with a two-agent LLM pipeline*
  (arXiv:2611.17220) [Preprint]. arXiv. https://arxiv.org/abs/2611.17220
- Verification: Full text read [arXiv HTML, version 1: abstract to the opening of Section 6; the remainder, including
  the limitations section, seen only in summary and not used]. Its DOI was not checked, so none is given. The arXiv record says the version was submitted to a conference and not accepted.
- Content: Typed, not spoken. One course, N = 11. A hidden evaluator tells the interviewer when to follow up. On 40
  grades, a judge from a different model family matched the deployed grade exactly in 35% and within one level in 80%.
  On ten cases the two authors agreed with each other exactly on 6 and within one level on 9 (Section 5.1). The deployed
  evaluator appeared too lenient, because it did not discount enough what detailed follow-ups had drawn out.
- Use: Section 2.9.5. The error it reports is the one requirement M3 is meant to prevent.

### Bauer2026
- Bauer, J., Shingjergji, K., & Härmä, A. (2026). ACA-Bot: Evaluating pedagogical dialogue generation in a spoken
  LLM-based oral examiner. In *Proceedings of the 19th International Natural Language Generation Conference: Long
  Papers* (pp. 1290–1315). Association for Computational Linguistics. https://aclanthology.org/2026.inlg-long.73/
- Verification: Abstract read [ACL Anthology page]. No DOI is given there and none was found in Crossref.
- Content: A spoken examiner for introductory statistics. It was less consistent on diagnostic and adaptive questioning
  and sometimes moved on "before students had fully demonstrated their understanding"; interruptions and recognition
  errors affected the interaction. Sample size and any agreement with human graders are not in the abstract.
- Use: Section 2.9.5.

## B. Application date of the high-risk rules

### Cuatrecasas2026
- Cuatrecasas. (2026, July 24). *Digital Omnibus on AI has been published*.
  https://www.cuatrecasas.com/en/global/intellectual-property/art/digital-omnibus-ai-has-been-published
- Verification: Publisher page read. A law firm's commentary, not a legal text.
- Content: Regulation (EU) 2026/1744 of 8 July 2026 amends the Act and was published on 24 July 2026. The rules for the
  high-risk uses listed in Annex III now apply from 2 December 2027, a fixed date.
- Corroboration, not cited: https://artificialintelligenceact.eu/article/113/ shows the same date in the amended
  Article 113, and a second law firm's page gives it too. The unofficial text shows no amendment marker on Article
  5(1)(f). The Commission's service desk shows none on Article 14. EUR-Lex returned an empty page, so the amending
  regulation itself was not read. Whether Annex III, point 3, was changed could not be settled.
- Use: Sections 2.11 and 5.8.4.

## Searched and not used

- Al-Mehaisen et al. (2026), *Advances in Medical Education and Practice, 17*,
  https://doi.org/10.2147/AMEP.S636895, reports an ICC of 0.18 between models and human examiners. A search summary
  presents it as agreement on oral examinations. The article says otherwise: the models "evaluated the examination
  content and design rather than student performance". It is not evidence about grading and must not be cited as such.
- A preprint of October 2026 on AI oral assessment (https://www.preprints.org/manuscript/202610.1768/v1) returned a
  protection page and was not read.

## Corrections to the draft

- "No study of the central practice" is no longer true as worded. Correction 67 replaces it: such examinations have
  been run and graded by language models, but no study found validates the grades against blind human examiners,
  reports results by speaker group, or tests relayed answers.
- The Act's high-risk rules for Annex III uses no longer apply from 2 August 2026. Correction 68.

## Synthesis notes

- The studies agree that running the examination is feasible. None shows that its grades are right.
- Agreement among models that have read each other's scores is not independent agreement. It is the correlation that
  Section 3.8 describes for a human shown the panel's verdict (this note's inference).
- Prompted rules were broken often (stacked questions, a "random" choice, paraphrased repeats). This supports enforcing
  the examiner's rules in code; it does not show that code enforcement works.
- The silence finding is counter-evidence to a design value here: the case system's ceiling is 12 seconds, and
  interruptions persisted at 15.
