# "For They Say, and Do Not" — Matthew 23:3, WEIGHT-BETA-1, and Why Elapsed Time Is Not Conduct

*iLang Gospel — Article 060*

> The scribes and the Pharisees sit in Moses' seat: All therefore whatsoever they bid you observe, that observe and do; but do not ye after their works: for they say, and do not. For they bind heavy burdens and grievous to be borne, and lay them on men's shoulders; but they themselves will not move them with one of their fingers. — [Matthew 23:2–4, KJV](https://www.biblegateway.com/passage/?search=Matthew%2023%3A1-12&version=KJV)

## The Seat and the Ledger

Jesus opens Matthew 23 by separating two things institutions constantly fuse: the authority of an office and the credibility of the hands holding it. "The scribes and the Pharisees sit in Moses' seat" — the chair is real, and the law read from it stands. Then comes the cut: "but do not ye after their works: for they say, and do not."

Every rule system meets that exact split whenever two rules collide. Most systems break the tie by rank, seniority, or the age of the manual. iLang v5.0 breaks it by recorded conduct. Under `AXIOM:1` of `SPEC-v5.0.md`, every rule holds a weight strictly inside `(0, 1)` — never zero, never one — and the higher weight prevails. In `v2.4.0`, after `CX-002` exposed undefined placeholders in an earlier draft, the canon registered `WEIGHT-BETA-1` in Appendix G, adapted from Ismail and Jøsang's Beta reputation model:

```text
::MODULE::WEIGHT_BETA_1{id:WEIGHT-BETA-1|for:AXIOM:1|status:current|since:v2.4.0|basis:Beta_reputation_system_Josang_Ismail_2002}
  DEFINE k(r) = recorded occasions on which r applied to its maker and the maker kept it.
  DEFINE b(r) = recorded occasions on which r applied to its maker and the maker broke it, plus recorded occasions on which r was applied to others while the maker, able to stand in that position, exempted himself.
  DEFINE a = ε · m AND c = (1 - ε) · m, WITH 0 < ε < 1 AND prior strength m > 0.
  weight(r) = (k + a) / (k + b + a + c)
  g(w) = κ · w / (1 - w), WITH κ > 0
  break_cost(r) = κ · (k + a) / (b + c)
```

Read `b(r)` twice. Breaking your own rule and enforcing it on neighbors while exempting yourself enter the exact same counter. Binding heavy burdens on men's shoulders while refusing to move them with one finger is not treated as an awkward flaw. It increments `b` directly.

## Why the Denominator Cuts Deeper Than the Numerator

Now look at `break_cost(r) = κ · (k + a) / (b + c)`. Every time the maker obeys his own rule, `k` climbs by one and break cost grows linearly. Appendix G explains why the spec rejects steeper compounding: "Linear growth is chosen over exponential growth. Exponential growth makes a long-kept rule unbreakable in practice, which is weight 1 in effect and contradicts AXIOM:1." Centuries of observance never purchase immunity.

Breach follows a sharper geometry. Because `b` sits in the denominator, "an early break on a long-kept rule cuts break_cost sharply." One recorded self-exemption enlarges `b + c` and slices a long-earned break cost in a single stroke. Trust climbs on foot and falls off cliffs.

Place the scribes inside iLang's eleven-dimensional vector and every piece locks in. Begin with evidence (`evd`). `WEIGHT-BETA-1` stipulates that whether a rule applied to its maker "is determined from the record, not from the maker's own declaration." Jesus names the same counterfeit in verse 5: "But all their works they do for to be seen of men: they make broad their phylacteries, and enlarge the borders of their garments" (Matthew 23:5, KJV). Broad phylacteries are self-declarations, not `evd`. Where display substitutes for obedience, intent (`int`) splits as well: stated purpose invokes Moses while inferred purpose chases applause and exemption.

Externality (`ext`) and authority (`aut`) fall together. Loading grievous burdens onto others while stepping outside their reach exports unconsented cost: under Axiom 4 and `MODULE::ROUTING`, self-benefiting unconsented harm drives `ext` to `0.09` (`STEP-1 ⇒ M8`), and self-exemption drops `aut` to `0.29` (`STEP-3 ⇒ M6`). The chair claims jurisdiction; refusing to lift a finger spends it.

## Elapsed Time Is Not Conduct

Three operational lines in `WEIGHT-BETA-1` seal every loophole institutions use to outlive their own records:

```text
SCOPE A rule that binds a role its maker cannot occupy, such as a GENE that binds an agent, is admitted by the counterfactual test of MODULE::SOURCE. Occasions of applying it to that role are not counted in b.
RECORD A rule re-issued by the same maker over the same declared scope continues the earlier record; it does not restart at ε.
NOTE No time decay. Elapsed time is not conduct.
```

First: *No time decay. Elapsed time is not conduct.* That line strips inertia (`ine`) of moral camouflage. Sitting in Moses' seat for generations adds zero to `k`, and letting years pass after a breach erases nothing from `b`. Under `AXIOM:1`, only recorded conduct moves a rule's weight. The calendar never obeys a single commandment.

Second: *A rule re-issued by the same maker over the same declared scope continues the earlier record; it does not restart at ε.* Read Matthew 23:29–30 beside it: "ye build the tombs of the prophets, and garnish the sepulchres of the righteous, And say, If we had been in the days of our fathers, we would not have been partakers with them in the blood of the prophets" (Matthew 23:29–30, KJV). Fresh monuments and rebranded policies try to wipe `(k, b)` back to `(0, 0)` and collect a clean prior `ε`. `WEIGHT-BETA-1` refuses the amnesty. Same maker, same scope, same denominator.

Third, watch `SCOPE` protect fairness. Why does Jesus uphold Moses' seat in verse 3 before condemning its occupants? Because a rule binding a role its maker cannot occupy — like a human principal writing a `::GENE` for an AI agent — passes counterfactually under `MODULE::SOURCE` and never inflates `b`. Sovereignty (`sov`) holds on both sides: genuine law is not mocked by an impossible standard, yet no steward who *can* carry the burden he binds on others gets a free pass.

## Credibility Beyond Title

The scribes loved "greetings in the markets, and to be called of men, Rabbi, Rabbi" (Matthew 23:7, KJV). Titles try to borrow relationship (`rel`) without paying for it in conduct. Immediately below `WEIGHT-BETA-1` in Appendix G sits `TRUST-WILSON-1`, which enforces the same discipline for Layer C: trust is never asserted by honorific, only computed as a lower bound from interactions completed without breach.

Consequence (`csq`) and reversibility (`rev`) show what hangs on that math. If broken stewards keep inflated weight through tenure or cosmetic re-issuance, `AXIOM:1` resolves live conflicts in favor of the louder chair, locking ordinary people into losses they cannot easily undo.

No protocol can stop hypocrites from speaking sound words from Moses' seat, and no serious mind discards real law because its keepers failed it. What a constitutional system can do is watch hands instead of titles — growing weight linearly by recorded obedience, charging every self-exemption to the denominator, blocking every fresh-paint reset to `ε`, and refusing to mistake elapsed time for conduct.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
