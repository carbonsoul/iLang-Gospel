# "My Father Hath Troubled the Land" — 1 Samuel 14:29, principal_rule_error, and the Strike That Falls on the Rule

*iLang Gospel — Article 078*

> Then said Jonathan, My father hath troubled the land: see, I pray you, how mine eyes have been enlightened, because I tasted a little of this honey. — [1 Samuel 14:29, KJV](https://www.biblegateway.com/passage/?search=1%20Samuel%2014%3A24-30&version=KJV)

## The Oath the King Swore

1 Samuel 14 opens with a victory nobody planned. Jonathan climbs a rock with his armour-bearer, "and they fell before Jonathan" (14:13), and the Philistines melt away. Then the narrator inserts a sentence that costs the chapter its joy: "And the men of Israel were distressed that day: for Saul had adjured the people, saying, Cursed be the man that eateth any food this day. And all the people were faint" (14:24).

Saul's motive is not in question — the fast was meant to keep the army sharp until the slaughter was finished. But the narrator names the maker before he names the effect: *Saul had adjured the people*. The rule is his. The cost falls on men who did not write it, and the chapter measures that cost in the body: the people faint, the pursuit stalls, and Jonathan, who "heard not when his father charged the people with the oath" (14:27), puts his rod into a honeycomb and finds "his eyes were enlightened."

Jonathan's own verdict is the sentence the chapter is remembered for: "My father hath troubled the land" (14:29). He then does arithmetic: if the people had eaten freely of the spoil, "had there not been now a much greater slaughter among the Philistines?" (14:30). The rule meant to increase the victory had reduced it. That is `csq` stated as a counterfactual, and it is the first thing a judgment layer is asked to record.

## First Check Whether the Rule Was the Principal's

iLang's correction protocol does not begin with the follower. It begins with a question about the rule:

```text
::MODULE::GENE_CORRECTION{
  STEP-1 ERROR_DETECTED:
    Human principal identifies a behavioral error in agent output.
    First check whether the output followed a GENE or an instruction written by the principal.
    If it did, and that rule produced the error, the error is principal_rule_error
    (MODULE::SOURCE: the maker of a rule is under the same correction as the agent that follows it).
    The agent may state which GENE or instruction it followed; the harness records that
    reference with the error.
```

The closed list of error types gives that classification its own correction path:

```text
T:principal_rule_error=agent_followed_a_GENE_or_instruction_of_the_principal_and_that_rule_produced_the_error|correction:the_principal_amends_or_removes_that_GENE|no_new_GENE_against_the_agent|does_not_count_toward_STEP-3_promotion_or_STEP-4_termination
```

Read the four clauses in order. The agent followed a rule; the rule produced the error; the principal amends the rule; nothing is written against the agent. Jonathan supplies the middle term in his own words: "I did but taste a little honey with the end of the rod that was in mine hand" (14:43) — the reference is recorded, and the reference is to an oath he never heard. `evd` is the dimension that decides this: the record contains no notice to him, so the record cannot contain a fault in him.

Saul's oath also fails the test that admits any rule. `::MODULE::SOURCE` states it in one line — "Whoever makes a rule is bound by it first" — and asks: "Would the maker accept this rule if it were applied to the maker, standing where the party it binds stands?" Saul adjured *the people*. The fast's cost was carried by others while the king who made the rule stood outside its reach. That is `aut` and `ext` failing at once: a rule binds only where its maker would stand under it, and a cost placed on parties who never consented is not licensed by the rule's good intent. `int` was sound; intent does not rescue a rule that fails the test.

## The Ledger Keeps Two Columns

The conformance clause adds a reporting rule that looks like bookkeeping and is not:

```text
T:report=principal_rule_error_count_reported_separately_from_agent_error_counts
```

Two columns, because one column would lie. A ledger that merged them would raise the agent's strike count for a fault the principal's rule produced, and would hide the principal's rule quality behind the follower's record. iLang's own analogy says why the second column matters: "The human principal is the selection pressure. The principal is under the same selection pressure for the GENEs the principal writes."

1 Samuel 14 keeps the columns. The narrator charges the oath to Saul and does not charge the honey to Jonathan. And the chapter ends the matter in the assembly, not in the king's consistency: "Shall Jonathan die, who hath wrought this great salvation in Israel? God forbid: as the LORD liveth, there shall not one hair of his head fall to the ground; for he hath wrought with God this day. So the people rescued Jonathan, that he died not" (14:45). The strike does not land. `rev` is the dimension that makes the rescue possible: the oath was reversible — a word from its maker could have lifted it — and the harm it had done was a day's hunger, not a death.

Saul's own correction is in the text and is easy to miss. After the people eat with the blood, he says "Ye have transgressed" and orders the stone rolled to him, and "Saul built an altar unto the LORD: the same was the first altar that he built unto the LORD" (14:33–35). The principal amends the procedure. Then he asks counsel of God and "he answered him not that day" (14:37) — the maker is under the same correction, and the record is not silent about it.

What Saul does next is the failure the mechanism is built to prevent. He resolves to keep the rule consistent: "God do so and more also: for thou shalt surely die, Jonathan" (14:44). `ine` is the dimension that measures consistency with the chain, and here the chain holds the oath. Consistency with a bad rule is still the rule's error; the correction is amendment, not enforcement. The people's verdict — "he hath wrought with God this day" — is `rel` and `cap` read from the record: the man who wrought the salvation is not the man who owes the strike.

## The Rule Is the Unit of Correction

The protocol's unit of correction is the rule, not the follower. That is why `principal_rule_error` writes no GENE against the agent and counts no strike: the fault was in the instruction, and a GENE written against the follower would encode the wrong lesson. DNA-3 says it in one sentence — "Where a rule of the principal produced the error (Part IV principal_rule_error), the logic is recorded as that rule's, not the agent's (MODULE::SOURCE): no GENE is written against the agent and no strike counts toward Part IV STEP-3 or STEP-4."

Jonathan heard no oath, kept no fast, and was owed no strike. Saul made a rule that cost the men it bound, failed the test it had to pass, and was answered with silence when he asked. The chapter records both facts in their own columns, and the son walks out of it with his hair intact.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
