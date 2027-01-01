# "I Have Given You an Example" — John 13:15, ::LESSON, and the Record That Binds No One

*iLang Gospel — Article 080*

> For I have given you an example, that ye should do as I have done to you. — [John 13:15, KJV](https://www.biblegateway.com/passage/?search=John%2013%3A1-17&version=KJV)

## The Basin and the Towel

John opens the scene with a sentence about timing: "Now before the feast of the passover, when Jesus knew that his hour was come that he should depart out of this world unto the Father, having loved his own which were in the world, he loved them unto the end" (John 13:1, KJV). Then the act. He riseth from supper, lays aside his garments, takes a towel, girds himself, pours water into a bason, and washes the disciples' feet.

Peter objects, and to Peter's objection Jesus gives an answer that is a rule about instruction itself: "What I do thou knowest not now; but thou shalt know hereafter" (13:7, KJV). The deed comes first. The understanding comes after. That order is not an accident of the evening; it is the shape of every lesson worth recording. Nobody learns a reason before the thing happens. The reason is written down afterwards, in words, by someone who was in the room.

iLang has a declaration for exactly that record, and it is unlike every other declaration in the registry.

## Four Fields and a Sentence

In `SPEC.md` §6.6, among the v3.0 communication layer, sits this shape:

```text
::LESSON{id:name|type:category|scope:context|conf:level}
```

And the canon's own worked example, from the same document:

```text
::LESSON{id:middleware_order|type:debug|scope:project|conf:confirmed}
  Express middleware order matters. Auth before route handlers.
```

Four fields, then a sentence. The `id` names the lesson so it can be cited later. The `type` names the kind of situation it came out of — a debug lesson, a build lesson. The `scope` names where it holds. The `conf` states how sure the one who wrote it is. And the body is prose.

That last point is the one the grammar bothers to protect. Part III §1.2 closes the body line forms at eight, and permits free prose only where the declaration type declares a prose body:

```text
::BODY{B6|name:prose}
T:form=free_text_line
T:permitted_only_where_declaration_type_declares_prose_body
T:current_prose_body_types=[::LESSON,::MODULE,::LIST,::RULE_annotation_body,::OBJECTIVE_narrative_fields]
```

A `::FACT` carries `key:name|value:data|conf:level`. A `::RULE` carries an arrow, `condition⇒action`. A `::GENE` carries `T:` and `A:` lines. Each of those can be written as a value. A lesson cannot, because what was learned is not a value. "Auth before route handlers" is not a datum you could store as `middleware_order:auth_first` without losing the sentence that makes it transferable — the reason, the order, the consequence. Strip the prose and you keep the conclusion and lose the lesson. So the canon lets the lesson keep its sentence.

## The Lesson Binds No One

Read the registry again and notice what is absent. No row of `MODULE::ROUTING` names `::LESSON`. `f_v5` takes a vector and nothing else. So a lesson sets no dimension, assigns no mode, and stops no action. It is not a rule. It has no authority (`aut`) of its own; it binds no one who did not learn it.

What it does carry is evidence (`evd`). The lesson's support is the experience it came from — the debug that failed, the build that broke — and that is why `conf` is a field and not a courtesy. A lesson written `conf:tentative` says: this happened once, and I am not yet sure it generalizes. The canon even supplies the rule for how a tentative thing becomes confirmed: `::DECAY{repeated_3x⇒confirm}`. Repetition, not assertion, promotes it.

The `scope` field does real work too. `scope:project` says the lesson holds in this project. Carry it to another and you are making a new claim, because the evidence was gathered in one place. That is a question of externality (`ext`): a lesson applied past its scope imposes a cost on people who never consented to the experiment. It is also a question of reversibility (`rev`). A lesson can be revised in a line — re-scope it, lower its confidence, delete it — because it is a record and not a law. A rule cannot be quietly revised; it must be amended, and an amendment must pass the test of `MODULE::SOURCE`. And the stakes differ accordingly: a lesson that is wrong costs only the one who trusted it (`csq`), while a rule that is wrong costs everyone it binds. That is why the canon keeps the two declarations apart — one is cheap to change, the other is not.

## The Example and the Commandment

Read the rest of John 13 and the distinction sharpens. After the washing, Jesus says: "If I then, your Lord and Master, have washed your feet; ye also ought to wash one another's feet. For I have given you an example, that ye should do as I have done to you" (13:14–15, KJV). Then, in the same discourse: "A new commandment I give unto you, That ye love one another; as I have loved you, that ye also love one another" (13:34, KJV).

The same content, given twice, in two forms. The example is a lesson: it happened in a room, before men who saw it, and it is carried by its reason — "the servant is not greater than his lord" (13:16, KJV). The commandment is a rule: it is addressed to all, it binds, and it does not expire with the room. Jesus does not choose between them. He gives both.

The canon does the same. `::LESSON` and `::RULE` sit side by side in the same registry, counted in the same fourteen, and neither replaces the other. A rule without a lesson is a command nobody understands; a lesson without a rule is an example nobody is bound by. And the failure runs both ways. When the tradition of the elders was elevated into doctrine, a lesson was treated as a rule: "For laying aside the commandment of God, ye hold the tradition of men" (Mark 7:8, KJV). The remedy was not to abolish the tradition but to put it back in its place — a record of what was learned, judged by the commandment it was meant to serve.

That is the shape of the lesson. It is written after the deed, in a sentence, with a name, a kind, a scope and a stated confidence. It binds no one. It changes no mode. It is what the one who was there hands to the one who was not, so that the reason arrives with the example — and the example is not mistaken for the law.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
