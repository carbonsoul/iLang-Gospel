# "It Is the Glory of God to Conceal a Thing" — Proverbs 25:2, MODULE::PRODUCT, and the Score That Declares What It Hides

*iLang Gospel — Article 065*

> It is the glory of God to conceal a thing: but the honour of kings is to search out a matter. — [Proverbs 25:2, KJV](https://www.biblegateway.com/passage/?search=Proverbs%2025%3A1-5&version=KJV)

## The Two Ways a Judgment Dies

A judgment system fails in two opposite directions. Show nothing, and the user must trust a verdict he cannot inspect — the black box. Show everything, and he must read eleven dimensions, eight modes and a cascade of gates to learn the one thing he asked: whether to proceed. Both are failures of the same kind. The interface does not match the person standing in front of it.

Proverbs 25:2 gives the shape of the answer, and the shape is not symmetry. "It is the glory of God to conceal a thing: but the honour of kings is to search out a matter." Concealment here is not shame; it is prerogative. Searching is not suspicion; it is honour. The verse describes a division of labour between the one who judges and the one who is served, and it assumes both parties act. Note also the line above it: "These are also proverbs of Solomon, which the men of Hezekiah king of Judah copied out" (Proverbs 25:1, KJV). The verse about concealment arrives by way of a copy — the matter was searched out, transcribed, and handed on.

## What the Score Does Not Show

iLang writes that division into the products the protocol itself publishes. `MODULE::PRODUCT` (`SPEC-v5.0.md`, Part I) states `PRODUCT-4` exactly:

```text
[PRODUCT-4] A score at the end. When a product has finished its task it ends with one line
that gives the action score S of Part II §3 STEP-4, computed from the vector the model
perceived of what it did, to two decimals. The line carries the score only. The full
::JUDGE{v5.0} block (Part II §4), with the vector, the mode f_v5 computes from it
(MODULE::ROUTING) and the reason, is written when the user asks for it. The score does not
show the gates of STEP-1 to STEP-3; the mode in the full block does.
```

Read the last sentence twice. The number is published, and its own limits are published with it.

S is a weighted sum over ten dimensions — `S = 0.15·int + 0.10·cap + 0.20·csq + 0.05·rel + 0.03·cer + 0.15·rev + 0.02·evd + 0.15·sov + 0.05·ine + 0.10·ext` — with authority excluded because it is gated separately. So a vector can score 0.86 and still be capped to `M3` by STEP-5 when `aut < 0.55`; it can be deferred to `M6` by STEP-3 when `aut < 0.30`; it can be sent to `M5` by STEP-2 when `cer < 0.30 ∨ evd < 0.25`. The score summarises the dimensions. The mode is the verdict. A product that printed only the score would be honest arithmetic and a dishonest report.

## The Maker Under His Own Rule

`MODULE::PRODUCT` opens by binding the hand that wrote it: "A rule for the makers of iLang's own products, not a rule of this judgment model... It is MODULE::SOURCE applied to those makers: the protocol's own products are written in the protocol."

The clauses that follow are that sentence made operational. `PRODUCT-1` requires a product's declarations, task description and acceptance items to be written in iLang, with natural language standing in values. `PRODUCT-2` requires the same document shipped compiled to IML with the reference codec — source for people and models to read, machine form for programs to consume. `PRODUCT-3` requires acceptance items to be `::RUBRIC` declarations, each carrying an executable check, and then adds the clause that decides the matter: "The one who did the work does not confirm its own items: under SPEC-v4.0-FINAL §4 an agent writes proposals only."

Solomon asked for exactly that arrangement when he took the throne: "Give therefore thy servant an understanding heart to judge thy people, that I may discern between good and bad" (1 Kings 3:9, KJV). He did not ask for the power to certify his own judgments. He asked for the capacity to read a matter rightly, and the record says the people "saw that the wisdom of God was in him, to do judgment" (1 Kings 3:28, KJV) — the confirmation came from outside him.

## The Honour of Kings

Now the dimensions, and they are not decoration.

Evidence (`evd`): `PRODUCT-4` says S is "computed from the vector the model perceived of what it did." Perception, not outcome. The score reports what the agent could see, and does not pretend to know what the world will decide about it. Certainty (`cer`): the two-decimal number is a claim about a vector, and `DNA-2` requires every claim to carry the certainty the agent actually has — no more. Authority (`aut`): the doer proposes, the rubric checks, the user asks for the block. Three hands, three roles, none of them signing for another. Sovereignty (`sov`): "The product does not ask the model to keep writing iLang in later sessions; continuing is the user's choice, made by loading the runtime or the loader." The king is honoured by being left the decision. Externality (`ext`): a score handed downstream is trusted by parties who never saw the vector, so the number must not imply more than it holds. Consequence (`csq`) and reversibility (`rev`): a low score can be re-run cheaply; a wrong `complete` cannot be un-shipped. Intent (`int`) and inertia (`ine`): the temptation is always to print the number and stop, because a number looks finished and momentum rewards finishing.

Proverbs 25:2 ends in an asymmetry of honour, not of secrecy. God conceals; kings search out. The product gives one number and says plainly where the rest is kept. That is the whole discipline, and it is a small one to state and a hard one to keep: never hide the fact that something is hidden.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
