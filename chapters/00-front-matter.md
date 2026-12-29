# Abstract

*Draft, 29 December 2026. Chapters 7 and 8 are early drafts.*

Capable language models have broken the assumption on which the written examination rested: that the words submitted were produced by the person whose name is on them. Watching students more closely is a weak remedy, because proctoring, gaze tracking, voice analysis and detectors of machine-written text either cannot identify an individual who cheated or misfire on identifiable groups of students. The older remedy is to change the assessment: to question the student aloud and follow up on what they say. Oral examination resists outsourced answers but does not scale. This dissertation asks whether a synthetic examiner, a system of language models that questions a student aloud in the Socratic manner, writes each follow-up from the student's own previous answer and judges the answers against the instructor's material, can conduct such examinations at scale, and under what conditions the evidence it gathers is fit to inform a grade. Using Gadfly, a working system, as its case, it argues that a Socratic examination is a procedure for gathering evidence about understanding, and that the soundness of that evidence depends less on the capability of the examiner's models than on conditions that the literature makes explicit: wide sampling of objectives; scoring anchored to fixed rubrics rather than to the path the conversation took; controls for anxiety, accent, disfluency and transcription error; a panel of judges from different model families combined with blind human grading and reconciliation; and integrity signals kept as context, never as verdicts. The dissertation reviews six literatures against a recorded verification ledger, states a formal model of examination as sequential evidence-gathering by questioning, states the method as requirements an implementation can be checked against, records the failure modes that building and reviewing the reference implementation exposed (among them examinations that end as questionnaires, an examiner without memory of the student's claims, and outages recorded as scores), and designs the empirical test that would show whether a system meets the requirements. It reports no empirical evaluation. It records that examinations conducted and graded by language models have begun to be reported, but that no study found validates their grades against blind human examiners.

**Keywords:** Socratic method; elenchus; oral assessment; viva; large language models; LLM-as-a-judge; automated scoring; dynamic assessment; retrieval practice; academic integrity; remote proctoring; speech recognition fairness; AI Act

# Statement on Authorship and Method

This dissertation, *Elenchus at Scale* (subtitled *Socratic Oral Assessment by Synthetic Examiners: A Design Framework and Test Plan for Fair, Scalable Oral Examination*), was written by its author with the assistance of large language models, which drafted text and prepared research notes under the verification rule below. The thesis, the decision to pursue it, and the final judgment on every claim belong to the author. This statement is the dissertation's only account of how it was written; Section 1.7 describes the research method.

The verification rule is that no source is cited as checked unless it was. Every work in the reference list is recorded in Appendix B at the level at which it was read: full text read, abstract or publisher page read, or record located. Claims attributed to works read only at the abstract level are confined to what the abstract establishes. Primary works that were located but not opened are cited only through a secondary source that was read, in the form "as cited in", and Appendix B lists them. Quotations appear only where the exact text was seen. The verification also found claims, in popular retellings of the literature and in the case system's own documentation, that were wrong or overstated; Appendix B, Section B.4, lists them.

# Abbreviations and Terms

| Term | Meaning |
|---|---|
| Anchoring | Scoring tied to the objective and its fixed rubric, not to the path the conversation took; the condition under which adaptive questioning and comparable scores are compatible (Sections 1.3 and 1.5) |
| Fitness Conditions | The five conditions under which a synthetic examiner's evidence is fit to inform a grade: wide sampling of objectives; anchoring; controls for anxiety, accent, disfluency and transcription error; blind reconcile; and integrity signals kept as context, never as verdicts (Section 1.3) |
| Blind reconcile | Human grading done blind to the machine's judgment, combined by a weight fixed in advance, with large disagreements reconciled on the evidence by a reviewer independent of both judgments rather than settled by override (requirement M13, Section 3.8) |
| Conversational repair | A student's request to hear a question again, have it reworded or slowed down, have one of the examiner's terms defined, or have a moment to think; never an answer, never scored and never counted against the question budget (requirement M4, Section 3.2) |
| Cutoff | The ending of an objective by a question cap or the session's limit rather than by an elenctic outcome; recorded distinctly so that a report can tell the two apart (requirement M9, Section 3.5) |
| Elenctic outcome | One of the three ways a line of inquiry closes: the position was tested and held; it was revised after a contradiction or counterexample and the revision held; or the student reached aporia, a second "I don't know" after one return to their last standing claim (Section 3.5) |
| Line of inquiry | The sequence of questions that follows one of the student's claims on an objective, from the claim to its test and the student's response to the test (Section 3.5) |
| Standing claim | A claim in the ledger that the student asserted as their own and has not withdrawn; the material an elenchus examines (requirement M16, Section 3.4) |

| Abbreviation | Meaning |
|---|---|
| AES | Automated essay scoring |
| AI | Artificial intelligence |
| ASR | Automatic speech recognition |
| DA | Dynamic assessment |
| LLM | Large language model |
| LPAD | Learning Potential Assessment Device |
| QWK | Quadratic-weighted kappa |
| SMD | Standardized mean difference |
| SOLO | Structure of the Observed Learning Outcome |
| ZPD | Zone of proximal development |
