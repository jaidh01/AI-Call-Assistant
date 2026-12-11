# Platform & Agent Configuration

## Platform used

**Retell AI** — Single-Prompt Agent (voice), two agents sharing one prompt
design: one English, one Hindi.

Workspace: `Aangan Capital` (`org_oDYKlBCq1ybGwxqa`)

| | English agent | Hindi agent |
|---|---|---|
| Agent name | Aangan LAP Qualification - English | Aangan LAP Qualification - Hindi |
| Agent ID | `agent_02eff355767b402a6fd25a9a20` | `agent_807d4285eae19ec4f46db18c4a` |
| LLM ID | `llm_8253b6739a64e5ed618696e92796` | `llm_64dfe47417ecf210bf9d97c51dd6` |
| Model | Tell 1 | Tell 1 |
| Language | English (US) `en-US` | Hindi `hi-IN` |
| Voice | `11labs-Monika` (female, Indian English) | `11labs-Monika` (female, Indian English) |
| Timezone | Asia/Kolkata | Asia/Kolkata |
| First speaker | Agent | Agent |

The voice is female, matching `agent_gender = female` in the prompt.

## Variables wired

Set as Retell **dynamic variables** in the test panel (and designed to be
passed per call from a campaign):

| Variable | Value used in tests |
|---|---|
| `agent_name` | Priya |
| `agent_gender` | female |
| `company_name` | Aangan Capital |
| `customer_name` | Mr. Sharma / Mehta / Patel / Khan / Iyer / Verma / Singh |
| `current_date` | 11 December 2026 |
| `current_day` | Friday |
| `current_time` | 7:30 PM |
| `language_to_speak` | English (English agent only) |
| `additional_context_from_rag` | Approved product facts: loan up to ₹75,00,000; tenure 3–15 years; exact rates/fees decided by the senior loan expert |

**`conversation_history` and `customer_utterance` are not Retell dynamic
variables.** Retell supplies the message history and the latest user turn
to the LLM automatically. The prompt describes them only so the model
knows to rely on the transcript it is given; they are not literally
interpolated.

## Platform-specific settings

- **end_call function** — enabled with a custom description: end
  immediately on bye/thank-you/namaste or after the agent's own goodbye.
  This was tightened after the first Hindi call, where the agent kept the
  line open and asked "anything else?".
- **Interruption sensitivity** — 0.9 (default): the call recordings show
  the agent handles crosstalk and restarts cleanly.
- **Voicemail** — hang up (no message left), matching the prompt's
  voicemail rule.
- **Max call duration** — 60 minutes (platform default); test calls were
  0:42–3:22.
- **No phone number attached** — all tests were Retell web calls from the
  test panel, so recordings are web-call audio. Attaching an Indian number
  requires KYC/billing; not needed for the assignment.
- **Two agents, one prompt** — Retell's agent-level language setting
  controls both ASR and TTS, so a separate Hindi agent was created rather
  than switching language mid-call. The Hindi LLM has three additions:
  speak only Hindi, write Hindi in Devanagari (for correct TTS
  pronunciation), and use Hindi acknowledgements instead of English ones.

## Known platform limitations encountered

1. **No native Hindi preset voice in this workspace.** The available
   Indian-accented voices are Indian-English. `11labs-Monika` reads
   Devanagari Hindi acceptably but with an English-accented delivery. A
   native Hindi voice (or a voice clone) would be the next upgrade.
2. **Digits and the ₹ symbol are read aloud poorly.** "₹75,00,000" was
   voiced awkwardly in the first Hindi call. The final prompt instructs
   the agent to say amounts in words only ("पचहत्तर लाख रुपये" /
   "seventy-five lakh rupees").
3. **Test-panel variables are per test case.** They must be set before
   each call; there is no automatic CRM/campaign feed in this setup.
4. **`conversation_history` / `customer_utterance` are conceptual
   placeholders**, as noted above — Retell does not interpolate them.
