# "Whatsoever Adam Called Every Living Creature" — Genesis 2:19, Custom Entities, and the Scope of a Name

*iLang Gospel — Article 070*

> And out of the ground the LORD God formed every beast of the field, and every fowl of the air; and brought them unto Adam to see what he would call them: and whatsoever Adam called every living creature, that was the name thereof. And Adam gave names to all cattle, and to the fowl of the air, and to every beast of the field. — [Genesis 2:19–20, KJV](https://www.biblegateway.com/passage/?search=Genesis%202%3A19-20&version=KJV)

## The Second Namer

Genesis 1 records the maker naming what he made: the light Day, the darkness Night, the firmament Heaven, the dry land Earth, the gathered waters Seas. Five names, each a declaration, each standing. Then Genesis 2 brings the beasts and the fowl to Adam "to see what he would call them." The text does not say God approved the names. It says: "whatsoever Adam called every living creature, that was the name thereof."

The second namer's names stand. No prior registration, no approval, no list. The sentence itself makes them the name.

iLang's Part III §2.2 is that sentence in a specification:

```text
::REGISTRY{custom|conf:confirmed|scope:v5}
T:name_pattern=`@[A-Z][A-Z0-9_]*`
T:any_conforming_name_is_valid_without_prior_registration
T:scope=document|a_custom_entity_is_local_to_the_document_that_uses_it
T:SHOULD_be_introduced_by_`::STATE{@NAME, …}`_before_first_operational_use
T:MUST_NOT_shadow_a_Tier_1/2/3_name_with_different_semantics
A:lowercase_or_leading_digit_after_the_sigil⇒E300
A:rebinding_a_registered_name_to_foreign_semantics⇒E202_Entity_Rebinding
```

The first trait is the garden's delegation: any conforming name is valid without prior registration. The second is its boundary: scope=document. The name is valid, and the name is local. Those are not two rules in tension. They are one rule about reference. A name is usable when a reader can resolve it; a name valid everywhere would need a registry to hold it, and a name valid in one document needs only that document.

The shadow rule is the other side of the same sentence. Adam names the beasts; he does not rename the day. Had he called the light Night, the name would have been valid in his document and false everywhere else. iLang writes the penalty as an error code: E202, Entity Rebinding — a registered name bound to foreign semantics.

The block also sets an order: a custom name SHOULD be introduced by `::STATE` before its first operational use. The name is declared before it is used. Genesis 2 keeps the same order — the beast is brought, and then it is named. A name given to nothing is a word; a name given to something present is a reference.

## The Closed Registry

The registry is closed. Part III §2.1 counts it:

```text
::CLAUSE{ENTITY-COUNT|conf:confirmed|scope:v5}
T:registered_entities=22|8_core+6_external+8_role
T:role_tier_mirrors_v4.0_authority_model|system>developer>runtime>user>agent_self
```

Eight core entities always available, six external available when connected, eight role entities that carry authority. The media profile adds three, so the count stands at 25. A closed registry is what makes an open namespace safe: the registered names cannot move, so a document's own names cannot collide with them.

Twenty-two is not a round number. It is 8 + 6 + 8, and the canon defends the count with a clause: counting conventions as registered entities is count drift. A registry that grew by usage would not be a registry; it would be a habit. The amendment channel is how it grows — `::LIST` on 2026-08-11, `::EXCLUDE` on 2026-11-08, the media tier in v4.1 — each a recorded act, not an accumulation.

Resolution runs in a fixed order, and the order is a doctrine of certainty:

```text
::REGISTRY{resolution|conf:confirmed|scope:v5}
T:resolution_order=Tier1→Tier2→Tier3→document_custom→runtime_registry
T:unresolvable_name⇒E200_Entity_Not_Found
T:resolvable_but_unavailable_in_this_environment⇒E201_Unsupported_Entity
T:E201_is_recoverable|degrade_per_v4.0_§0.1_rather_than_abort
```

A name that cannot be found and a name that exists but is not here are different facts. E200 says the name is not in the order; E201 says it is, and this environment cannot reach it, so the document degrades instead of aborting. Certainty (`cer`) is not a feeling about the name; it is what the order returns.

## The Names That Address the Agent

Part III §2.3 adds the names a system prompt uses to speak about itself:

```text
::CLAUSE{IDENTITY-CONVENTION|conf:confirmed|scope:v5}
T:these_are_document_scoped_custom_entities|not_registry_additions
T:registered_count_remains_22
T:a_document_using_them_SHOULD_declare_them_via_::STATE
A:counting_conventions_as_registered_entities⇒count_drift
```

@MSG, @SYS_PROMPT, @ALL, @BOSS are conventions, not additions. The count stays 22. Counting them would be count drift — the registry would appear to grow without an amendment. @SELF is the exception that shows the rule: it is Tier 3, registered, `authority:proposal`. The agent's own name is in the registry; the message it reads is a convention.

The garden's grant has a shape. Adam's sovereignty (`sov`) is delegated: he names what is brought to him, not what God has already named. His authority (`aut`) is the document: the name stands in the sentence that records it, and nowhere else. The record is the evidence (`evd`): "whatsoever Adam called... that was the name thereof" — the name is what the record says, not what Adam meant. Intent (`int`) enters at the same point: a custom name that hides its scope asks to be read as registered. And a shadowed name is an externality (`ext`): rebinding @SELF changes what every document that uses @SELF resolves to.

The open namespace and the closed registry are one arrangement. The registry is closed so that a name in it means one thing; the namespace is open so that a document can name what it needs. Adam's names were valid because the beasts were brought to him; they were local because the day was already named. A name is a promise that a reader can resolve it, and a promise needs a boundary to be kept.

The chapter ends with a sentence that keeps the count honest: "but for Adam there was not found an help meet for him." After every name, one thing had no name yet. The registry was closed; the garden was not finished.

A name is not a private opinion. It is a reference another reader can resolve — and iLang writes the boundary that makes the reference hold.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
