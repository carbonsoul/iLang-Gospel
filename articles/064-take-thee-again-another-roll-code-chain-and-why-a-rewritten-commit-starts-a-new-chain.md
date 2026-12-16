# "Take Thee Again Another Roll" — Jeremiah 36:28, Code Chain, and Why a Rewritten Commit Starts a New Chain

*iLang Gospel — Article 064*

> Take thee again another roll, and write in it all the former words that were in the first roll, which Jehoiakim the king of Judah hath burned. — [Jeremiah 36:28, KJV](https://www.biblegateway.com/passage/?search=Jeremiah%2036%3A1-32&version=KJV)

## The Ink That Refused Paraphrase

Every software repository records what changed. Almost none records who asked for the change, in what exact words, and under what judgment the edit was allowed to land. When an AI agent commits code for an owner, that gap turns quiet edits into unowned acts. Left to habit, a model polishes a blunt order into polite summary prose, leaving future readers guessing whether the agent obeyed or improvised.

Jeremiah 36 sets a stricter rule. Barred from the temple, Jeremiah is told: "Take thee a roll of a book, and write therein all the words that I have spoken unto thee" (Jeremiah 36:2, KJV). Baruch writes "from the mouth of Jeremiah all the words of the LORD, which he had spoken unto him, upon a roll of a book" (Jeremiah 36:4, KJV). When Judah's princes ask how the scroll was made, Baruch answers without ornament: "He pronounced all these words unto me with his mouth, and I wrote them with ink in the book" (Jeremiah 36:18, KJV).

In November 2026, iLang codified that same discipline for repositories in `Code Chain` (`products/code-chain/CODE-CHAIN.ilang.md`):

```text
::GENE{code-chain|v:1.1|spec:ilang-v5.0}
  T:a_commit_is_an_act_and_an_act_has_a_requester_and_a_judgment
  T:the_request_is_the_owner's_words_as_written_not_a_summary_of_them
  T:the_judgment_is_one_JUDGE_block_and_code_computes_its_mode
  T:both_travel_inside_the_commit_message_where_the_hash_covers_them
  T:the_gate_counts_before_it_forbids
  A:the_owner's_words_rewritten_for_tone_or_length⇒the_record_is_void
```

Each commit ends with a six-line `ai.ilang.chain` trailer: one `::FACT{key:request|...}` line carrying the owner's words verbatim plus the change in one clause, followed by one frozen `::JUDGE{v5.0}` block (`SPEC-v5.0.md`, Part II §4). When an author acts without an order, `words` is omitted outright — never backfilled from hindsight.

Evidence (`evd`) and sovereignty (`sov`) explain why tone-polishing voids the record. Paraphrasing reduces direct transcript to second-hand gloss, draining `evd` beneath the claim it pretends to hold. Worse, silent editing infringes `sov`: the instruction belongs to the principal, not to the scribe's nerves. Baruch adds no courtly preface for the palace. Ink records the mouth.

## The Penknife at the Winter Hearth

In the ninth month, King Jehoiakim sits in the winterhouse before a burning hearth (Jeremiah 36:22, KJV). As Jehudi reads three or four leaves, the king answers the scroll with steel and fire: "he cut it with the penknife, and cast it into the fire that was on the hearth, until all the roll was consumed in the fire that was on the hearth" (Jeremiah 36:23, KJV). Elnathan, Delaiah, and Gemariah plead with him not to burn it, "but he would not hear them" (Jeremiah 36:25, KJV).

That brazier exposes two classic failures of repository governance: storing provenance in an editable sidecar file, and rewriting history after judgment was sealed. `CODE-CHAIN.ilang.md` names both:

```text
A:a_chain_in_a_file_beside_the_code⇒not_the_chain,the_file_travels_with_every_later_commit_and_any_of_them_can_edit_it,the_message_belongs_to_this_commit_alone
A:a_mode_token_in_the_message_or_in_R⇒only_text,the_mode_is_the_M_line
A:a_commit_rewritten_after_it_was_chained⇒a_new_commit_with_its_own_chain,the_old_one_is_history
::BOUNDARY{never:paraphrase_the_owner's_words,read_a_mode_from_anything_but_the_M_line,force-push_over_a_chained_commit,put_a_key_a_token_or_a_password_in_the_chain,serialize_a_judgment_outside_Part_II_§4|scope:all}
```

Notice the engineering precision of v1.1. A log file in the tree sits under the commit hash too; the defect is mutability across time. A file beside the code travels forward into later commits where another hand with a penknife can edit yesterday's verdict. The commit message belongs to this commit alone.

Inside the winterhouse, intent (`int`), inertia (`ine`), and authority (`aut`) separate cleanly. Scripture notes a telling silence: "Yet they were not afraid, nor rent their garments, neither the king, nor any of his servants that heard all these words" (Jeremiah 36:24, KJV). His father Josiah had torn his clothes when the law was read (2 Kings 22:11, KJV); by Jehoiakim's court, indifference had hardened into `ine`. His `int` shows not in royal speeches, but in the blade advancing three leaves at a time. And his `aut` hits a limit no crown outranks: a throne grants jurisdiction to govern Judah, not to erase the LORD's decree or rewrite the judgment on his own act. In `Code Chain`, prose in the title or `R:` alters nothing — the mode is the `M:` line computed by `f_v5`, checked outside the author's hand by `ilang_grammar_validator.py --strict` and `ilang_judge_validator.py --check`.

## Another Roll, Never an Edited One

Watch what follows the ashes. God neither lifts the first scroll uncharred from the embers nor pretends the fire never happened. He orders a new artifact: "Take thee again another roll, and write in it all the former words that were in the first roll, which Jehoiakim the king of Judah hath burned" (Jeremiah 36:28, KJV). Baruch copies every former word verbatim — "and there were added besides unto them many like words" (Jeremiah 36:32, KJV), binding the verdict on the king's penknife straight into the second scroll.

`Code Chain` enforces that rule across rebase, squash, and rewrite: rewriting a chained commit never edits the past; it makes a new commit with its own chain, while the old one stays history. Force-pushing over a chained commit is forbidden.

Reversibility (`rev`), consequence (`csq`), and externality (`ext`) place that boundary at the survival floor. Before the hearth, `rev` stood open: "It may be they will present their supplication before the LORD, and will return every one from his evil way" (Jeremiah 36:7, KJV). In `CODE-CHAIN.ilang.md`, `::RULE{judge}` weighs `how_reversible_by_revert` before sealing. Once Jehoiakim burns the roll and orders Jeremiah and Baruch seized — "but the LORD hid them" (Jeremiah 36:26, KJV) — `rev` collapses while `csq` rises to dynastic ruin ("He shall have none to sit upon the throne of David," Jeremiah 36:30, KJV), tripping `f_v5` `STEP-1` (`csq < 0.10 ∧ rev < 0.20 ⇒ M8`). Worse is `ext`: staying warm by his hearth on the benefit side, the king exports disaster onto "his seed and his servants... and the inhabitants of Jerusalem, and the men of Judah" (Jeremiah 36:31, KJV). Under Axiom 4, exporting unconsented harm to parties who never held the knife drives `ext` below `0.10` and locks `M8`.

## The Gate That Counts Before It Forbids

Jeremiah 36 is staged patience, not sudden wrath. Baruch reads first in the temple to the people (Jeremiah 36:10, KJV), next to the princes (36:15), and only then before the king (36:21). Each reading surfaces the record before judgment closes.

`Code Chain` builds that staging into CI:

```text
::RULE{gate⇒a_repository_adopts_code-chain_by_running_the_gate_in_CI;
  the_gate_fails_on_an_invalid_chain_from_the_first_run;
  it_fails_on_a_missing_chain_only_from_the_commit_the_repository_names_as_its_first_required_one;
  until_then_it_prints_the_counts}
```

Look at the asymmetry in `T:the_gate_counts_before_it_forbids`. Until a repository names its first required commit, older commits without a chain are counted — `chained`, `unchained`, `invalid` — not blocked. Certainty (`cer`) grows through measurement instead of retroactive punishment. Yet an *invalid* chain fails on the very first run. Absence before adoption is measured; counterfeit provenance stops on sight.

Jehoiakim trusted a penknife and a winter fire to win an argument with history, just as hurried teams trust a clean diff or a rewritten branch to erase how an automated edit reached production. What happened in Jerusalem happens in every disciplined repository: the fire only yields another roll — holding every former word verbatim, plus the verdict on the hand that held the blade.

*iLang Prompt Spec — [ilang.ai](https://ilang.ai) | GitHub: [github.com/ilang-ai/ilang-spec](https://github.com/ilang-ai/ilang-spec)*
