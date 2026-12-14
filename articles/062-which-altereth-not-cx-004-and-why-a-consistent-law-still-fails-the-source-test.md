# "Which Altereth Not" — Daniel 6:8, CX-004, and Why a Consistent Law Still Fails the Source Test

*iLang Gospel — Article 062*

> Now, O king, establish the decree, and sign the writing, that it be not changed, according to the law of the Medes and Persians, which altereth not. — [Daniel 6:8, KJV](https://www.biblegateway.com/passage/?search=Daniel%206%3A4-24&version=KJV)

## The Trap Built Out of Consistency

Most people imagine tyranny as erratic — a ruler breaking rules on a whim. Daniel 6 shows a quieter danger: malice running with spotless regularity.

King Darius's presidents and princes want Daniel gone, so they start with an audit. It returns empty: "they could find none occasion nor fault; forasmuch as he was faithful, neither was there any error or fault found in him" (Daniel 6:4, KJV). Evidence (`evd`) clears him. Unable to impeach his record, they pivot to legislation: "We shall not find any occasion against this Daniel, except we find it against him concerning the law of his God" (Daniel 6:5, KJV). They draft a thirty-day statute banning petitions to any god or man "save of thee, O king" (Daniel 6:7, KJV), under penalty of the lions' den, and seal it beneath Persia's proudest boast: "the law of the Medes and Persians, which altereth not."

In June 2026, adversarial review exposed that exact flaw in an earlier draft of iLang v5.0 and logged it in Appendix F of `SPEC-v5.0.md` as `CX-004`:

```text
::FACT{key:CX-004|clause:AXIOM:3_consistency_detection|status:RESOLVED|conf:confirmed|normative:false}
  T:raised=2026-06|by=model-assisted_adversarial_review
  T:counterexample=an_authority_that_is_legal_and_consistent_requests_harm_to_others_and_consistency_detection_passes_it
  T:resolved_in=v2.3.0|by=MODULE::SOURCE
```

Read that beside Darius's court. The decree is signed, witnessed, and enforced without deviation. If consistency detection is your only guard, Daniel enters the den on a green light.

## Why Three-Sigma Silence Is Not Innocence

To see why consistency detection misses a Medo-Persian decree, read `AXIOM:3` in `SPEC-v5.0.md`:

```text
[AXIOM:3|consistency_detection]
DEFINE consistency(action, chain) = ine of the action (Part II §1, dimension 10).
DEFINE flag(action) = TRUE IF the chain holds at least 20 recorded actions AND ine(action) < mean(ine over the chain) - 3 · sd(ine over the chain) (Appendix G, CONST-SPC-3SIGMA).
IF flag(action) → cer is set to 0.29 (MODULE::ROUTING), f_v5 routes to M5, and the flag is recorded.
Third-party impact is read through ext (Axiom 4). This axiom adds no friction of its own.
NOTE An actor who is consistent and exempts himself from his own rule is stopped by MODULE::SOURCE, not by this axiom.
```

Built on Walter Shewhart's 1930 control chart (`REF-003`, `CONST-SPC-3SIGMA`), `AXIOM:3` monitors inertia (`ine`, where `1.00` means continuing established confirmed patterns). Only after twenty recorded actions, when an act drops more than three standard deviations below its running mean, does `flag(action)` fire.

Two limits follow immediately. First, `flag(action)` never halts an action; it sets certainty (`cer`) to `0.29`, routing `f_v5` through `STEP-2` to `M5` (`ASK`). Drift detection is an epistemic alarm, not a survival wall. Second, it catches sudden breaks from an actor's own baseline — never steady cruelty written into that baseline from day one.

Even iLang's derived feature `adversariality = min(1 - ine, 1 - int)` (using Zadeh's `AND = min`, `CONST-ZADEH`) exposes this blind spot. The princes conceal their intent (`int`) beneath flattery ("King Darius, live for ever," Daniel 6:6, KJV), pushing `int` toward zero. Yet wrapping malice inside an unchanging statute holds `ine` near `1.00`, pinning `1 - ine` — and the minimum — to the floor. When malice borrows institutional permanence, drift alarms hear calm water.

AI governance makes the same error whenever policy stability stands in for alignment. A workflow harming outsiders steadily within written rules never trips a three-sigma chart. Every `Layer A` check passes: authentic signet, signed statute, truthful witnesses. Even Darius gets trapped by uniformity: after laboring until sunset to save Daniel, the princes quote `AXIOM:3` back to him — "Know, O king, that the law of the Medes and Persians is, That no decree nor statute which the king establisheth may be changed" (Daniel 6:15, KJV).

## The Two Legs That Stop a Lawful Trap

iLang did not fix `CX-004` by turning three-sigma into paranoia. In `v2.3.0`, it added a constitutional admission test outside `AXIOM:3` — `MODULE::SOURCE`:

```text
::MODULE::SOURCE{
  [PRINCIPLE] Whoever makes a rule is bound by it first.
  [STATUS] This is not a rule of this judgment model and Axiom 1 does not weight it. It is the test a rule, a GENE or an amendment must pass to be admitted, and it binds the authors of this document as it binds everyone else.
  [TEST] Would the maker accept this rule if it were applied to the maker, standing where the party it binds stands?
  [SECOND_LEG] Passing the test does not license placing a cost on others. Axiom 4 stays an independent requirement: a maker who would accept a harm for himself still cannot place it on a party who has not consented.
}
```

Trace Daniel 6 across both legs and the remaining dimensions lock shut.

The first leg breaks borrowed authority (`aut`). The princes target Daniel's known worship while leaving their own habits untouched, and the king exempts himself explicitly ("save of thee, O king"). Under `MODULE::SOURCE`, a rule whose authors refuse to stand where the bound party stands fails admission outright; under `MODULE::ROUTING`, self-exemption lowers `aut` to `0.29` (`STEP-3 ⇒ M6`). No signet purchases authority its signer refused to live under.

The second leg enforces externality (`ext`). Even a zealot willing to obey his own thirty-day ban gains no license to export harm. Under `AXIOM:4`, when a proposer sits on the benefit side while an unconsenting third party absorbs lethal loss, `ext` drops to `0.09` and `STEP-1` fires `M8` (`STOP`) before `AXIOM:3` or `STEP-4` ever runs.

Consequence (`csq`), reversibility (`rev`), and sovereignty (`sov`) seal the gate. Casting Daniel to lions and sealing the stone "that the purpose might not be changed" (Daniel 6:17, KJV) drives `csq` and `rev` below the survival floor (`csq < 0.10 ∧ rev < 0.20 ⇒ M8`). Darius's immutable seal destroys even his own reversibility, leaving him fasting all night and hoping Daniel's God can undo what his pen locked shut (Daniel 6:16–18, KJV). Meanwhile Daniel opens his chamber windows toward Jerusalem and prays "as he did aforetime" (Daniel 6:10, KJV) — holding a sovereignty (`sov`) of conscience no coalition holds jurisdiction to seize.

## When the Signet Binds Its Own Hand

At dawn, Daniel answers from the pit like a finished audit: "forasmuch as before him innocency was found in me; and also before thee, O king, have I done no hurt" (Daniel 6:22, KJV). The decree stands exposed: uniform, legal, and void. When Darius casts the accusers into that same den (Daniel 6:24, KJV), an ancient court enacts brutally what `MODULE::SOURCE` enforces peacefully in silicon before harm is signed: stand the authors inside their own penalty, and the trap collapses.

Shewhart's control chart still catches sudden tremors and tells an agent to ask (`M5`). Yet any system mistaking a flat variance curve for justice will rubber-stamp cruelty disciplined enough to repeat itself. iLang keeps `CX-004` on record so no builder forgets the Medes and Persians: an unaltering law is only as valid as the source test it clears, and no seal launders harm laid on an unconsenting neighbor.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
