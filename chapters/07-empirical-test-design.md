# Chapter 7: The Design of an Empirical Test

*Status: outline. Planned and not yet drafted. The pilot described in the project's own plan (Gadfly repository, `docs/PILOT.md`) is the first step; this chapter designs the study that would follow it.*

## 7.1 Questions the test must answer

Agreement between the panel and blind human examiners; agreement between human examiners; reliability as a function of the number of objectives; whether students who understand the material but express it poorly can still show it; whether relayed or machine-supplied answers survive follow-up; fairness across speaker groups; and the formative effect of released results across attempts.

Four further questions come from building the system (Sections 3.5, 3.8, 5.2.3 and 6.8), each stated as a hypothesis to be tested, not a result:

- **H2 (register).** A conversational examiner, which replies freely to the student with the planned move as private guidance, increases engagement and elaboration (longer answers, more claims entered in the ledger per objective, more lines of inquiry reaching an elenctic outcome) compared with a fixed turn of quotation and one question, **and** does not increase leakage (questions found, on blind audit, to state or presuppose an expected point) or teaching. Both parts must hold for the register to be adopted on evidence; the first without the second is a reason to reject it.
- **H3 (depth and width).** At a fixed time budget, fewer objectives examined to a minimum depth yield evidence that agrees better with blind human examiners per objective than more objectives examined one question each, at a cost in the reliability of the whole examination (Section 3.7). The test estimates the trade-off; it does not assume its direction.
- **H4 (order in grading).** A grader that reads each line of inquiry in dialogue order with the examiner's moves credits responses to challenge that a grader of shuffled pairs does not, and agrees better with blind human examiners on them, without a larger position effect than the shuffled presentation shows.
- **H5 (repair).** Requests for repair are recognised as repair, not answers, at the same rate across languages and speaker groups.

## 7.2 Design

Participants, materials, conditions (including one in which participants relay answers from another source), double-blind human marking, and the calibration set.

Three further comparisons. For H2, examinations in the conversational and the fixed-turn register, assigned at random per student and recorded with each session, on the same objectives and rubrics, with the instructor's fixed opening question in both. For H3, the same material examined at two settings of objectives and minimum depth within the same time budget. For H4, the same recorded examinations graded by the panel twice, once in dialogue order and once in shuffled order with stable labels, and once by blind human examiners. Every examination records its examiner style, its panel's composition per judgment, and its configuration, so that conditions can be separated in analysis.

## 7.3 Measures

Quadratic-weighted kappa and standardized mean difference against the aggregate thresholds of Williamson et al. (2012, as cited in Casabianca et al., 2023); word error rate by speaker group; per-objective score change between attempts with and without feedback; the rate and causes of reconciliation.

Measures of the examiner's own conduct (Section 6.8): for each objective, the depth of each line of inquiry and how it ended (held; revised and held; aporia; or cut off by a cap), and the share of objectives cut off; the share of standing claims tested before an objective closed; the agreement between the move the planner chose and the move a blind rater assigns to the question actually asked; the rate of questions that a blind audit finds leaking, presupposing, teaching or carrying a verdict word, per turn and per register; answer length and ledger claims per answer, per register; the rate at which requests for repair are missed or answers are mistaken for repair, by language and speaker group, against a human labelling of a sample; student-reported engagement and anxiety, per register; and, for the grader, the difference between dialogue-order and shuffled-order grades on the same evidence. Operational measures: the number of judgments made by a panel smaller than the calibrated one, outages and failovers per examination, and the cost of each examination by service.

## 7.4 Thresholds and decision rules

The results that would show the method is fit to inform a grade, and the results that would show it is not.

For the register (H2), a margin for leakage fixed before the study: the conversational register is retained only if its audited leak rate is not worse than the fixed turn's by more than that margin and its agreement with blind human examiners is not lower; otherwise the fixed turn is the default and the conversational register is a research condition. For move fidelity, a minimum agreement between planned and asked moves below which an answer is credited only at the level of the move a rater assigns. For depth (H3), the minimum depth and the number of objectives are set from the estimated trade-off, not from the defaults. A judgment made by a smaller panel than the calibrated one is excluded from the agreement statistics and reported separately.

## 7.5 Ethics

Consent, data minimization, the treatment of integrity signals, and the regulatory position (Section 2.11).

## 7.6 Threats to validity

Sample, setting, the novelty of the format, and the reactivity of the examination itself. The novelty of a conversational examiner in particular, which may raise engagement for reasons that fade. Operational degradation during the study (a provider outage, a panel silently reduced, a stalled voice service), which changes the conditions of some examinations and must be logged per session and analysed, not averaged in. And a demonstration or offline examiner that differs from the live one, if any part of the study's materials or training is prepared on it.
