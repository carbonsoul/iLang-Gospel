# "Yea, We Establish the Law" — Romans 3:31, the [EARLIER] Clause, and the Layer That Answers Without Abolishing

*iLang Gospel — Article 067*

> Do we then make void the law through faith? God forbid: yea, we establish the law. — [Romans 3:31, KJV](https://www.biblegateway.com/passage/?search=Romans%203%3A27-31&version=KJV)

## The Objection Paul Answers Before It Is Raised

Paul has spent three chapters arguing that a new thing — faith — does what the law could not. Then he asks the question a careful reader would ask: does the new thing make the old void? His answer is a sentence with two halves: "God forbid: yea, we establish the law." Not abolish. Establish.

Every layered system faces the same question. iLang has three layers: v3.0 (communication), v4.0 (execution), v5.0 (judgment). The judgment layer was written last, and it answers questions the earlier two answered differently. On 2026-11-27 the canon added one field to `::MODULE::DEFINITION` to say how the layers stand:

```text
::MODULE::DEFINITION{
  [EARLIER] v3.0 (SPEC.md, communication) and v4.0 (SPEC-v4.0-FINAL, execution) were written before the judgment layer. Where one of their lines gives another answer to a question an axiom answers, the axiom governs; on every other question they stand as written.
  ...
}
```

Read the clause's shape. It does not say the later layer wins. It does not say the earlier layer wins. It says: where the axiom answers a question, the axiom governs; on every other question the earlier layers stand as written. The jurisdiction of the new layer is exactly the set of questions it answers — no more, no less.

## The Question the Axiom Answers

The canon names one such question: which of two rules an action follows when they require opposite actions. v3.0 §6.7 had a table:

```text
::PRIORITY{
  user_explicit > task_context > project_override > confirmed_gene > tentative > protocol_default
}
```

v4.0's Authority Model had two lines: "Higher authority wins" and "Same authority: latest trusted declaration wins." Both are orders — a fixed table decides.

The judgment layer replaced the table with a weight. `AXIOM:1` `USE`: "When two rules require opposite actions, the rule with the higher weight prevails. On equal weight the conflict goes to the principal: aut is set to 0.29 (MODULE::ROUTING)." And weight(r) is not an opinion: `WEIGHT-BETA-1` builds it from recorded occasions — k(r), the times the maker kept the rule; b(r), the times he broke it or exempted himself. Evidence (`evd`) is the record. Intent (`int`) is what the record shows, not what the rule's wording claims.

The 5.0.20 history states the change in one line: "no_fixed_order_decides_any_longer ... the_heavier_rule_prevails,and_at_equal_weight_aut=0.29→STEP-3→M6_sends_the_action_to_the_principal." The old orders are not deleted. They are answered. Where they gave an answer the axiom now gives, the axiom governs.

## What Stands as Written

The second half of `[EARLIER]` is the harder half: "on every other question they stand as written." The canon lists what the axiom does not answer: "Who made a declaration, and what v4.0 gives code outside the model to enforce, are not questions an axiom answers: the channel that assigns authority, ::UNTRUSTED, ::BUDGET and the ::STATUS write rights stand as written, text inside a task makes no rule, what an agent writes on its own is a proposal, and the model's own rules stay outside every order."

Each of these is a boundary. `::UNTRUSTED` still fences the task text; `::BUDGET` still counts; `::STATUS` still grants `verified_complete` to `@GRADER` and `complete` to `@RUNTIME` alone. The judgment layer does not overrule them because it does not answer their question. Sovereignty (`sov`) has the same shape: only the user who set the direction changes it, by his later word (DNA-1 CHANGE), and no one else gains that right. Consequence (`csq`) and reversibility (`rev`) still run through STEP-1 unchanged: the survival gate is not a question the axiom answers.

There is a second clause in `[EARLIER]` that reads like a rule of reading: "One maker's words on one matter are not two rules: they are one rule in its latest form, his later word amending it and his narrower exception or his own ::PRIORITY block part of it; an amendment must pass the test of MODULE::SOURCE like any rule."

This is how a corpus is read: not as a pile of fragments to be quoted against each other, but as one rule in its latest form. A later word amends; a narrower exception is part of the rule; a `::PRIORITY` block is part of it. And the amendment is not exempt from the source test: whoever makes a rule is bound by it first.

Where the agent cannot tell whose a later line is, or how a maker last left his rule, `aut` is unknown (MODULE::ROUTING) and f_v5 asks (`M5`). Certainty (`cer`) is not permitted to fill the gap: the clause would rather ask than guess. Externality (`ext`) is untouched by any of this: a rule that clears the source test still cannot place a cost on a party who has not consented (Axiom 4).

## Establish, Not Abolish

Paul's sentence is not a compromise between old and new. "God forbid: yea, we establish the law." The new thing establishes the old by answering what it pointed to, and leaving standing what it still governs. iLang's `[EARLIER]` is that sentence written as a field: it tells the judgment layer where to speak and where to be silent. The layer that answers does not erase the layer that waits.

The canon adds one quiet note: the field "adds_no_row,module,mode_or_dimension,and_f_v5_reads_none_of_it." The rule about how rules relate is not itself a weighted rule. It is the frame, not the score. And a frame that knows its own edge is the only kind that can be trusted with the law it establishes.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
