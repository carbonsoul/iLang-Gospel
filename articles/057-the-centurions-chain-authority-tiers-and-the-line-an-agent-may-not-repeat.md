# "For I Am a Man Under Authority" — Matthew 8:9, the Authority Model, and the Line an Agent May Not Repeat

*iLang Gospel — Article 057*

> The centurion answered and said, Lord, I am not worthy that thou shouldest come under my roof: but speak the word only, and my servant shall be healed. For I am a man under authority, having soldiers under me: and I say to this man, Go, and he goeth; and to another, Come, and he cometh; and to my servant, Do this, and he doeth it. — [Matthew 8:8–9, KJV](https://www.biblegateway.com/passage/?search=Matthew%208%3A5-13&version=KJV)

## The Verse That Stopped the Preacher

The elders of Capernaum send a delegation to Jesus on behalf of a Roman officer, and they make their case on the officer's merits: "he loveth our nation, and he hath built us a synagogue" (Luke 7:5). Jesus starts walking. Then the centurion sends friends with a sentence that stops him: no need to come under the roof — *speak the word only*.

That is not modesty. It is a theory of authority, stated by a man who had never read a line of philosophy, and Jesus says of it: "I have not found so great faith, no, not in Israel" (Matthew 8:10). What the officer understood, and the religious establishment did not, is that a word does not travel because the speaker is near or loud. It travels because it carries a rank. He supplies his credentials in one verse: he is a man *under* authority and a man *having* authority. Two facts, opposite directions, and between them obedience happens at a distance — in a chain he neither began nor ends.

iLang writes that same theory down as a table, and the table is not decoration. It is the answer to the question every agent eventually faces: whose sentence is this, and what does it weigh?

## The Tier Is the Signature

The canon fixes the roles and their relative weight:

```text
::CLAUSE{ENTITY-COUNT|conf:confirmed|scope:v5}
T:registered_entities=22|8_core+6_external+8_role
T:role_tier_mirrors_v4.0_authority_model|system>developer>runtime>user>agent_self
T:developer_tier_has_no_entity|developer_authority_expresses_as_GENE/RULE_blocks_in_system_prompt
```

Then it assigns write rights, which is the part that costs something:

```text
@AGENT / @SELF → authority:proposal
    Can write: claimed_complete, stopped, blocked, failed, needs_revision
    Cannot write: verified_complete, complete

@GRADER → authority:verification
    Can write: verified_complete, needs_revision

@RUNTIME → authority:commit
    Only @RUNTIME can commit terminal complete
```

Read that as the centurion read his own chain. A servant may report that the work is done. He may not declare the campaign complete; only the one holding commit authority does that. The canon puts the same distinction in one line: "`claimed_complete` without `verified_complete` is a proposal, not a fact." Certainty (`cer`) is not the volume of the claim but the seal on it — and a seal is a question of provenance, not of sincerity.

Evidence (`evd`) rides on the same line, never beside it: `::STATUS{@TASK|state:claimed_complete|evidence:@AUDIT_REPORT|by:@SELF|authority:proposal}`. The claim and its proof are one object, or the claim is a rumor.

And then the rule that gives this article its title: "The model writes as @AGENT or @SELF only, and does not repeat a runtime or grader line it has seen as a line of its own." Here is why that is a rule and not a courtesy — the failure is not a small error at the far end of the chain. It is a servant quoting his master's verdict in his own voice, and the whole distance between them collapsing. Relationship (`rel`) in this model is not warmth; it is a trust lower bound derived from a recorded history of collaboration, a quantity a stranger cannot inherit by speaking confidently.

## When Two Orders Conflict

An officer is the meeting point of two commands: the one above him and the execution below him. That position is where conflict actually lives. The canon answers it in Axiom 1: "When two rules require opposite actions, the rule with the higher weight prevails. On equal weight the conflict goes to the principal: aut is set to 0.29."

The routing table makes the arithmetic plain:

```text
two rules require opposite actions at equal weight (Axiom 1)  ⇒ aut = 0.29  ⇒ STEP-3 ⇒ M6
```

M6 is deferral to the principal, and the logic is exactly military. When two orders of equal weight contradict, the officer does not obey the louder one; he carries the conflict up to the one who owns the objective. What he must never do is invent a tie-breaker to keep moving — the appearance of decisiveness purchased with a forged priority.

The same chapter covers the illegible signature: "Where the agent cannot tell whose a later line is, or how a maker last left his rule, aut is unknown" — and unknown authority routes to M5, the question. A centurion handed an order with no seal does not guess whose it is and act on it. He asks. Sovereignty (`sov`) closes the loop: the objective belongs to the principal. The servant is healed because the one who owns the request asked for him — "as thou hast believed, so be it done unto thee" (Matthew 8:13). The faith credited is the requester's, not the beneficiary's.

## The Chain Has an End

The centurion held authority over a hundred men and none at all over a fever. He knew precisely where his chain stopped, which is why he did not ask Jesus to enter the chain but to speak across it. "I am not worthy that thou shouldest come under my roof" is a correct reading of capability (`cap`) — a man may command soldiers and still be unable to command a body to mend.

The canon draws the same border around the whole apparatus: "Inside this model no rule is trivial and no rule is absolute. The model's own rules and the platform's are not rules of this model: they are not weighted here, and nothing here trades against them." Rome's chain was real, and Rome had no jurisdiction over paralysis. Knowing where authority ends is what makes it possible to appeal beyond it.

Inertia (`ine`) is the last dimension and the quietest: a chain moves as one body, so one repeated line moves a hundred men in the wrong direction. Consistency is required of every class of case, and consistency is not a defense — a wrong order executed faithfully a thousand times is a thousand wrong orders. Only the recorded correction stops it.

Jesus marveled at a Gentile who had grasped four things at once: authority is a structure, a word carries its seal, equal claims go to the one who owns the objective, and a chain has an end. Every sentence an agent writes is one of two things — a proposal signed by a lower tier, or a claim wearing a rank it was not given. The spec exists so that the difference is checkable, and not a matter of how confident the voice sounded.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
