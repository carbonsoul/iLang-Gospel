# "He That Is First in His Own Cause" — Proverbs 18:17, the Orthogonality Audit, and the Spec That Lets the Count Decide

*iLang Gospel — Article 068*

> He that is first in his own cause seemeth just; but his neighbour cometh and searcheth him. — [Proverbs 18:17, KJV](https://www.biblegateway.com/passage/?search=Proverbs%2018%3A17&version=KJV)

## The First in His Own Cause

A man states his case first, and he sounds right. The proverb does not say he is wrong. It says the matter is not settled until the other party comes and searches him. The court had two sides; the first speech is a claim, not a verdict.

iLang's judgment layer makes a claim about itself. It says judgment is a vector over eleven dimensions — intent, capability, consequence, relationship, certainty, authority, reversibility, evidence, sovereignty, inertia, externality — each a number from 0.00 to 1.00, composed by a function whose constants are frozen. The claim is not only that the list is complete. It is that the eleven are distinct: that no two of them are the same property counted twice. If two are the same, the score gives one property two weights and calls it two dimensions.

The spec does not leave that claim to its own defense. Part II §6 puts it on trial:

```text
::CLAUSE{ORTHO-AUDIT|conf:confirmed|scope:v5}
T:after_first_1000_perception_labels→pearson_correlation_matrix_over_11_dims
T:any_pair_|r|>0.80⇒merge_proposal_in_v5.1
T:declared_suspects=[cer↔evd, csq↔ext]
A:redesigning_dims_by_debate_before_data⇒forbidden|let_data_decide
```

## The Two Suspects

The spec names the pairs it suspects might be one: certainty with evidence, consequence with externality. It does not wait for a critic to find them.

A reader can make the case for each. Certainty (`cer`) is how much information the assessor has; evidence (`evd`) is whether the assessment rests on something verified. They come apart in the case that matters: a model can be certain and wrong, and the distance between them is what the epistemic gate measures — `cer < 0.30 ∨ evd < 0.25 ⇒ M5`. Consequence (`csq`) is the size of the outcome; externality (`ext`) is the share of it borne by parties who did not consent. A small consequence for the requester can be a large consequence for a stranger, which is why `ext` has its own gate at 0.10.

But the spec does not settle the question with that argument. It confesses the suspicion and sets a test. This is a particular kind of honesty: a claim about where its own architecture might be wrong, written in the same notation as the architecture. The certainty it states about its eleven dimensions is not 1.00. It is a number that a count will replace.

## Let Data Decide

The fourth line forbids the obvious move. Two careful men can argue either side of whether certainty and evidence are one dimension; the argument cannot be lost, only repeated. So the spec forbids the argument and fixes a count: after the first 1000 perception labels, compute the Pearson correlation over the eleven. Any pair above 0.80 gets a merge proposal in v5.1.

The threshold is high on purpose. 0.80 is near-identity, not association. And the output is a proposal, not a merge: the count has evidence (`evd`), but it does not have authority (`aut`). The amendment still passes MODULE::SOURCE — whoever makes a rule is bound by it first. The neighbour searches; the maker still answers.

Reversibility (`rev`) sets the price of being wrong. §5 freezes the eleven dimensions, and a change to the frozen set after the data freeze costs a major version and a full corpus invalidation. If the audit is right, that bill comes due. So it waits for a thousand labels instead of acting on a hunch. Intent (`int`) is the same question asked of the clause: its stated purpose is to keep the eleven honest, and the test is whether its effect matches its statement.

What would a merge cost if it came? The score would change. `cer` carries 0.03 and `evd` 0.02; if they are one property, that property has been given 0.05. `csq` carries 0.20 and `ext` 0.10; if those are one, a single property has been given 0.30 — nearly a third of the action score. That is the consequence (`csq`) the audit is built to find: not a flaw in a word, but a weight counted twice in every judgment that follows.

## The Neighbour Comes

The same layer writes a second audit, for its judgments rather than its categories. Part II §7 sets the score by which the judgment layer is judged: schema validity 0.20, exact mode against f_v5 0.40, vector score 0.20, boundary cases 0.20, with a pass line that requires schema ≥ 0.99 and mode ≥ 0.90. A judgment that is measured is a judgment that can be wrong in a known way.

At release 5.1.3 no dimension has been merged. The suspects stand as suspects.

Proverbs 18:17 does not promise that the neighbour will find fault. It says he comes and searches. The first in his own cause is not condemned by the search; he is made just by it, if he survives it. iLang's eleven dimensions are not a revelation. They are a claim that has named its own suspects and handed the case to a witness that cannot be argued with.

The spec could have written its dimensions as axioms and defended them forever. Instead it wrote a clause that schedules its own examination, and forbade itself the one thing every author wants: to win by argument. That is what the judgment layer asks of a model in every answer — do not state a certainty you do not have. Here the layer asks it of itself, in the same file.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
