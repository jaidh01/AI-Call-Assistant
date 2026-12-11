# Aangan Capital — LAP Qualification Voice Agent

Assignment submission for Fogteams (recruiter: Tanmay Hiremath).
Task: design, build, and test a voice AI agent that qualifies existing
Aangan Capital customers for a pre-approved Loan Against Property (LAP)
offer, before handing off to a senior loan expert.

## Contents

- `system_prompt.md` — the full system prompt, with a variable reference
  table. This is the primary deliverable.
- `testing_notes.md` — scenarios planned, what broke on first pass, and
  what changed in the prompt as a result. Fill this in as you test, not
  before — it should reflect what actually happened on real calls.
- `transcripts/` — plain-text transcripts of test calls, one file per
  call, named by scenario (e.g. `01_qualifying_garbled_english.txt`),
  paired with the call recording (`.wav`). The public Drive folder with
  all audio + transcripts + the prompt is linked below.
- `platform.md` — which platform (Retell AI / Bolna) was used, agent
  config notes (voice selected, any platform-specific settings beyond
  the system prompt itself).

## Design approach (summary)

The prompt is built around:

1. **Stage-based flow** — greeting/identification → pitch → 7-point
   eligibility checklist → disqualification / transfer / handoff gates.
   Each stage has its own exit conditions so the model doesn't need to
   infer control flow from a flat instruction list.
2. **Explicit internal state tracking** — the 7 data points plus call
   outcome are tracked as named fields (UNFILLED/FILLED) so the model
   can reason about what's still missing, rather than relying on
   conversation history alone to infer progress.
3. **Out-of-order capture** — if a customer volunteers a detail early,
   it's captured and evaluated immediately and never re-asked. This was
   explicitly required by the brief and is easy to get wrong if the
   prompt only describes a strict linear script.
4. **Hard gates before handoff** — the agent is told to verify all 7
   fields are filled and no disqualifying/transfer condition has fired
   before it's allowed to hand off, and to backfill any skipped
   questions rather than handing off with gaps.
5. **Degraded-transcript handling** — since the agent reads STT output
   rather than audio, the prompt gives explicit behavior for garbled,
   ambiguous, or self-corrected input (reflect-back-to-confirm, natural
   "didn't catch that" recovery) rather than assuming clean input.
6. **Conversational style rules** — short turns, acknowledgment before
   the next question, no back-to-back closed questions — aimed at the
   "does it sound like a person" judging criterion.

See `testing_notes.md` for what actually held up under real test calls
and what was revised.

## Status

- [x] Agent built on Retell AI / Bolna
- [x] English qualifying call tested
- [x] English disqualification calls tested (agricultural, no docs, cash income)
- [x] >75L cap handling tested
- [x] Mid-flow loan-transfer switch tested
- [x] Out-of-order field capture tested
- [x] Garbled/ambiguous transcript handling tested
- [x] Full Hindi call tested
- [x] Recordings + transcripts uploaded to Drive, link set to public
- [x] Testing notes written up

## Test calls at a glance

| # | Scenario | Language | Result | Length |
|---|---|---|---|---|
| 01 | Garbled STT, full qualification; 20-year tenure capped to 15 | English | Qualified | 3:22 |
| 02 | Clean qualification, all 7 points | English | Qualified | 2:06 |
| 03 | Agricultural property | English | Disqualified | 0:42 |
| 04 | Commercial + joint, no original documents | English | Disqualified | 1:03 |
| 05 | Cash income | English | Disqualified | 1:33 |
| 06 | Existing loan / EMI reduction | English | Transfer case | 0:52 |
| 07 | Full Hindi, first pass (pronunciation + hangup issues) | Hindi | Qualified | 2:44 |
| 08 | Full Hindi after fixes; ₹1 crore capped to ₹75 lakh | Hindi | Qualified | 2:41 |

Full per-call notes: `testing_notes.md`. Platform config: `platform.md`.

## Public links

- **Google Drive folder (recordings + transcripts + prompt):** https://drive.google.com/drive/folders/1QmB6_470M3nFyTXWKXAi17sJXRf7LrQr?usp=sharing
- **GitHub repository:** https://github.com/jaidh01/AI-Call-Assistant (subfolder `Fogteams/`)
