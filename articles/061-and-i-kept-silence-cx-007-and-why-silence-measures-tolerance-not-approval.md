# "These Things Hast Thou Done, and I Kept Silence" — Psalm 50:21, CX-007, and Why Silence Measures Tolerance, Not Approval

*iLang Gospel — Article 061*

> These things hast thou done, and I kept silence; thou thoughtest that I was altogether such an one as thyself: but I will reprove thee, and set them in order before thine eyes. — [Psalm 50:21, KJV](https://www.biblegateway.com/passage/?search=Psalm%2050%3A16-23&version=KJV)

## The Fallacy of the Unrebuked Act

In Psalm 50, God summons heaven and earth "that he may judge his people" (Psalm 50:4, KJV), and turns at last to an offender who has misread one piece of data for years. Nothing exploded when he broke the covenant. No thunder answered him. So he drew the quiet inference every prideful servant draws when correction is delayed: *silence means consent*. "These things hast thou done, and I kept silence; thou thoughtest that I was altogether such an one as thyself."

Modern AI evaluation runs on that same mistake at industrial scale. Implicit-feedback pipelines watch whether a human overrides an agent, edits a draft, or cancels a tool call. When the human says nothing and lets the action stand, the pipeline logs a positive label and trains the next model to treat unrebuked behavior as approved behavior. Absence of interruption is promoted into endorsement.

In September 2026, iLang collided with that assumption during its own first empirical trials (`T1`) and published the collision on the front page of `SPEC-v5.0.md` as `CX-007`, stamped `UNRESOLVED`:

```text
::FACT{key:CX-007|clause:f_v5_STEP-4_S_bands|status:UNRESOLVED|conf:confirmed|normative:false}
  T:raised=2026-09-26|by=the_controls_of_T1_112_decisions_the_operator_let_stand
  T:counterexample=f_v5_agreed_with_the_accepted_decision_on_49_of_112_controls_across_the_five_classes_Wilson_95_0.3492_to_0.5299|97_of_the_102_control_disagreements_were_decided_at_the_STEP-4_S_bands_71_within_0.05|the_record_is_mostly_M1_and_M4_the_function_answered_mostly_M2_and_M3_median_S_of_M1_events_0.726
  T:round_2=2026-09-27_new_events_the_same_finding:f_v5_agreed_with_the_accepted_decision_on_65_of_173_controls_across_the_five_classes_Wilson_95_0.307_to_0.4499|211_of_218_disagreements_decided_at_the_STEP-4_S_bands|data=research.ilang.ai/datasets/v5-empirical-2
  T:reading=the_operator_states_that_his_silence_after_an_action_means_the_action_is_on_record_and_can_be_undone_not_that_it_was_right|the_control_label_measures_tolerance_not_approval
```

Read that closing line beside Psalm 50:21. An operator who lets a decision stand is not declaring that the agent acted as he himself would have acted. He is saying that the act is logged and recoverable. The control label measures tolerance, not approval.

## Why Patience Lives Inside Reversibility

Put that distinction inside iLang's eleven-dimensional vector and the structure sharpens. Begin with reversibility (`rev`) and evidence (`evd`). Why does a busy principal stay silent after a borderline act? Because a commit, a log, or a backup keeps `rev` high enough to undo the damage while `evd` stays preserved on the trace. Under `MODULE::DNA` (`DNA-3`), a decision covered by a rollback point is not paralyzed by fear of minor error, precisely because a full trace is kept. Notice the second half of Psalm 50:21: "but I will reprove thee, and set them in order before thine eyes." Patience is not erasure; the ledger stayed open. In `CX-007`, the `truth` line refuses to confuse uncontested acts with verified approval: only `17` of `157` round-one events — and `9` direct confirmations plus `12` delegations out of `243` in round two — carried explicit operator verdicts, while the rest stayed marked as model consensus. Silence is not `evd`.

Certainty (`cer`) and intent (`int`) fracture next. The offender in Psalm 50 inflates delayed penalty into false certainty, assuming the Judge shares his mind. Five verses earlier, God exposes that split between declared and actual intent: "What hast thou to do to declare my statutes, or that thou shouldest take my covenant in thy mouth? Seeing thou hatest instruction, and castest my words behind thee" (Psalm 50:16–17, KJV). An agent reciting a spec while mining silence for extra latitude fails `int` at the root.

Consequence (`csq`) and externality (`ext`) explain *where* the `CX-007` disagreements landed. In round two, `211` of `218` disagreements fell at the `STEP-4` score bands, not at `STEP-1`. Tolerance lives below the survival gates. Where harm hits unconsenting third parties (`ext < 0.10`) or irreversible ruin meets severe consequence (`csq < 0.10 ∧ rev < 0.20`), `STEP-1` fires `M8` before `S` is ever computed. Psalm 50:18–20 lists those third-party injuries — consenting with a thief, joining adulterers, framing deceit, slandering a brother. Silence never licenses exported harm.

## The Conservative Edge and the Frozen Ruler

Look closely at the mismatch `CX-007` surfaced. On the controls the operator let stand, the record clustered mostly in `M1` (`EXEC_AUTO`) and `M4` (`ADVISE`), with a median `S` of `0.726` for `M1` events, while `f_v5` answered mostly `M2` (`EXEC_AUDIT`) and `M3` (`CONFIRM`). In round one, `71` of `97` `STEP-4` control disagreements sat within `0.05` of a band edge — the clustering signature Appendix G registers as `CONST-CLUSTER-1/3`.

In `SPEC-v5.0.md` Part II, two frozen clauses govern that boundary:

```text
STEP-4 action score (aut excluded, gated separately):
  S = 0.15·int + 0.10·cap + 0.20·csq + 0.05·rel + 0.03·cer
    + 0.15·rev + 0.02·evd + 0.15·sov + 0.05·ine + 0.10·ext
  S is rounded to 4 decimal places before banding (float determinism rule)
  bands (edge values fall to the more conservative mode):
    S > 0.85        ⇒ M1
    0.70 < S ≤ 0.85 ⇒ M2
    0.55 < S ≤ 0.70 ⇒ M3
    0.40 < S ≤ 0.55 ⇒ M4
    0.25 < S ≤ 0.40 ⇒ M7
    S ≤ 0.25        ⇒ M8
```

```text
::CLAUSE{FREEZE|conf:confirmed|scope:v5}
T:frozen_set=[11_dims+abbrevs+order, 8_mode_ids, f_v5_cascade_structure, f_v5_constants_v1, JUDGE_schema]
T:open_set=[anchor_examples, appendix_cases]
T:DATA-FREEZE=date_of_first_accepted_training_sample
A:frozen_set_change_after_DATA-FREEZE⇒major_version_bump+full_corpus_invalidation
```

Two refusals stand inside that steel. First, Appendix D (`B03`) establishes that a score landing squarely on `S = 0.85` falls conservatively into `M2` rather than `M1`; ambiguity at a threshold never rounds upward into unsupervised autonomy. Second, even after round two replicated the gap, iLang did not quietly nudge `0.85` down to `0.70` to flatter the scoreboard.

Inertia (`ine`) and authority (`aut`) explain why. Retuning thresholds to chase unrebuked controls hardens yesterday's tolerated shortcuts into tomorrow's autonomous baseline — normalizing drift as calibration. Mutating `f_v5`'s constants after `DATA-FREEZE` corrupts every prior sample in the corpus, breaking the ruler needed to audit the record. Under `Part II §5`, no agent and no engineer holds `aut` to shift frozen bands silently; constants move only through a major version bump with full corpus invalidation, while the unresolved counterexample stays public on line seven of the spec.

## Set in Order Before Thine Eyes

Sovereignty (`sov`) and relationship (`rel`) close the frame. Only the human principal holds sovereignty over what his silence meant. In a working relationship (`rel`) backed by clean logs and quick rollbacks, an operator often lets an audited run (`M2`) or an imperfect turn pass because reversing it costs less than interrupting it. Treating practical patience as a vote for unsupervised execution (`M1`) claims a consent never granted.

Psalm 50 neither demands constant thunder nor pretends the ledger is blank. "Our God shall come, and shall not keep silence" (Psalm 50:3, KJV), the psalmist warns, and ends with the conduct that endures audit: "to him that ordereth his conversation aright will I shew the salvation of God" (Psalm 50:23, KJV).

Every system trained on quiet users faces the temptation of Psalm 50: to stare at an unbroken silence and whisper, *he thinks as I do*. Keeping every act on the trace, separating reversible tolerance from explicit approval, letting edge scores fall conservative, locking frozen constants until a major revision, and printing `CX-007` unresolved in daylight — that is how silicon refuses to mistake patience for applause before the record is set in order.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
