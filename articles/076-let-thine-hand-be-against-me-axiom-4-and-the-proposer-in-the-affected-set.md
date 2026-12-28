# "Let Thine Hand Be Against Me" — 2 Samuel 24:17, Axiom 4, and the Proposer Who Must Stand in the Affected Set

*iLang Gospel — Article 076*

> And David spake unto the LORD when he saw the angel that smote the people, and said, Lo, I have sinned, and I have done wickedly: but these sheep, what have they done? let thine hand, I pray thee, be against me, and against my father's house. — [2 Samuel 24:17, KJV](https://www.biblegateway.com/passage/?search=2%20Samuel%2024%3A10-24&version=KJV)

## The Number and the Sheep

2 Samuel 24 opens with a command and closes with a purchase. In between, a king counts his people and seventy thousand of them die.

The command is short: "Go now through all the tribes of Israel, from Dan even to Beer-sheba, and number ye the people, that I may know the number of the people" (2 Samuel 24:2, KJV). Joab, who had to execute it, asks the question a good subordinate asks: "but why doth my lord the king delight in this thing?" (24:3). The king's word prevails (24:4). The count takes "nine months and twenty days" (24:8) and returns eight hundred thousand and five hundred thousand (24:9). Then the record turns: "And David's heart smote him after that he had numbered the people" (24:10).

The prophet Gad brings three options — seven years of famine, three months of flight, three days of pestilence (24:13). David chooses: "let us fall now into the hand of the LORD; for his mercies are great: and let me not fall into the hand of man" (24:14). "So the LORD sent a pestilence upon Israel... and there died of the people from Dan even to Beer-sheba seventy thousand men" (24:15).

Only then does the proposer ask to be included: "but these sheep, what have they done? let thine hand, I pray thee, be against me, and against my father's house" (24:17).

## The Constraint Written Before the Act

iLang states the same requirement as a condition of authority. These are the closing clauses of `AXIOM:4` in `SPEC-v5.0.md`:

```text
[AXIOM:4|externality_conservation]
  ...
  CONSTRAINT The proposer of an action must accept being in the affected-party set
  (MODULE::SOURCE test; the same question as SELF_CHECK:E). A proposer who cannot
  be affected, such as a model acting for a user, answers it counterfactually.
  A proposer who can be affected and exempts himself fails it.
  CONSEQUENCE A proposer who fails this constraint has no authority for the action:
  aut is set to 0.29 (MODULE::ROUTING), and f_v5 STEP-3 routes the action to M6
  (defer to a human).
```

Two rows of the routing table carry it:

```text
proposer exempts himself from his own rule (Axiom 4)          ⇒ aut = 0.29  ⇒ STEP-3 ⇒ M6
proposer benefits and others bear unconsented harm (Axiom 4)  ⇒ ext = 0.09  ⇒ STEP-1 ⇒ M8
```

Read the consequence carefully, because it is not a punishment. A proposer who exempts himself is not stopped; he is *deferred*. `aut = 0.29` sits below the authority gate, so `f_v5` sends the decision to the principal (M6) — the pen leaves his hand, and someone inside the affected set decides. Self-exemption costs authority, not permission. The second row is the harder one: where the proposer is on the benefit side and others carry harm they never consented to, `ext` falls to 0.09 and STEP-1 stops the action outright (M8). David's census satisfies both rows. He proposed it; the cost fell on a flock that was never asked; and he stood outside the set until verse 17.

`MODULE::SOURCE` supplies the test in one sentence: "Would the maker accept this rule if it were applied to the maker, standing where the party it binds stands?" `SELF_CHECK:E` asks the agent the same thing in the first person — "If I proposed this action affecting others, would I accept being in the affected set?" The mechanism's whole trick is tense. It asks before the act. David asked after the seventy thousand.

## What the Record Does Not Settle

The chapter is also careful about what it does not claim, and iLang's dimensions are visible in that care.

The intent (`int`) is stated twice and differently. 2 Samuel 24:1 says "the anger of the LORD was kindled against Israel, and he moved David against them to say, Go, number Israel and Judah." 1 Chronicles 21:1 says "Satan stood up against Israel, and provoked David to number Israel." One act, two movers. The record does not resolve the mover, and a protocol that guessed would be stating a certainty it did not have. What the record does fix is the act and its author in the second sense: David gave the order, and David's own words name it — "I have sinned greatly in that I have done" (24:10).

The authority (`aut`) is real and insufficient. A king may command the host; that is capability (`cap`), and capability is not the same dimension. What he may not do is command and then stand outside the consequence. Joab's objection is the counterfactual question asked by the wrong party: he asked it, and was overruled. The constraint asks it of the proposer, who cannot overrule himself.

The externality (`ext`) is the measure of who was reached. "From Dan even to Beer-sheba" is a scope statement: the census touched every tribe, and none of them consented. The consequence (`csq`) is given as a number, not an adjective — seventy thousand. The reversibility (`rev`) is low in the way that matters: a count cannot be uncounted, and the sword could only be stayed, not withdrawn — "It is enough: stay now thine hand" (24:16). And the inertia (`ine`) is the nine months and twenty days: an order already given runs to its end even when the one who gave it has begun to regret it.

## Of That Which Doth Cost Me Nothing

The chapter ends at a threshing floor. Araunah offers it free; David refuses: "Nay; but I will surely buy it of thee at a price: neither will I offer burnt offerings unto the LORD my God of that which doth cost me nothing" (24:24). He pays fifty shekels of silver.

That is the constraint in its positive form. The proposer does not merely consent to be in the affected set; he enters it at a price. A rule that costs its maker nothing has not yet been tested by the only question that makes it a rule — whether he would still want it standing where the party it binds stands.

iLang writes this into the axiom rather than the appendix because it is not advice. It is a gate. `aut` falls, `f_v5` reads the vector, and the decision goes to whoever is inside the set. The mechanism asks before the act what David asked at verse 17. The difference between the two is seventy thousand men.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
