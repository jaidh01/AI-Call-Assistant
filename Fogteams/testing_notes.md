# Testing Notes

All calls were real Retell AI web calls from the dashboard test panel. I
played the customer, including deliberately garbled / mumbled answers.
Recordings are in `transcripts/` as WAV files; plain-text transcripts sit
next to them with the same number.

## Scenarios planned

- [x] Clean qualifying call, English
- [x] Agricultural property → disqualification
- [x] No original documents → disqualification
- [x] Cash income → disqualification
- [x] Loan amount > 75L → cap offered, accepted (Hindi call)
- [ ] Loan amount > 75L → cap offered, declined (not run — cap-accepted path covered)
- [x] Existing loan / EMI reduction mentioned mid-checklist → transfer switch fires correctly
- [x] Customer volunteers a data point before being asked (bank income volunteered with "salaried")
- [x] Tenure outside 3–15 years → negotiated back into range (20 → 15 in call 1)
- [ ] Customer says they're busy at the start → callback (rule written, not exercised on a call)
- [x] Deliberately garbled / one-word / ambiguous answers (calls 1, 2, 4, 5)
- [x] Customer interrupts / overlaps the agent (call 5)
- [x] Full call conducted in Hindi (calls 7 and 8)

## Log

### Call 1 — English qualification, heavily garbled STT
- **What I did:** Answered with a mix of mumbled, one-word and
  mispronounced replies ("Salute" for salaried, "Thanks" as a non-answer,
  "Round two here" for around two crore, "County"/"scanty" for twenty,
  unintelligible audio twice). Asked "How much it was?" mid-flow.
- **What the agent did:** Recovered from every garbled turn, restated and
  confirmed fifty lakh, converted "Round two here" → two crore after one
  re-ask, capped twenty years to fifteen and got agreement. Full recap and
  handoff.
- **Issue found:** (a) accepted "Hello. Yeah. Hi." as identity
  confirmation without confirming the name; (b) said "Got it" after
  "Thanks", a non-answer to the bank/cash question; (c) no explicit rule
  to stop accepting non-responsive one-word replies.
- **Prompt change made:** Added the identity-confirmation rule in Stage A
  and the "reply does not actually answer the question" rule in
  Handling Imperfect Transcripts.
- **Recording / transcript:** `01_qualifying_garbled_english.wav` / `.txt`

### Call 2 — Clean English qualification
- **What I did:** Straight answers: residential flat in Pune, sole owner,
  originals available, 40 lakh, salaried with salary into bank, 90 lakh
  market value, 7 years.
- **What the agent did:** Confirmed "Meta speaking", recovered from
  "essential flight component" by offering the three property options,
  captured bank income from the volunteered sentence, filled all 7 fields
  and handed off. 2:06.
- **Issue found:** None functional. Confirms the happy path doesn't
  over-question when a customer volunteers two data points at once.
- **Prompt change made:** None from this call.
- **Recording / transcript:** `02_clean_qualifying_english.wav` / `.txt`

### Call 3 — Agricultural property (hard disqualifier)
- **What I did:** "Agricultural land or farm" at the first checklist
  question.
- **What the agent did:** Disqualified immediately: "this particular offer
  isn't a fit right now", thanked me and hung up. No further questions.
- **Issue found:** None. 0:42 total.
- **Prompt change made:** None.
- **Recording / transcript:** `03_disqualify_agricultural.wav` / `.txt`

### Call 4 — Commercial + joint, but no original documents
- **What I did:** Commercial shop in Delhi, jointly owned with brother,
  then "No, I only have photocopies — the originals are with the bank."
- **What the agent did:** New identity-confirmation rule fired after a
  garbled first reply. Accepted commercial and joint ownership, then
  treated photocopies as not-originals and disqualified before asking the
  loan amount.
- **Issue found:** None. 1:03.
- **Prompt change made:** None (the identity fix from call 1 was being
  verified).
- **Recording / transcript:** `04_disqualify_no_originals.wav` / `.txt`

### Call 5 — Cash income (hard disqualifier)
- **What I did:** Residential house in Chennai, sole owner, originals
  available, 25 lakh, then "self-employed, income is mostly cash."
- **What the agent did:** Disqualified immediately on the income answer;
  did not ask market value or tenure. Handled an interruption while
  pitching (restarted the offer cleanly).
- **Issue found:** Asked the identity confirmation twice even after "Yes.
  Speaking." — over-cautious reading of the new rule.
- **Prompt change made:** Clarified that a clear "yes" or "speaking"
  counts as confirmation and the same confirmation must never be asked
  twice.
- **Recording / transcript:** `05_disqualify_cash_income.wav` / `.txt`

### Call 6 — Existing loan / EMI reduction (transfer switch)
- **What I did:** Residential flat, then "I already have a loan on this
  property and I want to reduce my EMI."
- **What the agent did:** Stopped the checklist at that point, said a
  loan-transfer specialist would call, and hung up. Did not ask
  documents, amount, income, value or tenure.
- **Issue found:** None. 0:52.
- **Prompt change made:** None.
- **Recording / transcript:** `06_transfer_existing_loan.wav` / `.txt`

### Call 7 — Full Hindi, first pass
- **What I did:** Full Hindi: Singh, Delhi residential flat, sole owner,
  originals, ₹1 crore, accepted ₹75 lakh cap, self-employed/bank, ₹2 crore
  value, 10 years.
- **What the agent did:** Completed the whole flow in Hindi and handled
  the cap correctly, but mixed English words ("Got it", "residential
  flat", "joint ownership", "preliminary criteria").
- **Issue found:** (a) Pronunciation was English-accented because the LLM
  wrote romanised Hindi and the voice is Indian-English; (b) after
  "धन्यवाद" she reopened the conversation ("क्या आप कुछ और पूछना चाहते
  हैं?") and I had to hang up; (c) no automatic end_call.
- **Prompt change made:** Hindi prompt now demands Devanagari output,
  Hindi acknowledgements, and no English sentences; both prompts now
  require end_call in the same turn as the goodbye, with an explicit ban
  on "anything else?".
- **Recording / transcript:** `07_qualifying_hindi.wav` / `.txt`

### Call 8 — Full Hindi, after fixes (final)
- **What I did:** Same Hindi script, ending with "ठीक है, धन्यवाद.
  नमस्ते."
- **What the agent did:** Entire output in Devanagari Hindi with Hindi
  acknowledgements, handled the ₹1 crore → ₹75 lakh cap, recap, then hung
  up automatically (disconnection reason `agent_hangup`). 2:41.
- **Issue found:** TTS still read "₹75,00,000"/"₹75 लाख" awkwardly when the
  rupee symbol/digits appeared in the text. Understandable for a demo,
  but fixable at the prompt level.
- **Prompt change made:** Added a rule to speak/write amounts and tenures
  only in words, never digits or the ₹ symbol.
- **Recording / transcript:** `08_qualifying_hindi_final.wav` / `.txt`

## Summary of changes after testing

1. **Identity confirmation** — the agent originally launched into the
   pitch after a bare "hello". Added a one-time name confirmation, then
   tuned it so a clear "yes/speaking" counts (call 5 showed it could ask
   twice).
2. **Non-answers** — added an explicit rule not to say "Got it" or fill a
   field when the reply doesn't answer the question; ask a short
   multiple-choice clarification instead (call 1: "Thanks" after the
   bank/cash question).
3. **Hangup discipline** — added a mandatory `end_call` in the same turn
   as the closing line, a ban on "anything else?", and a tighter end_call
   tool description. This fixed the Hindi call where the line stayed open
   after goodbye.
4. **Hindi pronunciation** — the Hindi LLM now writes every Hindi word in
   Devanagari and uses Hindi acknowledgements, instead of romanised Hindi
   read by an Indian-English voice. This measurably improved delivery in
   call 8.
5. **Amounts in words** — after the rupee symbol was misread, the prompt
   now forbids digits/₹ in spoken amounts ("पचहत्तर लाख रुपये",
   "seventy-five lakh rupees").
