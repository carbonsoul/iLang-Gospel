# "Shew Me Thy Faith Without Thy Works" — James 2:18, ::EVIDENCE, and the Artifact That Makes a Claim Auditable

*iLang Gospel — Article 073*

> Yea, a man may say, Thou hast faith, and I have works: shew me thy faith without thy works, and I will shew thee my faith by my works. — [James 2:18, KJV](https://www.biblegateway.com/passage/?search=James%202%3A14-26&version=KJV)

## The Man Who Says

James opens with a question about a sentence: "What doth it profit, my brethren, though a man say he hath faith, and have not works?" (James 2:14). The verb is *say*. The man is not accused of lying. He is asked what his sentence is worth.

Then James makes it concrete. "If a brother or sister be naked, and destitute of daily food, and one of you say unto them, Depart in peace, be ye warmed and filled; notwithstanding ye give them not those things which are needful to the body; what doth it profit?" (2:15–16). The words are kind. They are not false. They are also not clothing. The question is not whether the sentence is true but whether anything exists that a second person could go and look at.

## The Ref Is the Whole Point

iLang's `::EVIDENCE{}` declaration is that question written as a record:

```text
::EVIDENCE{id:e1|deliverable:d1|kind:file|ref:path/to/file|verified_by:@TOOL|result:pass}
::EVIDENCE{id:e3|deliverable:d3|kind:manual_check|ref:screenshot|verified_by:@GRADER|result:fail|gap:missing_error_handling}
```

Read the fields in order. `id` names the item. `deliverable` names what it answers for. `kind` says what sort of thing it is — a file, a test output, a manual check. `ref` points. `verified_by` names who looked. `result` says pass or fail, and a fail carries a `gap`.

The specification's rule is one sentence: "Each deliverable maps to one or more evidence items." Its justification is another: "Evidence is the foundation of audit; without evidence, claims are proposals."

The load-bearing field is `ref`. A claim is a sentence about the world; a `ref` is a pointer to something in the world — `path/to/file`, `test_run_42`, `screenshot`. The evidence item is not a stronger sentence. It is a sentence with an address.

James says the same thing with two imperatives: "shew me thy faith without thy works, and I will shew thee my faith by my works" (2:18). The challenge is to produce a faith with no artifact; the answer is to produce the artifact. "Shew" is the verb of `ref`. And the example is Abraham: "Was not Abraham our father justified by works, when he had offered Isaac his son upon the altar?" (2:21) — an act with a place, a son, an altar, and a knife.

## What Is Not Evidence

The canon spends four rules on things that feel like evidence and are not:

```text
::RULE{proxy_signals⇒insufficient}
  tests pass ≠ complete, unless tests cover every requirement
  manifest green ≠ complete, unless manifest covers objective
  validator pass ≠ complete, unless validator checks all requirements

::RULE{effort_not_evidence⇒reject}
  time spent, tokens consumed, rounds completed are NOT evidence

::RULE{memory_not_evidence⇒reject}
  "I remember doing X" is NOT evidence; check actual artifact

::RULE{budget_pressure_completion⇒forbidden}
  low resources CANNOT produce any form of complete
```

Each rule kills a candidate a reasonable agent would offer. Effort is the agent's own history, not the artifact. Memory is the agent's own account, and the rule says to check the actual artifact. A proxy signal measures something adjacent to the requirement, and it is insufficient exactly where coverage is incomplete. Budget pressure is a fact about the agent's resources, and it cannot make a deliverable exist.

James names the same class in one verse: "Thou believest that there is one God; thou doest well: the devils also believe, and tremble" (2:19). A correct proposition is not an artifact. The demons hold the true sentence and produce no work. Belief is a claim with good evidence behind it; it is still a claim.

## Who Looked, and What Is Missing

`verified_by` is not a formality. The declaration accepts `@TOOL` or `@GRADER`, never `@SELF`. The one who did the work is not the one who certifies it. Authority (`aut`) is a property of the verifier's standing, not of the claim's confidence; and this is Proverbs 27:2 written as a field — the mouth that did the work is not the mouth that may settle it.

A failure also has a shape. `result:fail` carries `gap:missing_error_handling` — not "failed", but failed *at this*. The gap is the name of the absent thing, and naming it is what makes the next attempt possible. The rubric adds the last clause: "`unknown` cannot produce `verified_complete`." A grader who could not find the evidence may say so; it may not fill the gap with plausibility.

The dimensions sit in these fields rather than around them. Evidence (`evd`) is the quality of what supports the claim, and the spec makes it a pointer instead of a feeling. Certainty (`cer`) is what the agent has, not what the sentence asserts; a claim stated with more certainty than the record supports is the failure DNA-2 routes to a question. Consequence (`csq`) is what a false `pass` costs the reader who acts on it. Externality (`ext`) is that reader: he never saw the work, never consented to the estimate, and inherits `complete` as a fact. Reversibility (`rev`) is the asymmetry — a claim can be withdrawn, a recorded pass cannot. Inertia (`ine`) is the habit of counting hours and tokens as though they were deliverables. Relationship (`rel`) is what a record of verified passes builds and a record of claims does not.

James closes with an image: "For as the body without the spirit is dead, so faith without works is dead also" (2:26). Read it as an engineer. The body is the artifact; the spirit is the claim that animates it. A claim without an artifact is a corpse — the shape of the thing and none of its weight. An artifact without a claim is a thing no one has asked a question of.

The canon asks for both, in order: a deliverable, then the evidence that maps to it, then a verifier who did not do the work, then a result that either passes or names its gap. "Evidence is the foundation of audit; without evidence, claims are proposals."

James's man said he had faith. He was not asked to say it louder. He was asked to shew it.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
