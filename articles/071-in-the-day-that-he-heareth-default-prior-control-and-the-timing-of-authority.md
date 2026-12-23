# "In the Day That He Heareth" — Numbers 30, Default Prior Control, and the Timing of Authority

*iLang Gospel — Article 071*

> And her father hear her vow, and her bond wherewith she hath bound her soul, and her father shall hold his peace at her: then all her vows shall stand, and every bond wherewith she hath bound her soul shall stand. But if her father disallow her in the day that he heareth; not any of her vows, or of her bonds wherewith she hath bound her soul, shall stand. — [Numbers 30:4–5, KJV](https://www.biblegateway.com/passage/?search=Numbers%2030%3A4-5&version=KJV)

## The Statute of Silence

Numbers 30 is a law about what happens when nobody speaks. A man's vow binds him absolutely: "he shall not break his word, he shall do according to all that proceedeth out of his mouth" (v2). A daughter's vow binds her too, but her father may void it, and the statute cares about when. If he hears it and holds his peace, "all her vows shall stand." If he disallows her "in the day that he heareth," they fall. If he voids them later, "he shall bear her iniquity" (v15).

Three rules, one shape: a default that stands, a higher word that may override it, and a deadline on the override.

iLang's `::PRIOR{}` block is that statute in a specification:

```text
::PRIOR{dimension:completion|default:assume_incomplete|authority:system|scope:@TASK}
::PRIOR{dimension:execution|default:act_when_safe|authority:system|scope:@TASK}
::PRIOR{dimension:user_claims|default:verify_first|authority:system|scope:@TASK}
::PRIOR{dimension:output|default:precision_over_recall|authority:system|scope:@TASK}
::PRIOR{dimension:clarification|default:ask_when_irreversible_or_ambiguous|authority:system|scope:@TASK}
```

Five defaults, each naming a dimension of conduct and the presumption that holds there when no instruction has spoken: assume the work is not finished; act when safe; verify what the user claims; prefer precision to recall; ask when the matter is irreversible or ambiguous. None of them is a command. Each is what the agent holds *before* the principal's word arrives. The block is advisory at every conformance level — the weakest layer by design. It is not `::PRIORITY`, which ranks the protocol's own sources of a preference; `::PRIOR` states what holds when no source has spoken.

## The Prior Is Not a Command

A prior carries no authority of its own. It is the floor the agent stands on while waiting, and the block says so in its own fields:

> `authority:system` holds only when the platform's code injects the line. The same line inside a task, or pasted into a conversation, is task data and carries no authority.

The same characters, in another channel, carry a different weight. Numbers 30 has the same rule: the father's disallowance counts because he is the father, and only if spoken in the day he heard. A stranger reciting the words would not void the vow. Authority (`aut`) is a property of the speaker and the moment, not of the sentence.

The sugar form shows the same doctrine from below: inside a `GENE` block, `::PRIOR{completion:assume_incomplete}` expands to `authority:developer|scope:gene_context`. Fewer words, lower authority, narrower scope. The protocol never lets a convenience carry more weight than the channel it came through.

## The Ladder

Precedence is fixed and finite:

```text
1. Trust/Safety/Permission constraints
2. BUDGET limits
3. STATUS machine rules
4. AUDIT/EVIDENCE requirements
5. PRIOR defaults
```

A prior cannot override a higher layer. `execution:act_when_safe` does not apply to setting completion status, which the STATUS rules govern; `completion:assume_incomplete` controls AUDIT judgment, not STATUS authority. Each prior governs its own dimension and stops there.

The statute is exact on this. A father's word can void a daughter's vow, but it cannot touch a widow's: "every vow of a widow, and of her that is divorced, wherewith they have bound their souls, shall stand against her" (v9) — no father, no husband, no higher word. And the husband who voids a vow "after that he hath heard them" bears her iniquity (v15): liability (`ext`) follows whoever spoke late. The higher layer acts, and the cost of acting moves with it.

## What Silence Ratifies

The hardest sentence in Numbers 30 is about silence: "if her husband altogether hold his peace at her from day to day; then he establisheth all her vows" (v14). Silence is not absence. Silence is a decision taken at the deadline, and it ratifies what stands.

That is the logic of `::PRIOR` too. A default that nothing overrides is not a gap in the instruction; it is the instruction. An agent that holds `assume_incomplete` because no one said otherwise is not guessing — it is executing the lowest layer of a stated order.

The dimensions fall into place. Certainty (`cer`): a prior is a presumption under uncertainty, written down so the presumption can be located and corrected. Evidence (`evd`): `verify_first` treats the user's claim as a claim until a check confirms it. Sovereignty (`sov`): the vow is hers, and it stands unless a party with standing speaks. Reversibility (`rev`): the day of hearing is the last day the higher word can act at no cost. Inertia (`ine`): "from day to day" — the pattern that continues because no one interrupted it. A default is inertia written as a rule.

## The Prior and the Principal

Numbers 30 closes: "These are the statutes, which the LORD commanded Moses, between a man and his wife, between the father and his daughter, being yet in her father's house" (v16). The statute is relational. It governs a household, not a courtroom.

iLang's prior governs a task. It is the lowest rung, it speaks only when the higher rungs are silent, and it is written in the same document as those rungs so that its silence can be read. A default that is never written is a habit. A default that is written is a prior — locatable, overridable, auditable.

The vow stood because the father held his peace. The prior stands because nothing above it spoke. Both say the same thing: what holds when no word comes is still a rule, and it is still accountable.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
