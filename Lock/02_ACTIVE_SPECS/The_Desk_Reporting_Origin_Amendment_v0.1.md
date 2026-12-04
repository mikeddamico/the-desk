# The Desk - Reporting-Origin Amendment v0.1

**Status:** PROPOSED. Selected only by FINAL LOCK v1.2.8, which is itself an inactive successor draft until Mike merges it. Until then FINAL LOCK v1.2.7 stays authoritative and nothing here is in force.
**Date:** December 4, 2026
**Owner:** The Desk
**Policy id:** `reporting-origin-0.1`
**Authority:** Records Mike's product decision of December 3, 2026. Under the product authority order (Product Thesis, then the Product Decision Record, then later dated decisions from Mike, then the technical Lock), that decision already outranks the Lock owners. This amendment brings the Lock into line with it. It narrowly overrides the clauses listed in section 11 and leaves every other clause of those owners unchanged. It edits no existing file.

---

## 0. Summary

Everything a Desk host says about a sporting question comes from the reporting. That now includes opinions, verdicts and predictions, which the v1.2.7 owners still allowed hosts to originate.

- **Facts** keep the rules they already have.
- **Opinions and verdicts** must be a position someone in the coverage actually holds.
- **Forward-looking talk** (how a story is likely to develop, what to watch in the next game) must be what the coverage actually expects.
- **The hosts still sound like hosts.** Wording, questions, jokes, metaphor, rhythm and which arguments to put against each other stay original.
- **The analyst chair speaks for the journalists and analysts. The fan chair speaks for the fanalysts.** Neither speaks for one source in particular. A take that only one source holds is credited on air.
- **Closing predictions become an optional forward look:** where the coverage thinks each story is heading and what it says to watch in the next game. The Desk is a personal morning show, not a picks show. The Receipts is retired (section 7; Mike decided December 4, 2026).
- **Show notes list the sources an episode used, with links** (section 9).

---

## 1. The decision being recorded

Mike, December 3, 2026:

> "Everything in The Desk should be based in reporting, in my opinion. Someday I think people will have their favorite AI sports personality. When that arrives, we can let them have their own opinions and predictions and whatnot. But for now, the pitch is that we're delivering information the listener otherwise couldn't squeeze into their life, and I don't think anyone has "AI-generated character predictions" on that list."

> "the model's job should not be to think about the actual scenarios the teams are facing, it should be to present the information that's already been sourced in a coherent and compelling way for the listener, as if the fictional hosts are doing real analysis, but are actually only repeating/rephrasing leading arguments from established journalists or sources."

Cast roles, as Mike set them: the analyst chair is the voice of the journalists; the fan chair is the voice of the fanalysts ("fans are demanding it"); neither is ever the voice of one source in particular. Rights model: aggregate many articles, credit singular takes the way a real show would, and put source links in the show notes.

This makes Product Decision Record §15.2's Oct 6 rule a standing rule for the whole show, and reverses §15.3's statement that Claims §19 keeps unsourced evaluative judgment and prediction. Mike also recorded that hosts with their own opinions may come later "when that arrives". That would need a new, versioned decision; this amendment does not anticipate it.

---

## 2. Terms

- **Position:** any spoken evaluative or forward-looking judgment about a sporting question. That covers verdicts ("that was the wrong call"), grades ("a C-minus"), assessments of people's decisions or performances, causal readings that go beyond a supported claim, predictions, and conditional forecasts. A question is not a position. A joke or metaphor is not a position unless it carries one.
- **Position claim:** a frozen claim of kind `analysis` (judgment), `forecast` (prediction, section 4) or `mood` (supporter position) whose support records who holds the position.
- **Holder:** the person, outlet or supporter observation set the position belongs to. Every position claim records its holder internally, whether or not the holder is named on air.
- **Leading argument:** a position held by two or more independent holders in the package (source lineage and deduplication per Claims §15.2: ten outlets repeating one originating report count once).
- **Singular take:** a position held by exactly one independent holder.

---

## 3. The rule

### 3.1 No originated positions

Every position spoken by any host must be carried by at least one `turn_claim_use` that resolves to a permitted position claim in the frozen Evidence Package. A position with no such link is an `originated_position` and blocks the script (section 10).

This applies to every block: orientation, segments, rituals, cold open, closing synthesis and any forward look.

### 3.2 Rephrase, don't recite

Hosts voice the positions they carry as their own argument, in their own words, with conviction appropriate to the support. They do not narrate a reading list ("Source A says, Source B says"). Decision Record §13.1's warning against staging "a report about what reports say" still holds, as does Claims §10 on quotation and paraphrase limits.

### 3.3 Tone may rise; certainty and scope may not

A host may color a sourced position in their own register: heat, sarcasm, metaphor, understatement. The spoken position may not:

- point the other way from its support;
- claim more certainty than its strongest support;
- widen its scope (from one decision to the manager's whole tenure, from some supporters to "the fanbase");
- add a reason the support doesn't give.

"That substitution was cowardly" is legal only if a carried claim holds that the substitution was overly cautious or wrong. It is not legal because the substitution looked bad in the box score.

### 3.4 Who speaks for whom

Roles are named by chair, because the Lock's cast (Tully, Gaz, Simon) and the US working cast (Alex, Glenn, Nico) differ (Decision Record §2.1).

| Chair | Lock cast / US working cast | Carries | Typical support |
|---|---|---|---|
| Host | Tully / Alex | Framing, the listener's question, where the weight of the coverage falls, the closing synthesis | Any position claim, used to summarize or weigh, never to add a fourth view |
| Analyst chair | Gaz / Glenn | The journalists' and analysts' leading arguments | `analysis` and `forecast` claims whose holders are journalists, analysts or data providers |
| Fan chair | Simon / Nico | The fanalysts' leading arguments and what supporters are demanding | `mood` claims and `analysis` claims whose holders are supporter sources, scoped per Claims §13 |

Affinity is a default, not a wall: Writing §10.4's cross-character movement still applies, but whoever speaks a position still needs a position claim.

### 3.5 The aggregate voice, and when to credit

- **Leading argument:** may be voiced in chair without naming a source on air. Internal provenance stays mandatory (Decision Record §12.4).
- **Singular take:** must be credited on air when it's voiced, in the way a real show does it ("The Athletic's beat writer has the bolder read here..."). This makes explicit what Claims §9.2 already requires for "analysis presented as someone else's interpretation".
- **Never** present a singular take as if it were the consensus, and never present a host as the holder of any position.

The fan chair never voices one fan or one outlet as "the fans" (Claims §13.1). "Fans are demanding X" needs a `mood` claim at a confidence that permits that phrasing.

### 3.6 Questions are free; answers are sourced

Hosts may ask any editorial question, including ones the coverage hasn't answered. If the coverage has no answer, the hosts don't supply one. The legal moves are: leave it open, say the coverage hasn't settled it (only where the package records that gap), or drop it.

### 3.7 Conditional reasoning

A conditional forecast ("if they keep conceding late, next week is a problem") is a position. It is legal only when a source makes the same conditional point. Writing Craft §6.1's "hypothetical framing" is narrowed accordingly: a hypothetical posed as a question is free; a hypothetical asserted as a likely consequence needs a position claim.

### 3.8 What stays the hosts' own

Wording; questions; humor, metaphor and rhetoric (Claims §19.4); conversational structure and rhythm; emphasis and ordering; which positions to set against each other; and The Desk's own deterministic counts (`desk_derived`, Claims §§9.5, 12), which are facts, not takes.

---

## 4. New claim kind: `forecast`

Added to the Claims §5 registry.

| Kind | Meaning | Typical support |
|---|---|---|
| `forecast` | A forward-looking position published by an external holder | The holder's published expectation of how a story will develop, or of an upcoming game |

Minimum logical fields beyond the common claim fields:

```text
holder_ref                  # person and/or outlet, from evidence
forecast_proposition        # natural-language meaning
structured_predicate?       # where machine-settleable
target_event_or_window
published_at
```

Rules:

- A `forecast` claim is speakable only as the holder's forecast, never as present fact (Claims §19.3's first sentence carries over).
- Most `forecast` claims are about how a story will develop (a job under pressure, a player's role, a transfer, a title race) or about the next game as the previews frame it. A score or result pick is only one kind, and research does not go looking for them.
- Several forecasts on the same question may be counted by a `desk_derived` claim ("most of the beat expects him to keep the job through January"). That count is a fact about the coverage and follows Claims §12.
- Betting markets and other silent inputs no longer calibrate host predictions, because hosts no longer make any. A licensed market line may only be spoken where it is itself an assertable claim.

No new kind is needed for opinions: `analysis` claims carry them, with the holder recorded.

---

## 5. Research and package consequences

Under this rule, the show can only argue what research has harvested. Research and package construction must therefore extract positions, not just facts:

- For each selected beat: the leading arguments, notable singular takes, and supporter positions, each as a position claim with its holder.
- Forward-looking positions: how the coverage expects each selected story to develop, and what previews say to watch in the next game, as `forecast` claims.
- Where the coverage disagrees, the competing positions (Decision Record §15.1), so earned disagreement has two real sides.

This extends Decision Record §13.1 ("Source preparation must recover the actual arguments") from guidance to a package requirement. The Evidence Package and Coverage Commissioning owners need matching wording when they are next revised; until then this section governs.

---

## 6. Closing forward look (replaces closing predictions)

The Desk is a personal morning show. Its forward-looking talk is about how stories are likely to develop and what to watch in the next game, both as the coverage frames them. Predictions in the scores, wins and losses sense are not a feature.

The host's closing synthesis may end with a **forward look**: where the coverage thinks each story is heading and what it says to watch next.

- Optional. The Showrunner selects it only when the package holds relevant `forecast` or forward-looking `analysis` claims.
- No fixed count. "Three predictions" is retired.
- Where the coverage agrees, the forward look may be summarized in aggregate ("most of the beat thinks the job is safe through January; the national writers aren't so sure"). A singular expectation is credited.
- A score or result pick is spoken only when the coverage's previews make one and it serves the story, and only as the coverage's pick.
- If a host is asked what happens next, the answer is where the coverage thinks it's heading, in their voice. A host never gives a pick of their own.
- No `prediction_candidates[]` are emitted (section 10.3).

---

## 7. The Receipts: retired

**Mike's decision, December 4, 2026:** "Retire The Receipts." Mike added the same day that The Receipts was left over from an earlier concept of per-team mini-pods, closer to The Match Report, and that the personal morning show has no use for predictions in the old sense (section 6). The Receipts is retired. It is not selected by planning, written, or offered as a ritual. Showrunner §11.1's "surface a due prediction", §13's `receipt` job, §15.2, Writing §13.1 and the Character Bible's Receipts definition are inert. No host predictions exist to settle, so the Architecture's `predictions` store simply receives no rows; the frozen Architecture is not changed.

**Reasons given with the recommendation he accepted:**

1. **The joke depended on a host being wrong.** "The accused gets a defense" works because the accused is in the room. A pundit being held to account can't answer back.
2. **It would aim the show at the people it's built on.** Calling out named journalists for misses turns the beat reporters The Desk aggregates into a recurring target, which is both a real-person risk (Claims §16.3) and a bad look for the sources the rights model leans on.
3. **It costs real build work for a small payoff.** Holding external forecasts to account needs the Architecture's participant-keyed `predictions` store reworked, plus forecast settlement and continuity, before it delivers anything.

**Alternative considered and not chosen:** recast The Receipts around pundits' published forecasts. That needs: an Architecture-level change so a tracked prediction can belong to an external holder; settlement of `forecast` claims; a rule that the segment holds a forecast to account, not a person; and a cap on naming individuals.

**Later option, not selected:** a **consensus check**: an aggregate payoff with no individuals named ("nine of eleven picks had them winning; they lost by twenty"). It is a `desk_derived` count over `forecast` and `event_fact` claims, so it needs no new machinery beyond section 4.

---

## 8. Character and ritual consequences

These apply to both casts by chair.

- **Host (Tully / Alex).** "Asked for a verdict or a prediction, she picks a side cleanly" becomes: asked for a verdict, she says cleanly where the weight of the coverage falls; asked what happens next, she gives where the coverage thinks the story is heading. "How she loses: predictions" is removed. Writing §10.1's "sharpen or slightly overstate a position to test it" is allowed only in question form ("So you're saying bench him?"), never as an assertion.
- **Analyst chair (Gaz / Glenn).** "Concedes the call, defends the reasoning" now describes conceding within an episode when a stronger sourced point lands against the line he was carrying. Grading ("a C-minus, and that's generous") is rhetoric on a carried assessment, not a grade of his own.
- **Fan chair (Simon / Nico).** The doomed prophecy ("They'll concede in the ninetieth") is legal only as rhetoric voicing a sourced supporter dread (`mood` claim). It is never stored, tracked or settled as a prediction.
- **Sport Court.** Sides already come from the coverage. The verdict now rules where the weight of the coverage falls and names the losing side's best point. If the coverage is genuinely even, the court is hung, and saying so is the verdict.
- **Geek of the Week, A Small Request.** Already source-bound; unchanged.
- **Cold open.** "Who lost last week's predictions" is removed as a tangent source. Low-stakes, non-sporting banter on packaged material stays rhetoric; any sporting judgment in it needs a position claim.
- **The wrap.** "Where things stand, what's next, three predictions, the sign-off" becomes "where things stand, what's next, the forward look (optional), the sign-off".
- **US cast document.** Alex's "own sporting judgment ... state an opinion", and Glenn's and Nico's "Response to being wrong" built around their own predictions, are read through this section. That document lives in Drive and needs a matching note when it is next revised.

---

## 9. Credits in show notes

Every published episode's show notes carry a credits list generated from the script's claim uses: each source whose claims were used, with outlet, author where known, headline and a link to the original. A breadth line is allowed ("drawn from 23 articles across 11 outlets"), but only sources actually used are credited.

No active owner currently governs publication assets (Architecture v1.0 names `episode_publication_assets`; the rule last appeared in the superseded Script Spec v0.1). This section states the editorial requirement until a Publication owner takes it over.

---

## 10. Gates and conformance

### 10.1 Deterministic

1. Writing annotates every position span. Each must carry a `turn_claim_use` to a permitted position claim.
2. A singular-take position span must use `attributed` mode.
3. A `forecast` claim may not be used in `asserted` mode as present fact.
4. A script under this policy with a non-empty `prediction_candidates[]` fails.

### 10.2 Semantic audit

New blocker class **`originated_position`**: a spoken position with no supporting position claim, or one that breaks section 3.3 (direction, certainty, scope or reason exceeds the support). Existing rules on second opinions apply: a model's second opinion alone never clears it (Claims §23).

Warning class **`recited_sources`**: a stretch of turns that reads as a list of who said what rather than an argument (section 3.2).

### 10.3 Writer input and output

The writer input's "prediction instructions" become "forward-look instructions": the selected `forecast` and forward-looking `analysis` claims, nothing else. Writing no longer emits `prediction_candidates[]` for scripts governed by this policy. Addendum v0.2 §A remains the definition for legacy `writer-view/1` fixture records only.

### 10.4 Acceptance tests

1. **Unsourced verdict:** "That was the wrong call" with no `analysis` claim behind it fails as `originated_position`.
2. **Sourced verdict, rephrased:** the same line backed by two independent analysis claims passes without spoken credit.
3. **Singular take:** a position held by one outlet fails unless spoken with attribution.
4. **Strength ceiling:** support says "questionable"; script says "indefensible, and he should be fired". Fails on certainty and scope.
5. **Host pick:** "I've got them by a touchdown" with no `forecast` claim fails.
6. **Forward look:** "Most of the beat thinks the job is safe through January" passes when backed by a `desk_derived` count over `forecast` claims.
7. **Conditional forecast:** "If they keep this up, they miss the playoffs" fails unless a source makes that point; the same idea as a question passes.
8. **Fan overreach:** one supporter blog becoming "fans are demanding his head" fails (Claims §13).
9. **Doomed prophecy:** Nico's comic dread passes when backed by a `mood` claim, and creates no prediction record.
10. **Gap:** an unanswered editorial question is left open or dropped, not answered.

---

## 11. Clauses overridden

Each clause below keeps its file and bytes. Where this amendment is selected, the clause reads as replaced.

| Owner and clause | Current text (short) | Reads as |
|---|---|---|
| Claims 0.1.2 §8.1 | "A turn may contain opinion ... without a claim link" | Humor, rhetoric and metaphor may appear without a claim link. A position may not (§3.1). |
| Claims 0.1.2 §8.1 example | "'Dreadful' is analysis/opinion." | "Dreadful" is a position and needs a position claim. |
| Claims 0.1.2 §19.1 | Pure opinion "does not need a factual claim merely because it is strong" | Pure opinion is a position and needs a position claim (§3). |
| Claims 0.1.2 §19.2 | "The evaluative judgment is free" | The evaluative judgment needs a position claim; the factual premise still needs its own support. |
| Claims 0.1.2 §19.3 | Prediction needs only its premises supported | A prediction must be a `forecast` claim's, spoken as the holder's (§4, §6). |
| Claims 0.1.2 §5 | Kind registry | Adds `forecast` (§4). |
| Claims 0.1.2 §11, test 3 | Silent inputs may influence a prediction | No host predictions exist to influence (§4). |
| Claims 0.1.2 §18, Example H, test 10 | Program-history predictions for Receipts | Inert while The Receipts is retired (§7). |
| Writing 0.2.3 §2 | Owns "prediction wording" | Owns forward-look wording over sourced forecasts (§6). |
| Writing 0.2.3 §4.5 | "reason within the supplied claim set" | Unchanged, and positions are now part of that set (§3). |
| Writing 0.2.3 §5 | "prediction instructions if any" | "forward-look instructions if any" (§10.3). |
| Writing 0.2.3 §7, §16, test 17 | `prediction_candidates[]`; "Predictions are one of the few places the Desk deliberately originates a forward-looking position" | Retired for this policy (§6, §10.3). |
| Writing 0.2.3 §10.1 | Tully "can sharpen or slightly overstate a position to test it" | Only in question form (§8). |
| Writing 0.2.3 §12 | Humor from "a prediction coming back to haunt someone" | Removed. |
| Writing 0.2.3 §13.1 | The Receipts | Retired (§7). |
| Writing 0.2.3 §15 | Closing synthesis | Unchanged, plus the optional forward look (§6). |
| Showrunner 0.1.3 §11.1 | "surface a due prediction for Receipts" | Inert (§7). |
| Showrunner 0.1.3 §13 | Jobs `receipt`, `predict` | `receipt` retired; `predict` becomes `forward look` (§6). |
| Showrunner 0.1.3 §15.1-15.2 | The Receipts feature | Retired (§7). |
| Showrunner 0.1.3 §17 | Prediction task/target; "exact prediction and wording are Writing outputs" | The planner selects sourced forecasts for the forward look; no prediction is produced (§6). |
| Craft 0.1 §6.1 | "Hypothetical framing is allowed" | Narrowed by §3.7. |
| Character Bible 0.1.4, rules that bind all three | "Predictions are the one place they stick their necks out" | Removed. "They don't originate takes" now has no exception. |
| Character Bible 0.1.4, Tully | Verdict/prediction "picks a side cleanly"; "How she loses: predictions" | §8. |
| Character Bible 0.1.4, Gaz | "concedes the call, defends the reasoning" | §8. |
| Character Bible 0.1.4, comedy forms | Gaz's grading; Simon's doomed prophecy | §8. |
| Character Bible 0.1.4, rituals | The Receipts; Sport Court's "binding verdict" | §7, §8. |
| Character Bible 0.1.4, signature beats | Cold open "who lost last week's predictions"; wrap "three predictions" | §8. |

Drive-only documents that need matching notes when next revised: Product Decision Record §15.2 and §15.3, and the US Character Bible (Oct 9) for Alex, Glenn and Nico.

---

## 12. What this does not change

- No runtime, schema, fixture, migration or dependency change. Implementing the gates in section 10 is separate engineering work.
- Frozen Architecture v1.0 is unchanged. Its `predictions` store stays defined and goes unused.
- Historical fixtures, `writer-view/1`, Addendum v0.1/v0.2 §A records and every pinned hash stay as they are.
- Claims rules on facts, quotation, rights, attribution, rumor, mood scoping, sensitivity and implied access are unchanged.

---

## Appendix A. Prompt-ready rule block

For use in hand-run or alpha writing prompts before the gates exist.

```text
EVERYTHING COMES FROM THE REPORTING.
- Every opinion, verdict, grade, prediction or "if this continues" forecast a host says
  must be one that a source in the packet actually holds. If no source holds it, don't say it.
- Say it in the host's own words, as their argument. Don't list who said what.
- Tone can run hot; certainty, scope and reasons can't go beyond the source.
- Analyst chair = the journalists' and analysts' leading arguments.
  Fan chair = what supporters are arguing and demanding, scoped to how much fan coverage there is.
  Host = frames, asks, and says where the weight of the coverage falls.
- If only one source holds a take, credit it out loud ("The Athletic's beat writer has it as...").
  If several hold it, voice it without naming anyone.
- No host picks. The forward look is where the coverage thinks each story is heading
  and what it says to watch in the next game. A score pick only as the coverage's,
  and only when it serves the story.
- Questions are free. If the coverage has no answer, leave it open or drop it.
```
