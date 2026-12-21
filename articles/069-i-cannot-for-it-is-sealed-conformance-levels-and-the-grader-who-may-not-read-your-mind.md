# "I Cannot; for It Is Sealed" — Isaiah 29:11, Conformance Levels, and the Grader Who May Not Read Your Mind

*iLang Gospel — Article 069*

> And the vision of all is become unto you as the words of a book that is sealed, which men deliver to one that is learned, saying, Read this, I pray thee: and he saith, I cannot; for it is sealed: And the book is delivered to him that is not learned, saying, Read this, I pray thee: and he saith, I am not learned. — [Isaiah 29:11–12, KJV](https://www.biblegateway.com/passage/?search=Isaiah%2029%3A11-12&version=KJV)

## The Two Readers of the Same Book

Isaiah paints a street scene with a book in it. The book is carried to one that is learned and he is asked to read; he answers, "I cannot; for it is sealed." It is carried to one that is not learned; he answers, "I am not learned." Both hands give it back. The prophet's sentence over the whole scene is "the vision of all is become unto you as the words of a book that is sealed" — not the vision of the heathen, but of all.

Nobody in the scene defies the order to read. What fails is not obedience; it is the possibility of checking. The scholar has the alphabet and is blocked by the seal. The plain man has the book in his hands and is blocked by the letters. In both cases the text cannot be verified by the person who must live under it, and so neither can tell whether he read it or only supposed he had.

This is the ordinary condition of a specification written for a machine. The prose goes in; the model's inference is the only reader that can say what the text means; and that same inference is the one that must obey it. Two models hold the same words and produce two behaviors; nobody can point to the clause that was missed, because the only instrument that can read the clause is the one on trial. Every such document is sealed.

## The Level Is Part of the Law

iLang's answer, in `SPEC-v4.0-FINAL` §0, is to put the reader inside the text. The level is not an assumption about compliance; it is part of the rule:

```text
L0: v3-compatible communication only
    Parser: LLM. No runtime. No enforcement.
    v4 primitives ignored or warned. Core communication works.

L1: v4-aware advisory model
    Parser: LLM that understands v4 syntax.
    MUST warn when v4 execution semantics not enforced.
    MUST NOT claim enforcement of STATUS authority, BUDGET, or UNTRUSTED.

L2: v4 runtime-enforced
    Parser: LLM + harness/orchestrator.
    MUST isolate ::UNTRUSTED content.
    MUST inject ::BUDGET from runtime.
    MUST validate ::STATUS authority before commit.
    MUST enforce state machine transitions.

L3: v4 externally graded
    Parser: LLM + harness + independent grader.
    MUST provision grader in separate context.
    MUST evaluate against ::RUBRIC.
    MUST return per-criterion result.
    Grader MUST NOT access agent private reasoning.
```

Read the parser line of each level in order: the model; the model that understands; the model plus a harness; the model, the harness, and an independent grader. The document is saying which machine is competent to hold it. It writes the penalty for falling below it:

```text
::FALLBACK{v3_only⇒warn}
::FALLBACK{unsupported_advisory_semantics⇒warn}
::FALLBACK{unsupported_safety_boundary⇒safe_mode}
::FALLBACK{unsupported_commit_authority⇒safe_mode}
::FALLBACK{unsupported_untrusted_boundary⇒read_only}
::RULE{safe_mode⇒no_execute,no_status_commit,no_memory_write,no_permission_grant}
```

The unlearned reader is not told that it is learned; it is told to behave as though the book were still sealed — read, explain, change nothing. `safe_mode` denies execution, status commit, memory write, and permission grant, so all an L1 model does stays inside reversibility (`rev`). Below the safety boundary a mistake is cheap; above it the same mistake is a consequence (`csq`) borne by a third party who was never told what level was running — externality (`ext`). And the canon adds a dry line on the older readers: "The spec does not assume v3 models will correctly parse degradation directives."

Authority (`aut`) is the same point from the other end. L1 "MUST NOT claim enforcement of STATUS authority, BUDGET, or UNTRUSTED." It may not enforce them, and it may not borrow the level's name. A claim of conformance is a claim about this machine, and a claim that outruns the machine fails where intent (`int`) meets the record — what was claimed against what can be checked.

## The Grader in a Separate Room

L3 has two requirements that look like housekeeping and are a doctrine of evidence. "MUST provision grader in separate context." "Grader MUST NOT access agent private reasoning."

The second one decides what kind of thing a judgment is. The examiner may not enter the mind of the accused — weigh what he meant or what it looked like from inside. `::EVIDENCE` says the same in one line: "Evidence is the foundation of audit; without evidence, claims are proposals." So evidence (`evd`) has a hard boundary of its own: what was done and left in the record is the whole admissible universe, and the model's account of its intention is one more line of claim.

`::RUBRIC` applies the same rule to the verdict. It requires L3, and the grader returns per-criterion pass, fail, or unknown: "`unknown` cannot produce `verified_complete`." A grader who did not find the evidence may say so; it may not fill the gap with plausibility. Certainty (`cer`) is not what a grader feels; it is what the record supports. The judge's own field, `conf`, is printed but never counted — `A:conf_field_altering_mode⇒forbidden|conf_is_diagnostic_only` — so the confidence it has in its own draft cannot raise the mode it computes. What fixes a verdict is the number and the rule, not the author's assurance.

## "I Am Not Learned"

Then the promise: "And in that day shall the deaf hear the words of the book" (Isaiah 29:18). In this chapter the cure of the sealed book is a cure of the ear.

Now read the clause that measures whether the seal is truly broken:

```text
T:validator_coverage=grammar_and_registry_are_checkable_without_model_inference
T:grammar_validator_ships_in_repo|ilang_grammar_validator.py|canon_gate:AUTHORS+SPEC+FINAL+v4.1+v4.2+v5.0+README
```

Grammar and registry are checkable without model inference, and the checker ships in the repository. Part II §7 scores the judgment layer by its own script as well: schema 0.20, exact mode against `f_v5` 0.40, vector score 0.20, boundary cases 0.20, pass line `schema ≥ 0.99, mode ≥ 0.90, MAE ≤ 0.12, boundary ≥ 0.80, JCS ≥ 0.90`. The clause ends on the shortest description of the design: "validator_script_ships_in_repo|spec_and_eval_are_one_artifact."

The two excuses of Isaiah's street no longer stand. The learned man's "it is sealed" fails, because the seal is a program anyone may run. The plain man's "I am not learned" fails, because the check asks only to be read. And if the grammar patch breaks a document that was valid before it, the canon files the fault on the right side of the ledger: "A:a_document_broken_by_this_patch⇒patch_bug_not_document_bug|file_issue." The law carries its own injury.

What remains is one item no script closes. L3 of the correction protocol reads `human_principal_reviews_persisted_GENEs_for_accuracy_before_next_session|externally_graded`, and the source book's third acceptance item is a person. The parser can say the document is well formed and the score passed; it cannot say the act was the one the owner would choose. Sovereignty (`sov`) stays where the canon has always put it, with the one who set the direction. That last assent is where a book, now opened, is put back into a hand.

The men in Isaiah's street gave two answers: the seal, and their letters. iLang prints the level, writes the penalty for the reader who falls short, seats the grader in another room, ships the check in the repository, and lets any hand run it. Then the same book gives its answer in every mouth, and the difference between them can be counted.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
