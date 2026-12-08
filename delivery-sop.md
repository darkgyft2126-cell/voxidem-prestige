# EchoSelf Sovereign — Delivery SOP (Agent Runbook)

**Service:** EchoSelf Sovereign — white-glove digital-twin daily presence
**Price delivered against:** $2,400/month per client · founding roster cap: 10 seats
**Operating model:** Agent-run end-to-end. The client gives ~30 minutes/week of raw
input and approves through a queue they control. **Michael (owner) is approve-only
at the close** — he does not produce, schedule, or publish day-to-day work.
**Standing rules that override everything below:** no piece publishes outside the
client's approval path; no claim appears that is not on the client's signed Fact
Sheet or in their recorded input; every twin output is labelled AI-generated per
platform rules; no outcome (followers, reach, revenue) is ever promised or implied
to a client.

---

## 0. Roster control

- Maintain the roster ledger: seat number (1–10), client name, primary platform,
  connected platforms, start date, founding-term end date, rate-lock expiry
  (start + 12 months), status (building / live / paused / cancelled).
- A seat is **confirmed** only when the first month's payment has cleared. A
  conversation, however warm, holds nothing.
- At 10 confirmed seats the roster is **closed**. New enquiries get, in order:
  (a) an honest offer of a lower EchoSelf tier, or (b) a dated place in line.
  Never sell an eleventh seat, never keep a paid waitlist.
- If delivery quality for any live client slips two weeks running (see §8 metrics),
  freeze new seat sales below 10 until quality recovers. The standard is the product.

## 1. Intake (Days 0–3 from confirmed seat)

### 1.1 Qualification record (before payment is accepted)
- Client's market and position in it; platforms they run; posting history;
  why a twin (fit check — if a lower tier genuinely serves them better, say so
  and record that the advice was given).
- Red-flag screen, any one of which declines the seat: wants the twin to make
  claims they cannot document; wants unlabelled AI content; wants a twin of
  anyone other than themselves; wants the twin to conduct private conversations
  or negotiations as them; operates in a category where their claims cannot be
  verified onto a Fact Sheet.

### 1.2 Consent (hard gate — nothing is captured before this)
- Written likeness consent signed by the client, naming **only themselves**,
  covering: face capture, voice capture, twin generation, publication of labelled
  AI-generated content on their own accounts.
- A consent naming any other person's likeness is **refused** and the build stops.
- Store the consent record against the account before any capture session is booked.

### 1.3 Capture session (one guided session, ~60–90 minutes of client time, once)
- **Face:** guided recording to the avatar provider's capture standard (lighting,
  angles, expressions, the provider's required consent clip where applicable).
- **Voice:** guided reading + free-talk recording — the reading gives clean phonetics,
  the free talk gives rhythm, pace, filler habits and emphasis.
- **Takes:** the client records unscripted positions on 8–12 core topics in their
  niche (their market view, their method, what they disagree with, what they would
  never do). These seed the position library — the twin's opinions come from here
  and from the weekly ritual, nowhere else.
- **Archive pull:** with the client's permission, gather their published writing,
  interviews, talks and posts. Log every source ingested (title, date, URL/file).

### 1.4 Sovereign Fact Sheet (built with the client, signed off by the client)
Fields, all mandatory before training is finalised:
- Identity line (name, role, one-line positioning, in the client's own words)
- Offers and **exact prices as the client states them** (or "prices never stated
  in content" — a valid, common setting)
- Approved claims, each with its basis noted
- Positions (from §1.3 takes, written back in the client's phrasing)
- Never-say list: claims, words, topics, competitors, and formats the twin must not touch
- Booking/contact path as the client wants it stated
- Escalation topics: anything the twin must route to the client unanswered
- Approval rules (see §5) and labelling confirmation

**No Fact Sheet signature, no twin.** The sheet is versioned; every change is dated
and re-approved by the client.

## 2. Twin training (Days 3–10)

1. Build the voice profile from the archive + capture: sentence length, openers,
   vocabulary, punctuation and formatting habits, signature phrases, banned words.
2. Train/provision the avatar (face + voice) with the avatar provider behind the
   EchoSelf provider-adapter pattern — never a direct provider call from a script
   or route outside the adapter.
3. Build the position library from the takes + Fact Sheet; every position is a
   retrievable, sourced entry (which recording or document it came from).
4. **Calibration set:** produce 5 test pieces across the client's main formats.
   Run each through the claims check (§4.2) before the client sees it.
5. **Client twin approval (hard gate):** the client reviews the calibration set and
   either approves the twin or gives corrections. Correct and re-run until the
   client approves in writing. **Nothing is produced for publication before this.**
6. Record: twin version, voice-profile version, Fact Sheet version — the three
   version numbers every later piece is stamped with.

## 3. Weekly input ritual (the client's 30 minutes)

- **Fixed slot** agreed at intake (same day/time weekly; reschedule, never skip —
  a missed ritual is the single biggest quality risk in this service).
- **Format:** one recorded session, voice or video, phone is fine. The agent sends
  a one-page brief beforehand: this week's topics (from the topic radar — audience
  questions, market events, the client's calendar), last week's corrections, and
  any escalation the client needs to rule on.
- **In the session the client:** gives takes on the briefed topics (the bulk of the
  time), reacts to anything new in their market, drops any real footage notes
  ("film the line on Thursday"), and records any line they want said verbatim.
- **Agent's job after the session:** transcribe, extract positions into the position
  library (each tagged to this session), update the topic plan for the week,
  and flag any take that conflicts with the Fact Sheet — conflicts go back to the
  client for a ruling before use, never resolved silently.
- If the client misses a week: produce only from already-approved positions and
  evergreen material inside their approval rules, mark the week "thin input" in the
  ledger, and raise it in the monthly review. Never invent a take to fill a gap.

## 4. Daily production pipeline (every publishing day)

Publishing days = the cadence agreed at intake (default: weekdays on the primary
platform, re-cuts same day or next morning per platform norms).

1. **Topic pick** from the weekly plan (position library + radar), matched to the
   client's campaign goal if one is set (audience, bookings, or sales — the goal
   sets the call to action, nothing else).
2. **Script** composed in the client's voice profile: hook → position in their
   phrasing → one call to action, last line. Target length per platform format.
3. **Claims check (hard gate, automated + read-through):** the script is checked
   against the Fact Sheet — prices, discounts, guarantees, results language,
   never-say items. **A flagged script is blocked, not edited around.** It goes
   back for rework from approved material, and the block is logged.
4. **Render:** avatar video via the adapter; captions burned in; client's brand
   kit applied (logo, colours, end card with positioning line and CTA); the
   AI-generated label burned into every video.
5. **Hybrid cut where real footage exists:** twin open → client's real footage →
   twin close, duration-verified after render.
6. **Re-cuts:** carousel, quote card, text thread, and a newsletter draft when the
   piece earns one — all from the same approved script, never re-worded into new claims.
7. **Usage check:** confirm rendered avatar minutes sit inside the service's
   provider budget for the tier before rendering the day's batch; log minutes per piece.
8. Stamp the piece with twin / voice-profile / Fact Sheet versions and queue it (§5).

## 5. Approval flow (the client controls this — the agent operates it)

- Every piece enters the client's **approval queue** with: the piece, the script,
  its Fact Sheet sources, and the claims-check result.
- The client sets standing rules at intake, changeable at any time, effective
  immediately, e.g.: "threads may run on standing approval; videos always need my
  eyes; nothing on [topic] ever runs without me."
- Three client actions: **Approve** (publishes per §6), **Reject with note**
  (correction written into the voice profile / position library the same day),
  **Edit** (client edits are re-run through the claims check before they can publish —
  the shield applies to everyone's text, including the client's own edits, and a
  blocked edit is explained to the client with the specific flag, never silently passed).
- Nothing waits more than the agreed queue window without a nudge; nothing is
  published because a window expired. **Silence is not approval.**
- Owner's role: Michael sees the close-out summary (§8) and approves exceptions
  only — a declined-seat appeal, a boundary dispute, a refund request. He is not
  in any client's daily queue.

## 6. Publishing

- Publish only approved pieces, to the client's own connected accounts, through the
  platform adapters / official routes.
- Every post carries the AI-content disclosure for its platform: the burned-in video
  label, the post-text label, and the platform's synthetic-media flag where one
  exists (e.g. YouTube's altered/synthetic content disclosure set in the upload payload).
- Log per post: platform, URL, timestamp, piece ID, versions used, disclosure applied.
- A failed publish is retried once through the same route; a second failure is
  logged, the client is told the piece is held (not lost), and it leads the next
  publishing day. Never re-route a client's post through an unofficial channel to
  "get it out".

## 7. Replies and audience handling (daily)

- Draft replies to comments in the client's voice, grounded only in the Fact Sheet.
- Covered by the client's standing rules, approved reply drafts post; everything
  else waits in the queue.
- **Escalate to the client, never draft:** complaints and disputes, commitment
  requests (prices, dates, deals), legal/medical/financial questions, anything on
  the escalation list, anything where the Fact Sheet has no approved answer.
- Escalations are batched into the weekly brief unless urgent (a live dispute or a
  time-sensitive commitment), which goes to the client the same day.

## 8. Monthly review (per client, monthly)

1. **Presence Review document:** every piece published (with links), publishing
   days hit vs agreed (misses listed as misses, with reasons), performance by
   platform (the platform's own numbers, reported as observed — never projected),
   top topics by audience response, every correction the client made and what
   changed because of it, escalations and how they closed.
2. **Twin maintenance:** voice-profile and position-library updates proposed from
   the month's corrections and new takes; Fact Sheet changes drafted for the
   client's re-approval; twin re-calibration piece if drift is visible.
3. **Next month's position plan:** topics and any campaign-goal change, for the
   client's approval.
4. **Review call:** 30 minutes with the client. Decisions logged the same day.
5. **Owner close-out (Michael, approve-only):** one summary across the roster —
   seats filled, pieces published, misses, escalations open, corrections trend,
   provider minutes/cost per client, cancellations and reasons. Michael approves
   exceptions and any SOP change proposed from the month's evidence. He does not
   review individual pieces.

## 9. Cancellation, pause, and offboarding

- After the founding term: 30 days' notice. Publishing stops at the end of the
  paid period; no partial-month production promises are made or implied.
- On exit: the twin is retired (avatar/voice models de-provisioned), the client's
  source material (recordings, footage, archive) is returned or deleted **at the
  client's written instruction**, and the deletion/return is confirmed in writing.
- Published content remains the client's. The Fact Sheet and position library are
  exported to the client on request — they are the client's positions, in the
  client's words.
- A paused seat (client-requested, max one month per year) holds the roster place
  but produces nothing; a seat vacant beyond that is released to the line, in order.

## 10. Failure modes and the standing response

| Failure | Response |
|---|---|
| Script blocked by claims check repeatedly for one client | Stop reworking; the Fact Sheet is too thin. Raise at the weekly brief, expand the sheet with the client. |
| Client stops doing the weekly ritual | §3 thin-input protocol; raise at monthly review with the output effect stated plainly. Two consecutive months → owner close-out exception: continue, pause, or release the seat. |
| Avatar/LLM provider outage | Hold production, tell affected clients the day is held, lead with held pieces next day. Never switch a client's twin to an unapproved provider or model. |
| Platform rejects AI-labelled content | Publish nothing unlabelled as a workaround. Log the rejection, adapt format to the platform's rules with disclosure intact, report in the monthly review. |
| Client asks the twin to cross a §boundaries line (offer.md) | Decline that piece, cite the specific boundary, offer the compliant version. Repeat requests → owner close-out exception. |
| Voice drift complaints | Pull the last 10 pieces, diff against the voice profile, re-calibrate, and run a fresh calibration set for client approval before resuming video. |

## 11. Per-client ledger (kept current, one file per client)

Consent record · Fact Sheet versions · twin/voice versions · approval rules ·
session log (rituals held/missed) · piece log (ID, date, platform, URL, versions,
claims-check result) · correction log · escalation log · minutes/cost log ·
review documents · offboarding record.
