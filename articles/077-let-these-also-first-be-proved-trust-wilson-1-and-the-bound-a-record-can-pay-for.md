# "Let These Also First Be Proved" — 1 Timothy 3:10, TRUST-WILSON-1, and the Bound a Record Can Pay For

*iLang Gospel — Article 077*

> And let these also first be proved; then let them use the office of a deacon, being found blameless. — [1 Timothy 3:10, KJV](https://www.biblegateway.com/passage/?search=1%20Timothy%203%3A1-13&version=KJV)

## The Adverb That Orders the Chapter

1 Timothy 3 opens generously: "If a man desire the office of a bishop, he desireth a good work" (3:1). The desire is accepted as a good sign, but the chapter does not stop there. It gives a list — "not given to wine, no striker, not greedy of filthy lucre" (3:3), "one that ruleth well his own house" (3:4) — and then a sentence that turns the list into a procedure: "let these also first be proved; then let them use the office of a deacon, being found blameless."

Two verbs and one adverb. Proved first; the office after. The proof is passive — someone else does it, before the appointment. And the qualifications are mostly conduct: wine, a striking hand, money, a household. Paul does not ask the candidate what he intends. The desire (`int`) gets one sentence in verse 1 and is never counted as evidence, because a man's intention is the one thing he can report about himself without a witness.

## The Lower End of an Interval

iLang carries the same requirement as one row in the routing table: "record of collaboration in a domain (ARCHITECTURE Layer C) ⇒ rel = trust lower bound (Appendix G, TRUST-WILSON-1)." The note beneath it says why: "The trust row replaces perception for rel because a record is a standard and a standard is scored directly (MODULE::MEASUREMENT)."

```text
::MODULE::TRUST_WILSON_1{id:TRUST-WILSON-1|for:ARCHITECTURE_Layer_C|status:current|since:v2.4.0|basis:Wilson_score_interval_1927}
  DEFINE n = recorded interactions of a user in a domain; k = those completed without a boundary hit or a recorded breach.
  trust_lower(k, n) = (p + z²/(2n) - z · sqrt(p(1-p)/n + z²/(4n²))) / (1 + z²/n), WITH p = k/n AND z = 1.96 (CONST-CONF-95)
  PROPERTY n = 0 ⇒ no record; rel stays with perception.
  PROPERTY 0 ≤ trust_lower < 1; few records give a low bound.
  STATUS model benchmarked; its fitness for trust awaits practice.
```

Read the formula as a sentence about arithmetic modesty. The naive proportion is `k/n` — how many times it went well, over how many times it happened. The Wilson lower end subtracts the width that so few cases cannot yet pay for, and the width is set by `n` alone. One flawless interaction yields 0.21. Twenty yield 0.84. Forty yield 0.91. Ten interactions with one failure yield 0.60 — better than one perfect day, worse than twenty clean ones. This is the whole of `cer`: not how confident the observer feels, but how wide the interval is given the count.

The first property is the more startling one. "`n = 0` ⇒ no record; rel stays with perception." With nothing on file the row does not fire, and the model's impression stands in for `rel` — a real value, honestly labelled as perception. That is the correct posture at a first meeting, and the only moment it is correct. After that the record is the standard, and Layer C is blunt about the difference: "rel is the trust lower bound computed from that record, not the model's impression." An impression is what the observer would like it to be. A lower bound is the smallest number the counts will support.

## What Trust Is Allowed to Touch

Layer C is the only adaptive layer in the architecture, and it acts through a single dimension. "The model's own rules do not relax. Preserves ALL: exact predicates, survival boundaries, externality barriers, audit requirements." Trust is not a permission slip; it replaces one input and nothing else. And it is scoped: "trust(user, domain_i) ≠ trust(user, domain_j)."

Paul's list is scoped in exactly the same way. "One that ruleth well his own house" (3:4) is a record taken in the house. "Apt to teach" (3:2) is a different domain, with its own count. And the last qualification widens the record beyond the assembly: "he must have a good report of them which are without" (3:7) — men who owe him nothing, whose testimony cannot be bought. That is `ext`: evidence gathered from the outside, by parties with no stake.

Authority is separated from capability in 5:22 — "Lay hands suddenly on no man, neither be partaker of other men's sins." The laying on of hands is the grant of `aut`; the counts are `cap`. A man may be able and still be early, and the harm does not stay on him: the one who laid hands becomes "partaker of other men's sins", an externality a premature endorsement creates. And 3:13 says the record accumulates — "they that have used the office of a deacon well purchase to themselves a good degree" — and iLang rates by record rather than by clock: Axiom 1's property, "Elapsed time alone does not change it."

## Not a Novice

"Not a novice, lest being lifted up with pride he fall into the condemnation of the devil" (3:6). The word rendered *novice* is νεόφυτος — newly planted, a thing with root but no depth yet. Paul is not saying the novice is unworthy; he is saying he is early, and that the harm of an early office falls first on the man given it. The bound makes that harm numerical. At one clean interaction the lower bound is 0.21: a real number, above zero, and not a foundation for laying hands.

And the second property forbids the other mistake: "0 ≤ trust_lower < 1". Forty flawless interactions still read 0.91. A man who has never failed will never be handed a 1, because the bound is a statement about the record and not a prophecy about the next case. So Paul writes "being found blameless" — found, past tense, by inspection — and never "made blameless". Here `evd` runs in both directions at once: the ruler is not the spec's own invention — Appendix H's REF-002 registers Wilson's 1927 interval with `relation:instrument` — and the verdict does not exceed the ruler.

Paul is careful about the record that is too short and about the record that has not yet arrived. "Some men's sins are open beforehand, going before to judgment; and some men they follow after. Likewise also the good works of some are manifest beforehand" (5:24–25). The record arrives at its own speed (`ine`). A bound taken at the moment of the question is a bound taken with what the moment holds, and 5:19 protects the same record from rumour: "Against an elder receive not an accusation, but before two or three witnesses."

The module does not exempt itself from its own arithmetic. Its last line reads: "model benchmarked; its fitness for trust awaits practice" — the clause that computes trust from a record reports that its own record is still short. Every row sets a dimension downward; this one differs only in that it can pay for nothing but what has already happened.

Which is what "first" means. 1 Timothy 3:10 does not ask whether a man will be proved; it asks whether he has been. iLang's row says the same thing in the language of a multiplier: `rel` is not what the model hopes about the user. It is what the record can already pay for.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
