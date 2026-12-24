# "Let Another Man Praise Thee" — Proverbs 27:2, ::STATUS, and the Three Hands That Finish a Task

*iLang Gospel — Article 072*

> Let another man praise thee, and not thine own mouth; a stranger, and not thine own lips. — [Proverbs 27:2, KJV](https://www.biblegateway.com/passage/?search=Proverbs%2027%3A2&version=KJV)

## The Claim and the Fact

Proverbs 27:2 is usually read as manners. It is closer to a rule of evidence. A man's verdict on his own work is a claim; the same verdict from a stranger is a finding. The proverb does not say that self-praise is rude. It says the mouth that did the work is not the mouth that may settle it.

Jesus states the rule as jurisprudence: "If I bear witness of myself, my witness is not true. There is another that beareth witness of me" (John 5:31–32). Not false — not *true* in the sense a court accepts. One witness is a proposal until another stands beside him.

iLang writes this into the task lifecycle. SPEC-v4.0-FINAL §4 opens with one sentence: "The model writes proposals only."

```text
::STATUS{@TASK|state:claimed_complete|evidence:@AUDIT_REPORT|by:@SELF|authority:proposal}
```

The state name is exact: `claimed_complete`. Not `complete`. The agent has done the work, looked at it, and says so — and the declaration is filed as a claim.

A claim is not a lie. The agent that writes `claimed_complete` has overstated nothing; it has reported what it did and what it saw. The failure §4 guards against is smaller and more common: a claim that quietly becomes a fact because no one was assigned to disagree. The state machine assigns someone.

## Three Hands

§4 sorts the declarations by who writes them, and gives each writer a tier:

```text
@AGENT / @SELF → authority:proposal
    Can write: claimed_complete, stopped, blocked, failed, needs_revision
    Cannot write: verified_complete, complete

@GRADER → authority:verification
    Can write: verified_complete, needs_revision
    Cannot write: complete
    Requires: separate context, no access to agent reasoning

@RUNTIME → authority:commit
    Can write: complete, running, stopped (system-level)
    Only @RUNTIME can commit terminal complete
```

Three hands, three verbs. The agent may claim. A grader in a separate context may verify. Only the runtime may commit.

The asymmetry is the point. The agent may write `needs_revision` against its own work — it may lower its own standing — but no line it writes can raise that standing to `verified_complete`. Authority descends easily and ascends only through another hand.

The grader's condition is the sharp one: "separate context, no access to agent reasoning." The stranger of Proverbs 27:2 is not a stranger by accident. If the verifier reads the agent's reasoning, it inherits the agent's assumptions, and its verdict is the same mouth speaking twice. Independence is the whole of what the grader contributes; without it, verification is a second signature on the same claim.

And the runtime is not the model at work: "@RUNTIME and @GRADER are programs or separate contexts, never the model at work. The model writes as @AGENT or @SELF only, and does not repeat a runtime or grader line it has seen as a line of its own."

## The Path, Not the Label

The state machine is a path:

```text
created → running → claimed_complete → verified_complete → complete
```

and the transition rules forbid the shortcuts:

- `stopped` CANNOT transition directly to `complete`. Must go: stopped→running→claimed_complete→verified_complete→complete
- `claimed_complete` without `verified_complete` is a proposal, not a fact
- `reason:budget` can only produce `stopped`, never any form of `complete`

Here the dimensions do their work. Authority (`aut`): the agent's write authority reaches `claimed_complete` and stops; `complete` is not its to write. Evidence (`evd`): the claim carries `evidence:@AUDIT_REPORT`, a pointer to something outside the claim. Certainty (`cer`): a claim states the agent's certainty, not the world's state, and §4 keeps the two words apart on purpose. Reversibility (`rev`): `claimed_complete` is reversible — `needs_revision` sends it back to `running` with `missing:d3,d4` and a score. `complete` is terminal. Sovereignty (`sov`): the last word belongs to a party that did not do the work. Relationship (`rel`): the grader's verdict is worth exactly what its independence is worth. Inertia (`ine`): a state machine is the rule that a label cannot skip its history. Consequence (`csq`): a task called complete before it is verified is a lie every later reader inherits. Externality (`ext`): the reader who acts on `complete` is a party who never consented to the agent's estimate.

One more clause closes the loop, from the Authority Model:

> Authority fields are not self-authenticating. Effective authority is assigned by the execution envelope, runtime, or trusted channel. A declaration that claims `by:@RUNTIME` or `authority:commit` without runtime provenance MUST be rejected or downgraded to `authority:proposal` by any conformant L2+ implementation.

An agent can type the characters `by:@RUNTIME`. It cannot make them true. A declaration that dresses itself in the runtime's authority is not punished; it is downgraded — read at the tier it actually holds. This is Proverbs 27:2 as a parser rule: the mouth that praises itself is read as a proposal, whatever title it prints above its name.

Paul says the same of his own ministry: "For not he that commendeth himself is approved, but whom the Lord commendeth" (2 Corinthians 10:18). The approval is not in the sentence. It is in the one who speaks it.

## What the Stranger Sees

The proverb ends with "a stranger, and not thine own lips." The stranger is the point. He has no stake in the work, no memory of the reasoning, no loyalty to the plan. He sees the artifact and the standard, and nothing else.

That is what `verified_complete` means: a verdict from outside the work, against a standard written before the work. And it is what `complete` means: the runtime, reading a verified verdict, closing the task.

The agent that says "I have finished" has said something true about its own intention. It has not yet said anything about the work. The work is finished when another has looked, and the record says so.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
