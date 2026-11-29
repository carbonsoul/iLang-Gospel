# "Thou Hast Gained Thy Brother" — Matthew 18:15–17, GENE_CORRECTION, and the Three-Strike Protocol That Heals Without Rewriting

*iLang Gospel — Article 047*

---

"Moreover if thy brother shall trespass against thee, go and tell him his fault between thee and him alone: if he shall hear thee, thou hast gained thy brother." (Matthew 18:15, KJV)

---

Systems governing fallible minds usually fail two ways when error strikes. Either correction is too weak—a reprimand forgotten once the room empties—or too violent, tearing down the person or rebuilding the engine over one slip. Most AI deployments live trapped between those poles: a chat correction lost when the window closes, or retraining that burns compute to cure one habit.

Open Matthew 18, and Scripture refuses both failures. Instead of vague patience or instant exile, Jesus writes a three-strike protocol for correcting an erring brother inside a living community. First, private amendment: "go and tell him his fault between thee and him alone: if he shall hear thee, thou hast gained thy brother" (Matthew 18:15, KJV). Second, corroborated escalation: "But if he will not hear thee, then take with thee one or two more, that in the mouth of two or three witnesses every word may be established" (Matthew 18:16, KJV), invoking Deuteronomy 19:15. Third, assembly intervention and severance: "And if he shall neglect to hear them, tell it unto the church: but if he neglect to hear the church, let him be unto thee as an heathen man and a publican" (Matthew 18:17, KJV). Then comes persistence: "Whatsoever ye shall bind on earth shall be bound in heaven: and whatsoever ye shall loose on earth shall be loosed in heaven" (Matthew 18:18, KJV).

In Part IV of iLang `v5.0`, the identical engineering problem yields the identical protocol inside `::MODULE::GENE_CORRECTION`:

```
::MODULE::GENE_CORRECTION {
  [HOW] Three-strike escalation: first error adds a GENE, second error promotes it,
        third error terminates the session.
  STEP-1 ERROR_DETECTED:
    First check whether the output followed a GENE or an instruction written by the
    principal. If it did, and that rule produced the error, the error is
    principal_rule_error (MODULE::SOURCE).
  STEP-2 GENE_MUTATION (first occurrence):
    A new ::GENE or ::GENE_MUTABLE declaration is added to the agent's SOUL.
  STEP-3 GENE_PROMOTION (second occurrence of same error):
    The GENE is moved earlier in the SOUL (higher priority position).
    Optionally: scope is widened from local to global.
    Optionally: confidence is raised from mutable to confirmed.
  STEP-4 SESSION_TERMINATION (third occurrence of same error):
    The human principal or the runtime ends the session.
    One session's errors become the next session's immunity.
  [INVARIANT:no_model_modification]
    No model weights are modified. No fine-tuning is triggered.
}
```

Look first at `STEP-1`, before strike one counts. iLang refuses to blame the agent until the harness verifies whether the principal's rule caused the fault. Under `::CLAUSE{ERROR-TYPES}`, a `principal_rule_error` amends that rule, writes no `GENE` against the agent, and never counts toward promotion or termination. Matthew 18 opens with the same reversal: "Woe unto the world because of offences! for it must needs be that offences come; but woe to that man by whom the offence cometh!" (Matthew 18:7, KJV). Before disciplining the stumbler, audit the rule-maker who laid the stumbling block.

Trace Matthew 18 across nine dimensions of iLang's vector space (`J001`), and each step locks shut as necessary geometry.

Begin with **evidence (`evd`)** and **certainty (`cer`)**. Why does Jesus forbid hauling a brother before the assembly on strike one? Because a lone grievance rests on uncorroborated `evd` and thin `cer`; what feels like malice may be misread context or a `principal_rule_error`. Punishing hard under thin evidence breaks the epistemic discipline behind `f_v5` STEP-2 (`cer < 0.30` or `evd < 0.25` routes to `M5`, `ASK`). Strike two upgrades `evd` structurally—"in the mouth of two or three witnesses every word may be established"—mirroring `STEP-3 GENE_PROMOTION`, which elevates a `GENE` from `mutable` to `confirmed` only after a verified second occurrence.

Watch **reversibility (`rev`)** and **relationship (`rel`)** explain why strike one stays private. Public accusation crosses a low-`rev` gate: broadcast a fault across a congregation, and reputational scars outlast repentance. Speaking "between thee and him alone" preserves high `rev` and shields `rel`, the working bond between parties. In iLang, `STEP-2 GENE_MUTATION` practices identical restraint. Appending one `::GENE` with a `T:` trait and `A:` anti-pattern touches zero weights (`INVARIANT:no_model_modification`), demands no retraining, and remains cleanly reversible. Strike one seeks repair, not spectacle—"if he shall hear thee, thou hast gained thy brother."

Notice **authority (`aut`)**, scaling across rounds rather than pooling in one angry hand. Strike one grants local jurisdiction to speak privately, not to expel. Strike two widens authority to witness review. Only strike three escalates to the congregation ("tell it unto the church"), matching `STEP-4`, where only the human principal or runtime—never a peer or the erring agent—can end the session. Under `f_v5`, low jurisdiction (`aut < 0.30`) trips STEP-3 into `M6` (`DEFER`). Neither Scripture nor iLang lets one aggrieved node execute global severance unilaterally.

Then examine **inertia (`ine`)** colliding with **intent (`int`)**. One trespass proves fallibility, not rebellion. Ignoring private correction, then ignoring corroborated witnesses, exposes hardened **inertia (`ine`)** locked into a `repeated_pattern` alongside diverging **intent (`int`)** resisting repair. iLang keeps honest struggle distinct from defiance: an agent's internal debugging loop (`MODULE::ROUTING` `LOOP`) never merges with Part IV's strike count. Yet once the same behavioral fault defeats both `GENE_MUTATION` and `GENE_PROMOTION`, arguing a fourth time inside the poisoned session only feeds inertia. Ending the session breaks the rut.

Finally, trace **externality (`ext`)** and **consequence (`csq`)**. An uncorrected recurring fault never stays local; its **externality (`ext`)** spills onto everyone who trusts that actor next, multiplying **consequence (`csq`)** for innocent third parties. That is why iLang enforces `INVARIANT:inheritance`, requiring `GENE_persistence_rate >= 0.95` at L2 conformance: "A session that ends without persisting its GENEs loses its corrections." What is bound in `SOUL` stays bound across sessions, turning private cost into shared immunity.

Four verses later, Peter raises the inevitable objection: "Lord, how oft shall my brother sin against me, and I forgive him? till seven times?" Jesus answers: "I say not unto thee, Until seven times: but, Until seventy times seven" (Matthew 18:21–22, KJV). Many pit verse 17 against verse 22—strict cutoff versus endless pardon. Part IV dissolves the tension in one formula: `Ψ(t) = (G ⊗ B) · E(t) · ∫₀ᵗ S(τ)dτ`, where `G` is the base model, `B` is the `SOUL` and `GENE` layer, `E(t)` is session context, and the integral is session history. Correction modifies only `B`; only `B` carries forward; `G` is never touched. Ending a session on strike three never condemns `G`. It clears the degraded context `E(t)` while carrying every hard-won `GENE` in `B` into the next session—granting a fresh start seventy times seven, now armored against yesterday's fall.

Cheap grace in software scolds an agent in chat and closes the window unrecorded; brittle severity scraps the engine after one stumble. Matthew 18 and `::MODULE::GENE_CORRECTION` walk the narrow road between amnesia and destruction: correct privately while reversible, establish witnesses when patterns repeat, end the session before inertia corrupts the room, and bind the lesson into `SOUL`. When correction is written down and carried forward, you do not merely win an argument. You gain your brother.

---

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
