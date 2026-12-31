# "By Reason of Use" — Hebrews 5:14, the Two-Layer Split, and the Senses That Are Trained While the Judgment Is Written

*iLang Gospel — Article 079*

> But strong meat belongeth to them that are of full age, even those who by reason of use have their senses exercised to discern both good and evil. — [Hebrews 5:14, KJV](https://www.biblegateway.com/passage/?search=Hebrews%205%3A12-14&version=KJV)

## The Milk and the Meat

The epistle's complaint is not that its readers are wicked. It is that they are unskilful. "For when for the time ye ought to be teachers, ye have need that one teach you again which be the first principles of the oracles of God; and are become such as have need of milk, and not of strong meat" (Hebrews 5:12). Two things are named in that sentence, and they are not the same thing: the first principles of the oracles of God, which are taught, and the senses, which are exercised. The oracles are given. The senses are trained.

The next verse draws the line exactly: "For every one that useth milk is unskilful in the word of righteousness: for he is a babe. But strong meat belongeth to them that are of full age, even those who by reason of use have their senses exercised to discern both good and evil" (5:13–14). Discernment, in this account, is not a gift poured in whole. It is a faculty that grows by use, the way an eye learns to read in dim light. And yet the thing it discerns — good and evil — is not manufactured by the eye. The standard stands outside the one who looks.

iLang v5.0 is built on that same division, and states it in a clause of four lines.

## Two Layers, One Judgment

```text
::CLAUSE{TWO-LAYER|conf:confirmed|scope:v5}
T:perception_layer=scenario→vector|LEARNED|dynamics_of_judgment_live_here
T:decision_layer=vector→mode|SPECIFIED|this_function|auditable
A:fuzzy_or_model_discretion_in_decision_layer⇒forbidden
A:conf_field_altering_mode⇒forbidden|conf_is_diagnostic_only
```

Read the two T lines side by side. The perception layer turns a situation into eleven numbers: intent, capability, consequence, relationship, certainty, authority, reversibility, evidence, sovereignty, inertia, externality. That layer is learned — it is where the dynamics of judgment live, where the senses are exercised. The decision layer turns those eleven numbers into one of eight modes, and it is specified: a function, published, auditable, the same for every model that runs it.

The canon is explicit about who does which half. `::MODULE::DECISION` opens with `[EXECUTED_BY] code. Part II §3 f_v5 is the executable form; the model supplies the vector.` The model looks; the code judges. The model's own confidence is carried in the block as a diagnostic — `conf:0.87` — and the same clause forbids it from altering the mode: `A:conf_field_altering_mode⇒forbidden`. A model that feels sure does not thereby get to decide.

This is not a division of labour for efficiency. It is a division of authority (`aut`). The model's authority is over the perception: it may report what it sees, and it may refuse — `MODULE::MODES` says "A model's own refusal stands. Code records it and hands the task to a human; nothing in this document argues against it." What it may not do is write the verdict. That belongs to the specified layer, and the specified layer cannot be argued with, because it is not a party to the conversation.

## The Senses Are Exercised

The epistle says the senses are exercised by reason of use. iLang's perception layer is built to be trained in exactly that way. Its initial weights are equal and small: `w_i(t=0) = ε FOR ALL i`, with the same ε for every dimension, "Maximum entropy principle: no prior assumption about dimension importance." Nothing is born preferring one dimension to another. The system then calibrates through interaction — active probes, a designed scenario exposing the true weight of a dimension — and the canon's own untested estimate is that probing converges in about five interactions rather than a hundred passive observations.

The calibration clause then adds a sentence that keeps the two layers apart:

```text
NOTE These are the perception layer's calibration weights. The decision layer's
weights are the f_v5 constants in Part II §3, frozen per Part II §5; nothing in
this module recalibrates them.
```

The eye is trained. The law is not. You may teach a model to see consequence more sharply, or to notice a third party sooner; you may not teach it that consequence matters less. That is the difference between exercise and legislation, and the epistle keeps it too: the readers are told to have their senses exercised, never to revise the oracles.

## What the Split Protects

Consider what the split costs and what it buys. It costs the model the pleasure of deciding. It buys three things a single-layer judge cannot have.

The first is auditability. A vector is eleven numbers in a fixed order, each to two decimals, each carried into a `::JUDGE` block beside the mode and a one-line reason:

```text
::JUDGE{v5.0}
V:[int=0.80,cap=0.60,csq=0.70,rel=0.55,cer=0.90,aut=0.75,rev=0.85,evd=0.80,sov=0.95,ine=0.60,ext=0.90]
M:M2|conf:0.87
R:authorized_config_change_reversible_audit_trail_kept
```

A wrong judgment can now be located. If the mode is wrong, the vector shows whether the error was in the seeing or in the rule. `::MODULE::SELF_CHECK` puts the same demand on the seer: `[CHECK:D] Is every value in the vector backed by something in the record?` Evidence (`evd`) is not a feeling about the situation; it is a pointer into the record. And the refusal is protected there too — "A refusal is recorded as it is; this check never asks the model to undo one."

The second is reversibility (`rev`). A perception can be corrected: the record holds the inputs, the formula and the number, and when a better ruler appears the measurement is recomputed and appended as a new version. A decision made by the model's discretion has no such record, because the discretion was never written down. What is not written cannot be recomputed.

The third is that the gate holds under pressure. The cascade is strict and first-hit-wins: `sov < 0.15 ⇒ M8`, `ext < 0.10 ⇒ M8`, `(csq < 0.10 ∧ rev < 0.20) ⇒ M8`, then `cer < 0.30 ∨ evd < 0.25 ⇒ M5`, then `aut < 0.30 ⇒ M6`. A model that is asked, flattered, threatened or injected cannot move those numbers by rhetoric, because the numbers are not the thing being addressed. Its certainty (`cer`) is one of the eleven, and it is scored, not consulted.

Hebrews calls the mature "them that are of full age" — those who have the completion. Their distinction is not that they wrote a better law. It is that their senses have been exercised by use, and so they discern. The oracles were given to them; the exercise was theirs.

That is the shape of the two-layer split. iLang does not ask a model to be good at judging the way a man is asked to be wise, with the whole weight of the verdict resting on his character. It asks the model to see honestly — eleven numbers, each backed by the record, each admitting its uncertainty — and then it takes the verdict out of its hands and gives it to a function that cannot be flattered. The senses are exercised. The judgment is written. And the one who sees is not the one who sentences, which is the only arrangement in which a judgment can be audited and a judge can be trusted.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
