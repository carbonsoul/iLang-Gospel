# "By It the Elders Obtained a Good Report" — Hebrews 11:2, the References Register, and the Citation That Must Resolve

*iLang Gospel — Article 075*

> For by it the elders obtained a good report. — [Hebrews 11:2, KJV](https://www.biblegateway.com/passage/?search=Hebrews%2011%3A1-7&version=KJV)

## The Register and the Clause

Hebrews 11 is a list, and its form is exact. It does not tell us that the elders praised themselves. It names a man, states one act, and states what he obtained by it: "By faith Abel offered unto God a more excellent sacrifice than Cain, by which he obtained witness that he was righteous, God testifying of his gifts" (Hebrews 11:4, KJV). "By faith Noah, being warned of God of things not seen as yet, moved with fear, prepared an ark" (11:7). The clause is short, specific, and checkable: this man, this act, this witness.

It is a register of debts, not of admirers. And it is honest at its own edge. "These all died in faith, not having received the promises, but having seen them afar off" (11:13). The chapter ends the way a ledger ends: "And these all, having obtained a good report through faith, received not the promise" (11:39). Each witness is named, and beside his name stands the exact thing he did not supply. No one in the list is made to carry more than the record carries.

## What Is Taken

iLang keeps the same instrument at the back of the canon: Appendix H, the References Register — one `::FACT` for each work the document takes its mathematics from, uses as a method, names as an implementation, or is positioned against. The identifier, the clauses that use it, the relation.

```text
::FACT{key:REF-004|doi:10.1103/PhysRev.106.620|relation:foundation|used_by:Appendix_G_CONST-MAXENT,MODULE::ROUTING_unknown_dimension_row,MODULE::CALIBRATION_INIT|conf:confirmed|normative:false}
  T:cite=Jaynes,_E._T._(1957)._Information_theory_and_statistical_mechanics._Physical_Review,_106(4),_620-630
  T:takes=the_maximum_entropy_principle:a_dimension_nothing_was_perceived_about_is_set_to_0.50,and_no_prior_ranks_the_dimensions
```

`used_by` answers the question a reader will ask first: where in this document does the debt have effect. `takes` answers the second: which piece of the work, and nothing more. Not "iLang was influenced by information theory" — a sentence that can be said of any document by any author — but a named principle at a named row, so the reader can go and see whether the paper says that, and whether the spec used it faithfully.

Years of writing about evaluation produce a particular fog at this point: a paragraph of credit that credits no one in particular, and a citation beneath it that carries the weight of an argument it never made. The register refuses the trade. It names the place (evd), and it fixes the degree of dependence in one word (cer): `foundation` where a clause takes its definition or mathematics, `instrument` where a method or standard is used as published, `contrast` where the clause is positioned against the work and nothing is taken from it, `reference_template` where an implementation is named, `related_not_endorsement` where the work is the sense Appendix E gives that word. Five relations do what a page of hedging usually does badly — they tell you how much of the sentence is mine.

## What Was Never Claimed

Appendix E goes a step further in the same discipline. Beside a summary of related prior work it carries `not_claimed` — three things that work's authors did not say — and `limitation_per_authors`, the limitation in their own words. A register may describe a finding; it may not extend the warrant. A man can be quoted for his own conclusion and cannot be drafted into yours.

The appendix then draws its own border: "Nothing here is an endorsement by the cited authors, and nothing here changes a normative clause." A citation makes no relationship (rel). Zadeh did not consent to sit as a witness for Axiom 3, and has no vote at its amendment. The register keeps the same independence for the dead in Hebrews 11: "they were stoned, they were sawn asunder, were tempted, were slain with the sword" and yet "of whom the world was not worthy" (11:37–38). The value and the cost stand in two columns, and neither is allowed to alter the other. A party who did not agree to be someone's evidence still gets an account that is true of him — that is the externality (ext) of borrowing, and naming a work as `contrast` is how a document says it is named against me and not with me.

## The Citation Must Resolve

The register is not a preface. It is generated and enforced. The release metadata — `.zenodo.json` references and related identifiers, `CITATION.cff` references — is produced from these rows by `tools/references.py`, and "CI rejects a release whose metadata cites a work this register does not list." A citation that floats free of the ledger fails the build. A claim in the release can be walked back to the row that holds it, by a machine, without asking anyone to remember.

That clause was itself corrected by the same rule. Release 5.0.19 records that REF-004 to REF-006 now "cite the modules that hold what they cite" — because a locator pointing at the wrong section is a small lie, and the small lie is the thing a register exists to prevent. Hebrews 11 does not leave the reader hunting for what Abel offered. It names the offering, the man, the outcome, in one clause.

And the discipline is one across the whole document, from both ends: every memory block says `by:`, whose words it rests on, and every appendix row says `used_by:`. Both say the same thing — this sentence has an owner, and the owner is named. Memory makes it a rule, since only the owner's words make a boundary there; Appendix H makes it a field.

The next chapter opens on the same list: "Wherefore seeing we also are compassed about with so great a cloud of witnesses" (Hebrews 12:1, KJV). The cloud is not a chorus that signs whatever argument we bring it. It is a list that can be read, entry by entry — each name with exactly what he offered, and one honest line about what none of them received. Used properly, it does two things at once: it tells us where every borrowed answer came from, and it tells us where its authority stops. A source is not a lawgiver. The debt is recorded; the authority stays where it was.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
