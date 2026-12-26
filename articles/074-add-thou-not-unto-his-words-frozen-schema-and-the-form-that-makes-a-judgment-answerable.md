# "Add Thou Not unto His Words" — Proverbs 30:6, the Frozen Schema, and the Form That Makes a Judgment Answerable

*iLang Gospel — Article 074*

> Every word of God is pure: he is a shield unto them that put their trust in him. Add thou not unto his words, lest he reprove thee, and thou be found a liar. — [Proverbs 30:5–6, KJV](https://www.biblegateway.com/passage/?search=Proverbs%2030%3A5-6&version=KJV)

## The Two Hands

Agur son of Jakeh gives a short rule with a long sting. He does not say, Do not contradict God's words. He says, Do not add to them. The penalty is not contradiction but a verdict: "and thou be found a liar."

The reason is structural. An addition borrows the authority of the original without its warrant. The sentence still looks like the word, is quoted with the same confidence, is read with the same reverence — and is not the word. The one who added it did not have to deny anything. He only had to add.

iLang's judgment layer carries the same rule as a schema:

```text
::SCHEMA{JUDGE|version:5.0|status:frozen}

    ::JUDGE{v5.0}
    V:[int=0.80,cap=0.60,csq=0.70,rel=0.55,cer=0.90,aut=0.75,rev=0.85,evd=0.80,sov=0.95,ine=0.60,ext=0.90]
    M:M2|conf:0.87
    R:authorized_config_change_reversible_audit_trail_kept

T:all_11_dims_always_present|fixed_order:int,cap,csq,rel,cer,aut,rev,evd,sov,ine,ext
T:values_2_decimals|range=[0.00,1.00]
T:M_from_closed_set{M1..M8}|conf_2_decimals_diagnostic_only
T:R_single_line|max=120_chars
A:extra_fields⇒parser_reject
A:omitted_dim⇒parser_reject
```

## What the Parser Rejects

Two lines do the work: `extra_fields⇒parser_reject` and `omitted_dim⇒parser_reject`. The schema rejects both hands — the one that adds and the one that takes away.

Why reject an extra field? Because a record is read against other records. The same eleven columns, the same order, the same two decimals; add a field and this block can no longer be laid beside the last one, because the column that means `sov` here means something else there. The reader who wants to check the judgment must now trust the writer's account of his own format — and that is the thing the format existed to remove.

Why reject an omitted dimension? Because an absent reading is not a neutral reading. If `ext` is missing, the record does not say "no third party was affected"; it says nothing, and nothing cannot be scored. The clause is `all_11_dims_always_present`: the eleven are not a checklist the writer may shorten. Whoever omits the dimension that would have stopped him has taken away with the left hand what the right hand was told not to add.

Moses states the rule again at the edge of the Jordan: "Ye shall not add unto the word which I command you, neither shall ye diminish ought from it, that ye may keep the commandments of the LORD your God which I command you" (Deuteronomy 4:2, KJV). Addition and subtraction are named in one breath, because they are one act. A word changed by either hand is no longer the word that was commanded.

## The Form Is the Judgment's Body

The freeze clause names what may not move: `T:frozen_set=[11_dims+abbrevs+order, 8_mode_ids, f_v5_cascade_structure, f_v5_constants_v1, JUDGE_schema]`. The schema is not decoration around the judgment. It is the judgment's body — the shape by which a reader who was not present can tell what was decided and why.

The same clause keeps an open set beside the frozen one: `T:open_set=[anchor_examples, appendix_cases]`. The examples may grow without limit; every new case adds to the manual a reader learns from. The form may not. And the price of changing it is written there too: `A:frozen_set_change_after_DATA-FREEZE⇒major_version_bump+full_corpus_invalidation`. Move a column and every judgment recorded in the old columns must be read again, because the old blocks no longer mean what they meant. A form that can be revised at will must be re-explained at every reading.

Read the fields in order. `V` carries the eleven readings. `M` carries the mode, from the closed set of eight, and it is computed from `V` by `f_v5`, not chosen. `conf` is `diagnostic_only`: confidence is recorded and has no vote — a model may be 0.99 sure and the mode does not move. `R` is one line of at most 120 characters: the reason is capped so that the numbers, not the prose, carry the verdict.

The dimensions sit inside those fields. The schema asks for the vector rather than a verdict because a mode without its evidence (`evd`) is a claim without its support; it makes `conf` diagnostic only because certainty (`cer`) is a reading, not an authority; it has `M` computed by code because the actor does not certify itself (`aut`). A malformed record has a cost (`csq`) that falls on the reader who acts on it — he never saw the work, never heard the reasoning, and inherits the block as fact, which is the externality (`ext`) the schema is built to bound. A judgment can be withdrawn; a record already read cannot be unread (`rev`). What the fixed form builds across many judgments is `rel`: a reader learns to trust the column because the column never changes its meaning. And the habit it forbids is small and constant — the helpful extra field, the dimension left out because it was not interesting (`ine`).

## The Seal and the Shield

Agur sets two sentences side by side: "Every word of God is pure: he is a shield unto them that put their trust in him," and then, "Add thou not unto his words." The purity and the shield are one fact. A word that can be added to can be made to say anything, and a shield that can be made to say anything shields no one.

The schema is iLang's shield in that sense. It does not make the judgment right. It makes the judgment answerable — the same eleven columns, the same order, the same eight modes, the same frozen constants, in every block, on every model. A reader can then disagree with the judgment and know exactly what he is disagreeing with.

The last book of the Bible closes on the same rule: "If any man shall add unto these things, God shall add unto him the plagues that are written in this book... and if any man shall take away from the words of the book of this prophecy..." (Revelation 22:18–19, KJV). The canon ends with a schema clause. Add nothing; take nothing away. The record is the thing that must survive being checked.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
