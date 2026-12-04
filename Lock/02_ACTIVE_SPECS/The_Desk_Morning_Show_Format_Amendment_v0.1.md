# The Desk - Morning Show Format Amendment v0.1

**Status:** PROPOSED. Not active. It becomes selectable only when Mike merges the change that activates FINAL LOCK v1.2.9.
**Date:** December 4, 2026
**Policy id:** `morning-show-format-0.1`
**Builds on:** FINAL LOCK v1.2.8 (Reporting-Origin Amendment v0.1). It assumes that amendment is active.
**Kind:** Narrow override. It changes only the clauses listed in section 12. Owner files are not edited.

---

## 0. Summary

The Desk is a personal morning show. Each listener gets one show: an open, handoffs and a close around shared team segments that every follower of that team hears. It is personal in which teams it covers and in what order, never in how it speaks. It doesn't hide the lineup and doesn't perform it: listeners know they paid for these teams, and the show neither pretends otherwise nor makes a point of it.

- **One show per listener, not one pod per team.** The launch format stops being "one short post-event club show".
- **Team segments are shared.** Each team gets segments at a few tier lengths, written once and used by every listener who follows that team at that tier.
- **The bookends are written for each listener's show.** The open, the handoffs between segments and the close come from the segments' own material and never address the listener (section 6.0). No two listeners are assumed to share a lineup, so nothing is planned around reusing bookends (Mike, December 4, 2026).
- **Length follows the news, within limits still to be set.** Inside those limits the show runs as long as the lineup and that day's news support, and nothing is padded. A length cap, and possibly a minimum, may later become a product promise; neither is set (Mike, December 4, 2026; section 14).
- **Tier allocation is a blend** of the listener's own ranking of their teams and how much happened.
- **Inside a team segment, that team is the shared object of concern**, exactly as the Character Bible describes it today. In the bookends, the anchor is the show itself: "we", the desk and its rundown (Mike's decision, December 4, 2026; section 8.3).
- **Everything stays reporting-based.** The bookends add no new facts and no new positions.

---

## 1. Mike's decisions

> "A subscriber doesn't just get a Spurs pod, they get a pod with a bespoke intro and wrap that bookend shared team segments of tiered lengths that are assembled to form a XX minute podcast and sent to each user." (Mike, December 3, 2026, Eastern time)

> "Originally, it was much more akin to TMR, with distributed per-team mini-pods. But I realized that that would be just as onerous on people, so I pivoted to the current idea of the 'personal morning show' type concept." (Mike, December 4, 2026)

> "I don't think there's a 'your' in the show. I think that's where it enters the uncanny valley. ... My instinct is, I don't think there's any literal second-person in the script, it's more like you've tuned into a podcast that just happens to be covering *only* the teams you care about." (Mike, December 4, 2026)

> "I still think there's room for something like 'busy morning for Spurs, Sharks, and Triestina lovers… lots to cover…' It's more about the subtle implication that this is a podcast with more than one listener." (Mike, December 4, 2026)

> "If someone is hearing this, it's because they paid for it. So there's also an overcorrection version where we try so hard to pretend it's a real show that just coincidentally happens to be covering your teams every day, that you feel it avoiding the words." (Mike, December 4, 2026)

> "So we execute the same work in tiered lengths so you can put together (numbers for illustration only) an 8/5/3/1 with open and close and have a ~20 min pod. ... But also, the show doesn't have to be a set length. It can say 'light show today, let's quickly hit our main topic' or whatever." (Mike, December 3, 2026, Eastern time, The Desk channel)

> "I do think we're going to want to set a length cap as a product promise at some point. Perhaps also a minimum length. And as I stated before, the likelihood of two people receiving the exact same lineup (which would also include a perfect match of their rank-ordering of said teams) is so unlikely I don't even think it should be considered." (Mike, December 4, 2026)

That tier allocation blends the listener's ranking with how big each team's day is (section 5) was proposed to Mike in the same conversation; it is a working default, not his decision.

Under Mike's authority order these product decisions outrank the Lock. They do not by themselves change the Product Thesis, which ranks above them; section 9 records the matching Thesis wording, which Mike accepted with the two changes above (December 4, 2026).

---

## 2. Terms

- **Listener edition:** the one show a listener receives for a delivery. It is the show open, an ordered run of team segments with handoffs between them, and the show close.
- **Lineup:** the ordered list of (team, tier, segment) in one listener edition.
- **Team segment:** a shared, self-contained piece of programming about one team for one delivery window, at one tier.
- **Tier:** a segment length class. Launch tiers are `long`, `medium`, `short` and `rapid`. Their target durations are configuration, not spec.
- **Bookends:** the show open, the handoffs and the show close. They are written for each listener edition, the only writing not shared by every follower of a team.
- **Delivery window:** the period a listener edition covers, normally the time since that listener's previous edition.

---

## 3. Format

1. A listener edition is: show open, then team segments in running order with a handoff before each one after the first, then show close.
2. Length is the sum of what is worth saying. There is no target total. A team with nothing worth saying gets no segment that day, and the open or close may say so in a clause.
3. The running order follows the tier blend (section 5), adjusted so the show doesn't jump between a grim segment and a jubilant one without a handoff that earns it.
4. Delivery is a morning show. Which days a listener receives an edition is listener configuration. Cadence is not fixed by this spec.

---

## 4. Team segments

### 4.1 Self-contained

A team segment never depends on what is played around it:

- no reference to other teams, other segments, the time of day, or the listener;
- no "as we said earlier" or "coming up";
- it starts and ends on a host line, not on music;
- the same three-chair cast appears in every segment of a show.

### 4.2 Written once, cut down

For each team and delivery window, the `long` segment is planned and written first, one turn at a time, so the running length is always known. The anchor brings it to a close as it nears its target, the way a host with a producer in their ear does, rather than the script being held to a word cap.

`medium` and `short` are cut from the `long` script, not written fresh: each keeps the long script's opening turns up to its target and ends on a fresh anchor turn that cuts in and moves the show on (Mike, December 4, 2026: "Sorry guys, would love to hear that answer, but we have to move on."). A reaction from the host who was cut off may sit under it. The cut-in stops before any "next up" line, because what comes next belongs to the lineup and is written as a handoff (section 6.2). Every follower of a team therefore hears the same facts in the same order, at more or less depth.

Each cut is audited on its own: a cut that drops a caveat a kept claim needs fails, as it would for any script under the Claims Policy.

### 4.3 What a segment contains

The current launch rundown becomes the `long` team segment, minus the beats that belong to the whole show:

| Current episode beat (Character Bible, Cold open and signature beats) | Under this amendment |
|---|---|
| 1. Cold open, off-mic | Moves to the show open (section 6.1) |
| 2. Sting | Moves to the show open |
| 3. Tully's distillation | Opens each `long` and `medium` segment |
| 4. Segments | The body of each team segment |
| 5. The wrap | Each segment ends on a recap-and-turn plus, where selected, that team's forward look (Reporting-Origin §6). The show's sign-off moves to the show close (section 6.3) |

`short` keeps the distillation and one segment. `rapid` defaults to one host giving a quick update with at most one reaction line from another chair; three chairs in under a minute sounds rushed. That `rapid` shape is a creative default and can be changed without a spec revision.

### 4.4 No padding

A segment is as long as its material earns within its tier's band. If the material is thinner than the tier, the segment runs short; it is not stretched. A team with nothing worth saying in a window produces no segment.

---

## 5. Tier allocation

Each listener's tier for each of their teams is a blend of:

- **the listener's ranking** of their teams, which sets a baseline tier; and
- **editorial consequence** for that window, which the Showrunner scores per team from the package (stakes, what changed, how much worthwhile material exists).

A big day for a low-ranked team can raise its tier; a quiet day for a top-ranked team can lower it, down to no segment. The blend's weights are configuration.

---

## 6. Bookends

The bookends are the only writing that isn't shared by every follower of a team. They are written fresh for each listener edition.

### 6.0 No address of the listener

A hard rule for the open, the handoffs and the close, and for every team segment:

- No line addresses the listener, singular or plural: no "you", "your", "your teams", "you'll want to hear", "thanks for listening", and no name or form of address.
- No line implies the show was made for one person or knows who is listening: no "the teams you follow", "picked for you", "your morning".
- The show speaks as a show: "we", meaning the desk and its rundown. "A lot to get through today, from a rough afternoon for Spurs to a goal-fest for the Rangers. We'll start with Spurs."
- Not covered by the rule: hosts addressing each other ("you're not serious, Gaz"), and the generic "you" of ordinary speech ("you could feel the nerves"), which addresses no one. A generic "you" that could be heard as aimed at the listener is rewritten.
- **Don't hide the lineup, don't perform it.** Listeners paid for this show and know why these teams are on it. The show may name the day's mix plainly ("Spurs, Sharks and Triestina this morning, lots to cover"). It never makes a point of the personalization, and it never writes around the obvious so hard that the avoidance shows (Mike, December 4, 2026).
- Allowed: the audience in the third person plural, as any show with many listeners talks about its audience ("Spurs fans had a long afternoon", "a good night to be a Sharks person"). It implies many listeners, not one (Mike, December 4, 2026).

**Seam-test variant, not yet decided.** (A) The open names the edition's whole team mix in one line ("A busy morning for Spurs, Sharks and Triestina people, and a lot to cover"). (B) The open stays general, and each fan base is named at its own segment's handoff. Both are legitimate; the seam test plays both and decides on how they sound.

**Inputs, and nothing else:**

- the lineup: teams, tiers, running order;
- for each segment: its title line, its recap-and-turn, its forward look if any, its mood at the start and end, and the frozen claims those parts use.

Nothing else about the listener is an input: no name, no preference, no history.

No per-listener evidence package is built. The bookends may use only claims already frozen for the segments they introduce. Reporting-Origin v0.1 applies in full: the bookends voice no position the segments don't already carry.

### 6.1 Show open

The cast's cold open, the sting, then the rundown in the show's own voice (section 6.0's example). The cold-open banter is not team-specific and may be drawn from a small shared daily pool; the rundown lines are written for each edition.

### 6.2 Handoffs

One or two lines before each segment after the first, bridging the specific pair ("From a goal-fest at Craven Cottage to a long night in East Rutherford"). They carry the tonal turn between segments. Handoffs may name the next segment's subject but not its findings, which belong to the segment.

### 6.3 Show close

Where things stand across the stories the show covered, the single forward look worth ending on from the segments' own forward looks (Reporting-Origin §6), and the sign-off.

### 6.4 Continuity

The bookends make no cross-episode callbacks: a callback would need the listener's history, which is not an input (section 6), so it could only be invented. Callbacks inside a shared segment may refer only to that team's published shared segments. Never invent a shared past.

---

## 7. Research and packages

- **Package scope.** The default package is one team over one delivery window (`scope_type: time_window`, Evidence Package §7). A match day still uses event scope inside that window. The Evidence Package §7 sentence "one post-match package will usually cover one resolved event and one primary club entity" stops being the expected default.
- **One package, every tier.** A team-window package feeds the `long` segment; the shorter cuts reuse its frozen claims. No tier gets its own package.
- **Production window.** Coverage Commissioning's "intended post-event production window" becomes the morning delivery window: sources must be acquirable in time for the team's segments to be ready before the earliest delivery that includes them.

---

## 8. Character and cast

### 8.1 Inside a team segment

Unchanged. That team is the shared object of concern, the fourth presence in the room, exactly as the Character Bible describes "the club". All existing rules apply per segment, including Simon's no-counterfeit-membership rule.

### 8.2 Across a show

The same cast hosts every segment of a listener's show, so the hosts cover several teams, possibly across sports, in one sitting. No host claims any team as theirs. A host may show more energy for a bigger story, but not more loyalty to one team.

### 8.3 The bookends' anchor (Mike's decision, December 4, 2026)

In the bookends the shared object is the show itself: the desk, its rundown and the stories on it. The cast speaks as "we" and works through the day's stories the way any desk works through its running order. The listener is never the object of the cast's concern and is never addressed (section 6.0). This keeps the hosts within what reporting can support: they have no relationship with the listener to perform.

---

## 9. Product Thesis wording

The listener is never addressed on air (amendment §6.0); the Thesis should say so where it describes personalization.

The Thesis ranks above the Lock, so this amendment cannot change it. Mike accepted the first two replacements on December 4, 2026, asking for two changes: leave room for a future length cap and minimum, and treat the bookends as written per listener. Both are made below. The third replacement follows from the second and is folded in for his review. All three are applied to the Thesis alongside this draft.

- **§6, replace** "Because the user chooses depth per team, separate episodes remain natural. The Desk is not promising to optimize one continuous 25-minute audio block unless a future product explicitly does so." **with** "The listener chooses and ranks their teams; The Desk assembles one show from shared team segments at the tier each team earns that day, with an open, handoffs and a close that never address the listener. Its length follows the day's news and nothing is padded; a length cap, and perhaps a minimum, may later become a product promise."
- **§11, replace** "The feed can be personal while the media is shared." **with** "The lineup is personal; the media is shared. Team segments are shared by everyone who follows a team; only the short open, handoffs and close are written for each listener, and they never address the listener." Keep the rest of §11, where the economics still depend on many listeners sharing each team segment, except one line: **replace** "This is bounded variation, not one-generation-per-user personalization." **with** "Team segments are bounded variation, not one-generation-per-user personalization; only the bookends are written per listener."

---

## 10. Gates and build impact

### 10.1 What does not change

- Builds 1-2: the walking skeleton, its fixtures and `post-event-launch-v2` stay valid. A Build 1-2 post-event script is the development shape of a `long` team segment.
- Technical Architecture v1.0 stays frozen. Its `shows` table already carries scope and cadence, and its shared knowledge pool already serves several programs.

### 10.2 What needs new work before assembly is built

- **ADR-004, Listener Assembly (to be written).** The Architecture has no entity for a listener edition, a lineup, a segment tier, or per-edition bookend artifacts and their audit records. An ADR must add them before Build work on assembly starts.
- **New configuration:** rundown template `team-segment-v1` (tiers and their bands) and `listener-edition-v1` (open, handoffs, close).
- **Writer inputs for bookends:** the bounded input set in section 6, as a new writer-view.

### 10.3 Acceptance tests

1. A team segment containing "earlier", "coming up", another team's name or a time of day fails self-containment.
2. A `short` cut that keeps a claim but drops the caveat that claim needs fails.
3. Two listeners following the same team at the same tier receive byte-identical segment audio.
4. A bookend line asserting a fact or position absent from the claims its segments froze fails as `originated_position` or as an unsupported fact.
5. A team with no worthwhile material in a window produces no segment, and the edition still delivers.
6. A high-consequence day for a listener's lowest-ranked team raises its tier; a quiet day for the top-ranked team can lower it.
7. A bookend containing a cross-episode callback fails.
8. Any line in a bookend or segment that addresses the listener ("you", "your", a name, "thanks for listening") fails as `listener_address`. A deterministic check flags every second-person word in bookends for the audit; the audit clears host-to-host and generic uses.
9. A bookend whose writer view holds any listener input beyond the lineup (a name, a preference, a history) fails.

---

## 11. Cost note

The only writing not shared by a team's followers is the bookends, written once per listener edition, so their cost grows with listeners. Keeping their inputs to section 6's set, and drawing cold-open banter from a shared pool, keeps it small. Shared segments cost once per team, per tier and per window, however many listeners hear them. This note is guidance for ADR-004, not a budget.

---

## 12. Override table

| Owner and clause | Current | Under this amendment |
|---|---|---|
| Showrunner 0.1.3 §8.1 | "The launch post-event show should normally have" one central question and one or two secondary beats | Applies to a `long` team segment. Shorter tiers select fewer beats (§4.3) |
| Showrunner 0.1.3 §14 | Launch target "a short post-event show, currently roughly 8-12 minutes" | No show-level target length yet; a cap and possibly a minimum may later be promised (§0, §14). Per-tier bands are configuration (§3, §4.4) |
| Showrunner 0.1.3, Launch configuration registry | `post-event-launch-v2` is the launch template | Retained for Builds 1-2; product launch adds `team-segment-v1` and `listener-edition-v1` (§10) |
| Showrunner 0.1.3 §33; Writing 0.2.3 §32; Writing Craft 0.1 §16; Evidence Package 0.2.2 §34 | Personalized per-listener programming, scripts, comprehension strategies or packages are deferred | Per-edition bookends are in scope, bounded by §6. Per-listener team segments and evidence packages stay deferred |
| Writing 0.2.3 §4.10; Writing Craft 0.1 §2 | Launch format is "short post-event analysis" | The launch format is the listener edition; post-event analysis is how a `long` team segment works on a match day |
| Writing 0.2.3 §15 | Closing synthesis at the end of the episode | Each segment ends on a recap-and-turn; the show-level synthesis moves to the show close (§6.3) |
| Evidence Package 0.2.2 §7 | One post-match package usually covers one event and one club | Default is one team over a delivery window (§7) |
| Coverage Commissioning 0.1, Portfolio construction | "intended post-event production window" | Morning delivery window (§7) |
| Character Bible 0.1.4, Rules that bind all three; The Desk; Relationships | "The club" is the shared object of concern | Holds inside each team segment (§8.1); the bookends' anchor is §8.3 |
| Character Bible 0.1.4, Cold open and signature beats | One episode shape: cold open, sting, distillation, segments, wrap | Split between the show open, team segments and show close (§4.3) |
| Character Bible 0.1.4, Rules that bind all three | Cross-episode callbacks to program history | Bookends: none; segments: that team's published segments (§6.4) |
| Technical Architecture v1.0, What this optimises for | "The first product is one short post-event football club show" | Not edited (frozen). Read under this amendment; ADR-004 records the change (§10.2) |

---

## 13. Non-changes

- Reporting-Origin v0.1 governs every word, bookends included.
- Claims, rights and attribution rules are unchanged.
- Performance & Render owns how segments and bookends are voiced and joined.
- Builds 1-2 scope, fixtures, pins and identities are unchanged.
- The `rapid` tier shape (§4.3) is a creative default pending review, not a locked decision.

---

## 14. Open questions

- **A minimum length against no padding.** If a minimum length becomes a product promise, a quiet news day can leave less worthwhile material than the minimum. Reporting-Origin and section 4.4 forbid filling the gap, so the two would collide. Not decided; a later decision has to say which gives way, or what else fills the time (for example, more teams from the listener's list). Raised with Mike, December 4, 2026.
