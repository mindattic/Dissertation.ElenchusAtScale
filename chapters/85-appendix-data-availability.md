# Appendix A: Data Availability

The argument of Chapters 1 to 8 describes Gadfly, the case system, by what it does. This appendix gives the identifiers a reader needs to check those descriptions against the system itself: the recorded versions of its source code, the place in the code where each behaviour can be found, the change records under which changes were made, and the documents and research notes the text draws on. Nothing here is part of the argument.

## A.1 Sources

- **Source code.** Gadfly's repository, https://github.com/mindattic/Gadfly. Paths below are relative to its root; a name such as `QuestionPlanner.FollowUp` is a method or type within the file listed in the same row.
- **Recorded versions.** Chapter 4 describes commit `e691015` on the main line (21 November 2026). Chapter 5 describes commit `5643444` (21 November 2026), which includes the bug-fix batch `d78d879` and change records GAD-T259 and GAD-T261 to GAD-T273; GAD-T258 and GAD-T260 were held. Section 5.2.3 describes changes committed by 9 December 2026, the last at `393d49c`. The removal of the transcript read-back for spoken answers (Appendix B, item 43) is commit `be6a6ff` under GAD-T405, completed by GAD-T407.
- **Change records.** Identifiers of the form GAD-T*nnn* are entries in Gadfly's issue tracker; the sixteen proposed changes of Chapter 4 are GAD-T258 to GAD-T273.
- **Documents.** The evidence-to-design review is `docs/EVIDENCE_MAP.md` (owner decisions (a), (b) and (c), and its numbered mechanics); the pilot protocol is `docs/PILOT.md`.
- **Research notes.** The notes behind Chapter 2 are `docs/research/01-elenchus-clinical-interview.md` to `docs/research/06-integrity-proctoring-gaze-voice.md` in Gadfly's repository, with their ledger `docs/research/references/VERIFICATION.md`; the research pass that produced them is GAD-T254. Notes added for this manuscript alone are in its own `references/research-notes/` (numbered from `07-`), and the library list of works still to obtain is `references/UNRETRIEVED.md`.

## A.2 Chapter 4 (commit `e691015`)

| Section | Behaviour described | Where to check |
|---|---|---|
| 4.2 | Concept-map extraction | `Gadfly.Sources/ConceptMapBuilder.cs`; concept-map prompt in `Gadfly/Engine/ExamPrompts.cs` |
| 4.2 | Rubric generation | `Gadfly.Sources/RubricBuilder.cs` |
| 4.2 | Hybrid retrieval of passages | `Gadfly.Sources/GroundingRetriever.cs` |
| 4.2 | Objectives and dimensions | `Gadfly/Engine/Objectives.cs` |
| 4.3.1 | Session policy; corroboration minimum | `Gadfly/Engine/SessionPolicy.cs` (`MinCorroboratingAnswers`) |
| 4.3.1 | Planner; reservation of capacity | `Gadfly/Engine/QuestionPlanner.cs` |
| 4.3.3 | Move definitions; levels and dimensions | `Gadfly/Engine/Moves.cs`; `MoveProfiles` in `Gadfly/Engine/Objectives.cs` |
| 4.3.3, 4.10 | Order of follow-up rules; practice help rule (rule 3) | `QuestionPlanner.FollowUp` |
| 4.3.4 | Trusted providers | `Gadfly/Socrates/LegionTierResolver.cs` |
| 4.3.4 | Question drafting; question prompt; leak guard | `Gadfly/Engine/QuestionGenerator.cs`; `ExamPrompts.Question`; `ExamPrompts.QuestionGuard` |
| 4.3.4 | Contamination rule | `ObjectiveAssessor.IsContaminated` |
| 4.3.5 | Delivery cues | `Gadfly/Engine/AnswerDelivery.cs` |
| 4.4 | Claim extraction and ledger | `Gadfly/Engine/ClaimLedger.cs`; claims prompt in `Gadfly/Engine/ExamPrompts.cs` |
| 4.5 | Sufficiency rules; level 0; running mastery estimate | `Gadfly/Engine/ObjectiveAssessor.cs` (`ObjectiveAssessor.Climb`); `Gadfly/Assessment/AssessmentRules.cs`; `Gadfly/Engine/MasteryModel.cs` |
| 4.6.1 | Per-answer panel judge | `Gadfly.Sources/PanelAnswerJudge.cs`; `ExamPrompts.Judge` |
| 4.6.2 | Objective grader | `Gadfly.Sources/Grading/AiObjectiveGrader.cs` |
| 4.7 | Silence setting; response verifier; verification states | `Gadfly.Server/Voice/VoiceSettings.cs`; `Gadfly.Sources/Verification/ResponseVerifier.cs`; `VerificationMachine` in `Gadfly/Assessment/AssessmentRules.cs` |
| 4.8.1 | Recitation check | `Gadfly/Engine/RecitationCheck.cs` |
| 4.8.2 | Gaze analysis on the device; episode handling; reviewer explanations; review page | `Gadfly.Server/wwwroot/js/examiner-gaze.js`; `Gadfly.Server/Integrity/WebcamIntegrityRecorder.cs`; `Gadfly.Server/Review/IntegrityExplanations.cs`; `Gadfly.Server/Review/ReviewService.cs` |
| 4.8.3 | Voice strain | `Gadfly.Server/Voice/VoiceStrain.cs` |
| 4.9 | Grade statuses; grading policy; policy snapshot; blind grading; permissions | `GradeStatusMachine` in `Gadfly/Assessment/AssessmentRules.cs`; `Gadfly/Assessment/CombinedScoring.cs`; `Gadfly.Server/Grading/GradingCore.cs`; `Gadfly.Server/Grading/BlindGrading.cs` (`GradingService.AiVisible`); `Gadfly/Assessment/Permissions.cs` |
| 4.10 | Modes; assisted-evidence switch | `AssessmentMode` in `Gadfly/Assessment/AssessmentRules.cs`; `AllowAssistedEvidence` |

Proposed changes named in Chapter 4 and Table 4.11, by change record: probing driven by content (GAD-T258); voice strain relabelled and relocated (GAD-T259); typed-answer accommodation (GAD-T260); gaze-fade grace period, accommodation and rates by group (GAD-T261); audit copy when scores are cleared (GAD-T262); clock pause (GAD-T263); adaptive silence (GAD-T264); error rate by group (GAD-T265); presupposition guard and separate scoring of a contradiction's resolution (GAD-T266); probe counts and minimum objectives (GAD-T267); transfer only from Apply (GAD-T268); grader bias controls (GAD-T269); calibration and reconciliation thresholds (GAD-T270); fixed help ladder (GAD-T271); read-out false-flag measurement (GAD-T272); per-objective feedback (GAD-T273).

## A.3 Chapter 5 (commit `5643444` and later)

| Section | Behaviour described | Where to check |
|---|---|---|
| 5.2.1 | Corrections in the bug-fix batch (pending contradiction, counting of confrontations, Synthesize no longer reopening, hesitation and clock fixes) | `d78d879`, GAD-T275; `Gadfly/Engine/ObjectiveAssessor.cs`; `QuestionPlanner.FollowUp`; `Gadfly/Engine/AnswerDelivery.cs` |
| 5.2.1 | Contradiction settled by the coherence of its resolution; presupposition test | GAD-T266; `ObjectiveAssessor.ResolutionScore`; exam prompt set version 6 |
| 5.2.1 | Transfer only from Apply; context labels | GAD-T268; `Gadfly/Engine/TransferLabels.cs` |
| 5.2.1 | Probe counts; minimum objectives for summative scores | GAD-T267; `MinSummativeObjectives` in `Gadfly/Engine/Objectives.cs` |
| 5.2.1, 5.3.2 | Grading-prompt bias controls; paraphrase probe | GAD-T269; `Gadfly.Sources/Grading/AiObjectiveGrader.cs`; `PanelBiasCheck.cs` |
| 5.2.1, 5.4.1, 5.8.3 | Panel calibration gate; reconciliation triggers | GAD-T270; `Gadfly/Assessment/PanelCalibration.cs`; `Gadfly/Assessment/ReconciliationTriggers.cs` |
| 5.2.1, 5.3.1 | Unsure words; word error rate by group | GAD-T265; `Gadfly.Server/Analytics/SpeechRecognitionAudit.cs` |
| 5.2.1, 5.3.4, 6.4 | Clock pause; adaptive end-of-answer silence | GAD-T263; GAD-T264 |
| 5.2.1, 5.6.1, 5.7.3 | Gaze grace period, accommodation, rates by group | GAD-T261; `Gadfly.Server/Analytics/GazeFlagRates.cs` |
| 5.2.1, 5.5 | Read-out suppression and false-flag count | GAD-T272 |
| 5.2.1, 5.7.2, 5.8.2 | No voice measurements in the EU by default; timing cues still steer | GAD-T259; `AnswerDelivery.Read` |
| 5.2.1 | Fixed hint ladder | GAD-T271 |
| 5.2.1, 5.7.4, 5.9 | Audit copy when scores are cleared | GAD-T262 |
| 5.2.1, 5.9, 6.5 | Per-objective feedback | GAD-T273 |
| 5.2.2, 5.6.1, 5.6.2 | Text-style estimate; event at 0.7; hidden until the blind score; rate count | `Gadfly.Sources/TextStyleAssessor.cs`; `Gadfly.Server/Sessions/SessionOrchestrator.cs`; GAD-T284; GAD-T285; command `gadfly textstyle-rate`; `docs/EVIDENCE_MAP.md`, mechanic 9 |
| 5.2.3 | December changes; conversational register | last at `393d49c`; `Gadfly/Engine/ExaminerTurnStyle.cs`; `Gadfly/Engine/QuestionGenerator.cs` |
| 5.6.2 | Research note recommending integrity context after the score | `docs/research/06-integrity-proctoring-gaze-voice.md` |
| 6.1, 7 | Pilot planned for the system | `docs/PILOT.md` |
