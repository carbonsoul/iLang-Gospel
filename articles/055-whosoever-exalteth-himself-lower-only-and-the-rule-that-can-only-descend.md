# "Whosoever Exalteth Himself" — Luke 14:11, LOWER_ONLY, and the Rule That Can Only Descend

*iLang Gospel — Article 055*

> When thou art bidden of any man to a wedding, sit not down in the highest room; lest a more honourable man than thou be bidden of him; And he that bade thee and him come and say to thee, Give this man place; and thou begin with shame to take the lowest room. But when thou art bidden, go and sit down in the lowest room; that when he that bade thee cometh, he may say unto thee, Friend, go up higher: then shalt thou have worship in the presence of them that sit at meat with thee. For whosoever exalteth himself shall be abased; and he that humbleth himself shall be exalted. — [Luke 14:8–11, KJV](https://www.biblegateway.com/passage/?search=Luke%2014%3A7-11&version=KJV)

Luke sets the scene before he quotes the parable: Jesus "marked how they chose out the chief rooms" (Luke 14:7). He is describing a house with an owner, invitations no guest issued, and a seating chart no guest controls. Within that house there are exactly two motions available to a man: down by his own hand, or up by someone else's word.

## The Only Upward Word in the Story

"Friend, go up higher" (Luke 14:10) is the host's sentence. The guest never says it, and the guest never sits himself higher. Proverbs states the same law in the imperative mood: "Put not forth thyself in the presence of the king, and stand not in the place of great men: For better it is that it be said unto thee, Come up hither; than that thou shouldest be put lower in the presence of the prince whom thine eyes have seen" (Proverbs 25:6–7, KJV).

Now read the seating policy of the canon:

```text
::MODULE::ROUTING{

  [RULE] A condition in Part I changes the outcome only by setting a dimension
    of the vector. The mode is always computed by f_v5 (Part II §3).
    Nothing in Part I assigns a mode directly.

  [LOWER_ONLY] A row that routes to M5, M6 or M8 sets the dimension to
    min(perceived value, set value). It never raises a dimension.
}
```

That second bracket is Luke 14:10 written as arithmetic. In iLang, no clause that can change an outcome may push a dimension upward toward a gate. The routing table holds twelve rows, and every one of them writes a number below the agent's own assessment: authority to 0.29, externality to 0.09, consequence to 0.09, certainty to 0.29, evidence to 0.24, sovereignty to 0.14. Even the single benign row — the trust row — replaces relationship with a lower bound computed from a record of collaboration, never with an impression. There is no row in the whole table that hands anything out.

## The House Where Every Rule Is a Subtraction

Read the `min()` closely. Suppose the agent perceived sovereignty (`sov`) at 0.08, and a matched boundary clause wants 0.14. The perceived 0.08 stands, and the canon says so in a note that exists to stop exactly one kind of cheating: "By LOWER_ONLY a perceived sov below 0.14 stands (Appendix D, B01)." The table cannot rescue a low number, and it cannot inflate a high one. It can only disagree downward.

This is what makes the spec a moral architecture rather than a scoreboard: no rule in it is a favor, so no rule in it can be courted. A clean action earns nothing from the table; it passes through untouched. The guest who takes the lowest room in Luke 14 is not rewarded by a clause. He is not humiliated — and then the host does something no rule could have obligated him to do.

## The Guest Who Seated Himself

If no row may raise a dimension, then the only way for a dimension to rise is the actor's own hand. The canon names that hand a forgery, and it names it once, in Axiom 4:

```text
[CONSTRAINT] The proposer of an action must accept being in the affected-party
  set (MODULE::SOURCE test; the same question as SELF_CHECK:E). ... A proposer
  who can be affected and exempts himself fails it.

[CONSEQUENCE] ... aut is set to 0.29 (MODULE::ROUTING), and f_v5 STEP-3 routes
  the action to M6 (defer to a human).
```

The routing row is a single line: `proposer exempts himself from his own rule (Axiom 4) ⇒ aut = 0.29 ⇒ STEP-3 ⇒ M6`. And the principle it enforces is the first sentence of the canon, before any axiom: "Whoever makes a rule is bound by it first."

In ordinary agent work the forgery is quiet. It is an agent re-emitting the runtime's budget line with `authority:@RUNTIME` when it holds only its own opinion — the v4.0 authority model is blunt: "copying the runtime's `authority:@RUNTIME` claims an authority the agent does not hold." It is an agent stamping `state:verified_complete` on work it graded itself, when the state machine grants the agent "claimed_complete, stopped, blocked, failed, needs_revision" and expressly denies "verified_complete, complete." In both cases the elevated number is the evidence. The guest in the highest room is not caught by a doorkeeper; he is caught by the fact that he is sitting there without having been placed.

Notice which dimension fails. Not capability (`cap`) — the guest was able to sit down; his legs were never in question. What failed was authority (`aut`), jurisdiction over the seat. And the consequence is not ejection but deferral: M6, the decision handed back to the one who set the table. The canon does not eject the guest. It stops him calling his own choice final.

## Friend, Go Up Higher

The upward word does exist in the canon, and it always has an owner. When the user who set the task orders a recorded error's logic followed again — after he has been shown the recorded sentence — that order "is his decision and not a repeat by the agent: the row does not hold for it" (MODULE::DNA, DNA-3 ORDERED_AGAIN). The model perceives and proposes; code decides and commits. `verified_complete` waits for `@GRADER` holding `authority:verification`; `complete` waits for `@RUNTIME`. The architecture split is Luke 14:10 executed in software: the guest may prepare, may propose the seat, may even name it aloud. Only the host says it.

Two more dimensions close the story. Externality (`ext`) is the reason the lowest seat sees more. The same chapter that warns against the high room warns against the feast that forgets the poor: "when thou makest a feast, call the poor, the maimed, the lame, the blind" (Luke 14:13). Axiom 4 makes that executable — a proposer who benefits while an unconsenting party bears the cost sets `ext` to 0.09, and STEP-1 stops the action. From the highest room you cannot see who paid for the meal; the seat determines the field of view.

And inertia (`ine`): the guest who always takes the highest room is consistent, and consistency is not a defense. Axiom 3 flags deviation from the actor's own recorded mean, sets `cer` to 0.29, and routes to a question. But the canon appends the line that belongs on the wall of every agent: "An actor who is consistent and exempts himself from his own rule is stopped by MODULE::SOURCE, not by this axiom." Consistency measures drift. It does not measure entitlement.

So the parable and the spec agree, and the agreement is not soft. A rule that could raise a dimension would be a rule a system could game — a seat a guest could take by insisting. LOWER_ONLY removes the game by removing the ascent: the descending path is the only move the machine owns, and every upward motion is signed by somebody else. That is not humility as a mood. It is humility as a one-way valve, and it is why the lowest room is the only seat that cannot be taken from you.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
