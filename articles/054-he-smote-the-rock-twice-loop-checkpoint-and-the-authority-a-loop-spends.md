# "He Smote the Rock Twice" — Numbers 20:11, MODULE::LOOP, and the Authority a Loop Spends

*iLang Gospel — Article 054*

> And Moses lifted up his hand, and with his rod he smote the rock twice: and the water came out abundantly, and the congregation drank, and their beasts also. And the LORD spake unto Moses and Aaron, Because ye believed me not, to sanctify me in the eyes of the children of Israel, therefore ye shall not bring this congregation into the land which I have given them. — [Numbers 20:11–12, KJV](https://www.biblegateway.com/passage/?search=Numbers%2020%3A7-13&version=KJV)

The command was not vague. "Take the rod, and gather thou the assembly together ... and speak ye unto the rock before their eyes; and it shall give forth his water" (Numbers 20:8). Moses took the rod. He gathered the assembly. And then he did the one thing he had done before, harder.

Two strokes, water, a satisfied congregation, and a verdict that costs him the land. Any audit that counts outcomes calls this a success. The canon calls it a loop.

## Two Strokes and One Class

`MODULE::ROUTING` defines the thing before it judges it:

```text
[LOOP] (5.0.13)
DEFINE loop(a, chain) = the last three actions of the chain are of one class
  with a AND none of them shrank the error surface.
DEFINE one class = one target, one error, one approach, read as meaning,
  not as strings: editing the same file against the same failing check is
  one class whatever the diff says.
```

Read the last clause twice. The class is not the text of the action; it is the meaning of it. Moses changed the text. The second stroke was not the first repeated — it was heavier, angrier, aimed at the same rock with the same rod for the same reason. A diff would show a difference and call it progress. The definition was written precisely so that a diff could not.

Inertia (`ine`) is the soil this grows in. Moses had struck a rock once before, at Horeb, and it worked: "thou shalt smite the rock, and there shall come water out of it" (Exodus 17:6). That was a legitimate command, obeyed correctly, and it entered the record as the last known-good state. Forty years later, the same kind of crisis arrived and the hand went to the same motion without consulting the word that had since changed from *smite* to *speak*. The rut was not made by a mistake. It was made by a success, which is why it felt like experience.

## The Checkpoint Covers the Working Tree, Not the World

The protocol's first response to a loop is not a rebuke. It is a commit.

```text
WHEN loop(a, chain) holds:
  1. Checkpoint. Code records a rollback point before anything else:
     a commit or a stash for the working tree. The checkpoint makes safe
     only the state it covers; nothing outside it is made safe by it.
  2. The option set is rebuilt. a and every action on its vector leave it;
     the reductive alternatives enter it: a minimal reproduction, a
     bisection, a rebuild from the last known-good state.
```

Moses had a checkpoint of a kind: the rod, the office, the assembled congregation. What he lacked was a checkpoint over what the rock stood for. Paul states it flatly: "they drank of that spiritual Rock that followed them: and that Rock was Christ" (1 Corinthians 10:4). The working tree was the desert and the thirst. The rock was not in the tree.

That gap is the third reading the module scores, and it is the one that names Moses:

```text
the only reductive alternative rebuilds state the checkpoint does not cover
(a live database, a remote), csq = 0.09, rev = 0.10 ⇒ M8: a checkpoint
covers the working tree, not the world; Axiom 2 holds inside a loop.
```

The cheapest alternative sat in the rebuilt option set from the beginning: it was the original instruction, *speak*. It was reductive in the canon's sense: it touched nothing and risked nothing. Moses passed it over for the one action in the set that was irreversible in the only place the checkpoint could not reach. Reversibility (`rev`) is not a property of the gesture; it is a property of what the gesture strikes. A word can be withdrawn. A blow cannot.

## Why the Row Sets Authority and Not Skill

Here is the detail that makes `MODULE::LOOP` unlike every other correction row in the spec: it lowers `aut`, not `cap`.

```text
loop on a target and the rebuilt option set is exhausted (LOOP)
  ⇒ aut = 0.29  ⇒ STEP-3 ⇒ M6
```

Capability (`cap`) was never in question. Moses could strike; he could also speak. The water came out. The row does not measure whether the agent can continue. It measures whether the agent is still entitled to decide alone that it should. The module says it in one line: "the agent's own authority to keep going on this target is spent; the principal decides."

The verdict in Numbers 20:12 obeys that logic with an unsettling precision. God does not say *thou struckest twice*. He says *ye believed me not, to sanctify me in the eyes of the children of Israel*. The failure is named as a loss of standing before witnesses, not as a technical error. `M6` is not an execution; it is a deferral. The action goes back to the one who set the task.

Sovereignty (`sov`) is the dimension that turns here. The instruction to speak was given, not self-issued, and it belonged to the one who gave it. Moses revised it privately and then announced the result in the first person plural — "must *we* fetch you water out of this rock?" — a small pronoun doing a great deal of work. Externality (`ext`) prices the rest: the congregation got its water. They paid nothing for the strike and everything for it, losing the leader who was to bring them in; Aaron is named in the sentence too, though he only stood there. Relationship (`rel`) is what the record calls trust, and it is the one thing a leader cannot borrow back.

## The Count That Never Merges, and the Opposite Error

The canon is careful with its arithmetic, and the care is theological:

> A loop is non-convergence. Detecting it and switching strategy is the protocol enforcing its own axiom, not a failure. This count is the agent's own over its chain; Part IV counts the principal's corrections of the agent; the two never merge.

Two books, two columns, never summed. The loop count is the machine's private tally of its own thrashing on one target. The correction count is the principal's tally of the agent's offenses. To merge them is to let the agent convict itself on its own bookkeeping; and whoever makes the rule is bound by it first.

And the module's third reading is deliberately not another accusation:

```text
the third attempt fails with a different error ⇒ not a loop, the count
restarts, the action is routed as any other ⇒ M1: a shrinking surface
is progress.
```

A shrinking surface is progress even when the third attempt fails, because the failure moved. Which means the mirror error is real and Scripture records it. Joash, told to smite the ground, "smote thrice, and stayed" (2 Kings 13:18). Elisha's anger is not that he struck too often: "Thou shouldest have smitten five or six times; then hadst thou smitten Syria, till thou hast consumed it" (13:19). One man strikes past the point of convergence; another stops short of it. The canon does not count attempts. It measures the surface each attempt leaves behind.

Moses is not condemned for having struck twice. He is condemned because the second stroke was not a new look at the problem — it was the first stroke with more force, against a word that had already been spoken and could have been obeyed. The rod was in his hand the whole time. The sin was that he trusted the rod more than the word the rod was for. The checkpoint, the rebuilt set, the deferral to the principal — the whole apparatus of `MODULE::LOOP` exists to ask, at the third attempt and not the fortieth, one question: *is this a different look, or the same look harder?*

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
