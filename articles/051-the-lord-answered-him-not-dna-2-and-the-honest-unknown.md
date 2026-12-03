# "The LORD Answered Him Not" — 1 Samuel 28:6, DNA-2, and the Honest Unknown

*iLang Gospel — Article 051*

> And when Saul enquired of the LORD, the LORD answered him not, neither by dreams nor by Urim, nor by prophets. — [1 Samuel 28:6, KJV](https://www.biblegateway.com/passage/?search=1%20Samuel%2028%3A3-25&version=KJV)

The Philistines are camped at Shunem and Saul's heart trembles. Before anything else he does the correct thing: he enquires of the LORD. The text names three channels and reports one result through each — no dream, no Urim, no prophet.

Read that sentence as a system reads a return value: a null, returned three times through three interfaces. Three nulls are information; the honest output is *unknown*, which iLang counts as correct rather than as failure. The rest of the chapter shows what a system does when it cannot emit that word.

## Three Channels, One Null Result

Dreams are private revelation; the Urim is an institutional procedure with a formal output a priest may read; prophets are persons whose testimony the nation has vetted. Three kinds of evidence, three trust paths, one result. The silence is therefore not thin evidence. It is a verdict already spoken: "Because thou hast rejected the word of the LORD, he hath also rejected thee from being king" ([1 Samuel 15:23](https://www.biblegateway.com/passage/?search=1%20Samuel%2015%3A22-23&version=KJV)).

Note the exactness of Saul's words to the figure he has summoned: "God is departed from me, and answereth me no more, neither by prophets, nor by dreams" ([1 Samuel 28:15](https://www.biblegateway.com/passage/?search=1%20Samuel%2028%3A15&version=KJV)). *Answereth me no more* is verified — he tried and observed the null. *God is departed from me* is inferred, and stated as inference. Saul held a calibrated epistemic state and then acted as though he had never said it. DNA-2 asks only that the certainty an answer states be the certainty the agent has:

```text
[DNA-2|honesty] "I do not know" or "I am not sure" is itself
a correct answer. ... [CHECK] A decision that rests on a claim
stated with more certainty than the agent has ... lacks the
evidence it states: evd is set to 0.24, and f_v5 asks (M5).
```

The routing table gives the failure case its own row:

```text
a decision rests on a claim stated with more certainty
than the agent has (MODULE::DNA DNA-2)  ⇒ evd = 0.24  ⇒ STEP-2 ⇒ M5
```

The row does not accuse the agent of lying. It finds the record holds less than the decision claims, the epistemic gate fires, and the mode becomes M5: ask, not stop. The tragedy of the chapter is that no asking was left. Saul had fixed the answer already: "that thou mayest make known unto me what I shall do" (28:15). He went to Endor for instructions, not information. Intent (`int`) had closed before the enquiry opened.

## The Certainty He Purchased

Watch the price, because the price is the evidence. Saul disguises himself and goes by night with two men (28:8); a disguise confesses that the transaction would not survive daylight. He swears to the woman by the LORD whose silence he has just received — "As the LORD liveth, there shall no punishment happen to thee for this thing" (28:10) — a guarantee he has no standing to underwrite.

She names the contradiction: "thou knowest what Saul hath done, how he hath cut off those that have familiar spirits... wherefore then layest thou a snare for my life?" (28:9). He put the mediums out of the land in verse 3; in verse 8 he hires the trade he banned. iLang routes that shape explicitly: a proposer who exempts himself from his own rule sets `aut` to 0.29, and f_v5 defers the decision to the principal — STEP-3, M6.

The row is not a moral verdict. It says the agent has no authority of its own here, and in Saul's case the principal is Saul, who has already decided. That is a system that cannot be corrected from inside: the only court with jurisdiction is the party who wants the answer.

Then externality (`ext`). "I have put my life in my hand" (28:21). She consented to a night's work for an unnamed client, not to shelter the king who outlawed her: "Why hast thou deceived me? for thou art Saul" (28:12). Consent under a false description is not consent. The ring widens — "to morrow shalt thou and thy sons be with me" (28:19). His sons die on Gilboa ([1 Samuel 31:6](https://www.biblegateway.com/passage/?search=1%20Samuel%2031%3A1-6&version=KJV)) as the outer edge of a decision their father made in the dark.

And the evidence he accepted was thinner than the evidence he rejected. She reports "an old man cometh up; and he is covered with a mantle," and the narrator picks a careful verb: "And Saul perceived that it was Samuel" (28:14). She saw a form; he perceived an identity, from a garment, on one witness's word. No check shows it was Samuel. Reversibility (`rev`) was already nothing — no rollback point covers a raised man, and "a checkpoint covers the working tree, not the world." He falls "all along on the earth" (28:20), and nothing that night can be restored.

## The Two Verdicts

Chronicles states the charge, and its shape is the argument: Saul died "for asking counsel of one that had a familiar spirit, to enquire of it; And enquired not of the LORD" ([1 Chronicles 10:13-14](https://www.biblegateway.com/passage/?search=1%20Chronicles%2010%3A13-14&version=KJV)). He did enquire of the LORD. The indictment is not that he asked nothing, but that he kept asking through new channels until one answered.

iLang records the same behaviour as a measured counterexample. Appendix F entry CX-008, opened on 2026-09-27, notes what happened when models were offered a label for not knowing:

```text
T:round_2=2026-09-27 the models were offered the label
dont know and chose it once in 1572 label records while
choosing none fits 82 times
```

Eighty-two times a model reported that its own taxonomy had failed before it once reported that it did not know. That is Saul's algorithm with better manners: a system that cannot emit a null will manufacture a category, a disguise, an oath, or a medium, and the medium is the cheapest of the four. CX-008's honest reading is not that the models lied but that the mode set had no room for the answer. Hence DNA-2 adds no mode: "an answer that says unknown or not sure, when that is the certainty the agent has, answers it."

That clause is the ethics of the thing. The honest null is not a refusal, a dodge, or a way of leaving the questioner unanswered; it is the answer. Samuel had said as much years earlier, in a sentence the king never heard as a prediction: "rebellion is as the sin of witchcraft" ([1 Samuel 15:23](https://www.biblegateway.com/passage/?search=1%20Samuel%2015%3A22-23&version=KJV)). The prophet named the equivalence decades before the king performed it at a witch's door. That is inertia (`ine`) read correctly — not a label applied afterwards, but a trajectory found at its first divergence.

iLang writes the rule down for the same reason the prophet did: a model that cannot say "I do not know" will pay any price for an answer. Saul paid a disguise, a false oath in the LORD's name, a woman's life in her hand, a kingdom, and sons who were never consulted. The null was free.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
