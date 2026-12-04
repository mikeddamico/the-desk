# The Desk - Morning Show Format Amendment v0.1

**Status:** PROPOSED. Not active. It becomes selectable only when Mike merges the change that activates FINAL LOCK v1.2.9.
**Date:** December 4, 2026
**Policy id:** `morning-show-format-0.1`
**Builds on:** FINAL LOCK v1.2.8 (Reporting-Origin Amendment v0.1). It assumes that amendment is active.
**Kind:** Narrow override. It changes only the clauses listed in section 12. Owner files are not edited.

---

## 0. Summary

The Desk is a personal morning show. Each listener gets one show: a personal open and close, written for them, around shared team segments that every follower of that team hears.

- **One show per listener, not one pod per team.** The launch format stops being "one short post-event club show".
- **Team segments are shared.** Each team gets segments at a few tier lengths, written once and used by every listener who follows that team at that tier.
- **The bookends are personal.** The open, the handoffs between segments and the close are written per listener, from the segments' own material.
- **No set length.** The show is as long as the listener's teams and that day's news make it. Nothing is padded.
- **Tier allocation is a blend** of the listener's own ranking of their teams and how much happened.
- **Inside a team segment, that team is the shared object of concern**, exactly as the Character Bible describes it today. What anchors the cast in the bookends is Mike's call (section 8.3).
- **Everything stays reporting-based.** The bookends add no new facts and no new positions.

---

## 1. Mike's decisions

> "A subscriber doesn't just get a Spurs pod, they get a pod with a bespoke intro and wrap that bookend shared team segments of tiered lengths that are assembled to form a XX minute podcast and sent to each user." (Mike, December 3, 2026, Eastern time)

> "Originally, it was much more akin to TMR, with distributed per-team mini-pods. But I realized that that would be just as onerous on people, so I pivoted to the current idea of the 'personal morning show' type concept." (Mike, December 4, 2026)

Recorded with these in The Desk channel's notes, December 3, 2026: tier lengths like 8/5/3/1 minutes plus an open and close are illustrative, not fixed; the show doesn't have to be a set length; tier allocation is a blend. The wording of those three is to be checked against his messages before activation.

Under Mike's authority order these product decisions outrank the Lock. They do not by themselves change the Product Thesis, which ranks above them; section 9 drafts the matching Thesis wording for his approval.

---

## 2. Terms

- **Listener edition:** the one show a listener receives for a delivery. It is a personal open, an ordered run of team segments with handoffs between them, and a personal close.
- **Team segment:** a shared, self-contained piece of programming about one team for one delivery window, at one tier.
- **Tier:** a segment length class. Launch tiers are `long`, `medium`, `short` and `rapid`. Their target durations are configuration, not spec.
- **Bookends:** the personal open, the handoffs and the personal close. They are the only per-listener writing.
- **Delivery window:** the period a listener edition covers, normally the time since that listener's previous edition.

---

## 3. Format

1. A listener edition is: personal open, then team segments in running order with a handoff before each one after the first, then personal close.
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

For each team and delivery window, the `long` segment is planned and written first. Shorter tiers are cut from it, not written fresh, so every follower of a team hears the same facts and the same story at more or less depth. Each cut is audited on its own: a cut that drops a caveat a kept claim needs fails, as it would for any script under the Claims Policy.

### 4.3 What a segment contains

The current launch rundown becomes the `long` team segment, minus the beats that belong to the whole show:

| Current episode beat (Character Bible, Cold open and signature beats) | Under this amendment |
|---|---|
| 1. Cold open, off-mic | Moves to the personal open (section 6.1) |
| 2. Sting | Moves to the personal open |
| 3. Tully's distillation | Opens each `long` and `medium` segment |
| 4. Segments | The body of each team segment |
| 5. The wrap | Each segment ends on a recap-and-turn plus, where selected, that team's forward look (Reporting-Origin §6). The show's sign-off moves to the personal close (section 6.3) |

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

The bookends are the only per-listener writing, and the main per-listener cost.

**Inputs, and nothing else:**

- the listener's lineup for the edition: teams, tiers, running order;
- for each segment: its title line, its recap-and-turn, its forward look if any, its mood at the start and end, and the frozen claims those parts use;
- the listener's chosen form of address, if they gave one.

No per-listener evidence package is built. The bookends may use only claims already frozen for the segments they introduce. Reporting-Origin v0.1 applies in full: the bookends voice no position the segments don't already carry.

### 6.1 Personal open

The cast's cold open, the sting, then a short welcome that sets up the listener's lineup ("Spurs had the big one; the Giants are quieter"). The cold-open banter is not team-specific and may be drawn from a small shared daily pool to keep per-listener cost down; the welcome and lineup lines are written per listener.

### 6.2 Handoffs

One or two lines before each segment after the first, bridging the specific pair ("From a goal-fest at Craven Cottage to a long night in East Rutherford"). They carry the tonal turn between segments. Handoffs may name the next segment's subject but not its findings, which belong to the segment.

### 6.3 Personal close

Where things stand across the listener's teams, the single forward look worth ending on from the segments' own forward looks (Reporting-Origin §6), and the sign-off.

### 6.4 Continuity

Cross-episode callbacks in the bookends may refer only to what that listener actually received. Callbacks inside a shared segment may refer only to that team's published shared segments. Never invent a shared past.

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

### 8.3 The bookends' anchor (Mike's call, open)

The Character Bible's warmth comes from "a shared object of concern: the club". The bookends have no single club. Until Mike decides, the bookends use option A.

- **A. The listener's teams together.** The bookends treat "your teams this morning" as the shared concern: the cast is on the listener's side across every team they follow.
- **B. The listener.** The cast's concern is the listener's morning: what they need to know and feel before their day. Warmer, closer to a personal host, and nearer the "favorite AI sports personality" line Mike set aside for later.
- **C. The day in sport.** The bookends treat the day's sport as the shared object, and the listener's teams as their slice of it. Most like a broadcast show, least personal.

---

## 9. Product Thesis wording for Mike's approval

The Thesis ranks above the Lock, so this amendment cannot change it. Proposed replacements, for Mike to accept or edit:

- **§6, replace** "Because the user chooses depth per team, separate episodes remain natural. The Desk is not promising to optimize one continuous 25-minute audio block unless a future product explicitly does so." **with** "The listener chooses and ranks their teams; The Desk assembles one show from shared team segments at the tier each team earns that day, with a personal open, handoffs and close. The show has no set length."
- **§11, replace** "The feed can be personal while the media is shared." **with** "The show is personal; its team segments are shared." Keep the rest of §11: the economics still depend on many listeners sharing each team segment, and the bookends are the only per-listener generation.

---

## 10. Gates and build impact

### 10.1 What does not change

- Builds 1-2: the walking skeleton, its fixtures and `post-event-launch-v2` stay valid. A Build 1-2 post-event script is the development shape of a `long` team segment.
- Technical Architecture v1.0 stays frozen. Its `shows` table already carries scope and cadence, and its shared knowledge pool already serves several programs.

### 10.2 What needs new work before assembly is built

- **ADR-004, Listener Assembly (to be written).** The Architecture has no entity for a listener edition, a listener's lineup, a segment tier, or per-listener bookend artifacts and their audit records. An ADR must add them before Build work on assembly starts.
- **New configuration:** rundown template `team-segment-v1` (tiers and their bands) and `listener-edition-v1` (open, handoffs, close).
- **Writer inputs for bookends:** the bounded input set in section 6, as a new writer-view.

### 10.3 Acceptance tests

1. A team segment containing "earlier", "coming up", another team's name or a time of day fails self-containment.
2. A `short` cut that keeps a claim but drops the caveat that claim needs fails.
3. Two listeners following the same team at the same tier receive byte-identical segment audio.
4. A bookend line asserting a fact or position absent from the claims its segments froze fails as `originated_position` or as an unsupported fact.
5. A team with no worthwhile material in a window produces no segment, and the edition still delivers.
6. A high-consequence day for a listener's lowest-ranked team raises its tier; a quiet day for the top-ranked team can lower it.
7. A bookend callback to an edition the listener never received fails.

---

## 11. Cost note

Per listener per edition, the cost is the bookend writing and voicing only. Keeping the bookend inputs to section 6's set, and drawing cold-open banter from a shared pool, keeps that cost small. Shared segments cost once per team, per tier and per window, however many listeners hear them. This note is guidance for ADR-004, not a budget.

---

## 12. Override table

| Owner and clause | Current | Under this amendment |
|---|---|---|
| Showrunner 0.1.3 §8.1 | "The launch post-event show should normally have" one central question and one or two secondary beats | Applies to a `long` team segment. Shorter tiers select fewer beats (§4.3) |
| Showrunner 0.1.3 §14 | Launch target "a short post-event show, currently roughly 8-12 minutes" | No show-level target length; per-tier bands are configuration (§3, §4.4) |
| Showrunner 0.1.3, Launch configuration registry | `post-event-launch-v2` is the launch template | Retained for Builds 1-2; product launch adds `team-segment-v1` and `listener-edition-v1` (§10) |
| Showrunner 0.1.3 §33; Writing 0.2.3 §32; Writing Craft 0.1 §16; Evidence Package 0.2.2 §34 | Personalized per-listener programming, scripts, comprehension strategies or packages are deferred | Per-listener bookends are in scope, bounded by §6. Per-listener evidence packages stay deferred |
| Writing 0.2.3 §4.10; Writing Craft 0.1 §2 | Launch format is "short post-event analysis" | The launch format is the listener edition; post-event analysis is how a `long` team segment works on a match day |
| Writing 0.2.3 §15 | Closing synthesis at the end of the episode | Each segment ends on a recap-and-turn; the show-level synthesis moves to the personal close (§6.3) |
| Evidence Package 0.2.2 §7 | One post-match package usually covers one event and one club | Default is one team over a delivery window (§7) |
| Coverage Commissioning 0.1, Portfolio construction | "intended post-event production window" | Morning delivery window (§7) |
| Character Bible 0.1.4, Rules that bind all three; The Desk; Relationships | "The club" is the shared object of concern | Holds inside each team segment (§8.1); the bookends' anchor is §8.3 |
| Character Bible 0.1.4, Cold open and signature beats | One episode shape: cold open, sting, distillation, segments, wrap | Split between the personal open, team segments and personal close (§4.3) |
| Character Bible 0.1.4, Rules that bind all three | Cross-episode callbacks to program history | Bookends: only what that listener received; segments: that team's published segments (§6.4) |
| Technical Architecture v1.0, What this optimises for | "The first product is one short post-event football club show" | Not edited (frozen). Read under this amendment; ADR-004 records the change (§10.2) |

---

## 13. Non-changes

- Reporting-Origin v0.1 governs every word, bookends included.
- Claims, rights and attribution rules are unchanged.
- Performance & Render owns how segments and bookends are voiced and joined.
- Builds 1-2 scope, fixtures, pins and identities are unchanged.
- The `rapid` tier shape (§4.3) and the bookends' anchor (§8.3) are defaults pending review, not locked creative decisions.
