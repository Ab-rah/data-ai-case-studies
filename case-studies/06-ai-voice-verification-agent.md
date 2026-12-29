# AI Voice Verification Agent

*An AI calling agent that verifies employees over the phone, using
DTMF/IVR flows for the parts of verification that need certainty.*

## Problem

Employee verification is a recurring operational task with an awkward
shape: it has to reach people where they are (the phone), it has to be
consistent, and parts of it — confirming identity details, capturing a
yes/no attestation, entering a code — need unambiguous input, not a
transcript a model interpreted generously. Doing it manually doesn't
scale; doing it with a pure conversational agent risks exactly the
ambiguity verification exists to eliminate.

## My role

I built the calling agent: the call flow design, the split between
conversational handling and DTMF/IVR capture, and the verification logic
that records an outcome per employee.

## Architecture

```mermaid
flowchart TD
    LIST[Employees to verify] --> DIAL[Outbound calling agent]
    DIAL --> GREET[Conversational opening<br/>purpose + context]
    GREET --> FLOW{Verification step}
    FLOW -->|identity / code entry| DTMF[DTMF capture<br/>keypad input via IVR]
    FLOW -->|attestation| CONFIRM[Explicit confirm / deny<br/>keypad response]
    FLOW -->|questions| TALK[Conversational handling<br/>clarify, then return to flow]
    DTMF --> CHECK[Verification checks]
    CONFIRM --> CHECK
    TALK --> FLOW
    CHECK -->|pass| DONE[Verified outcome recorded]
    CHECK -->|fail / no answer| RETRY[Retry / escalation path<br/>human follow-up]
    DONE --> REPORT[Verification report]
    RETRY --> REPORT
```

## Key design decisions & trade-offs

- **DTMF where certainty matters.** Identity details, codes and
  attestations are captured as keypad input through IVR flows. A keypress
  is unambiguous in a way transcribed speech is not — the right trade for
  the steps that constitute the verification itself.
- **Conversation where context matters.** The agent handles the human parts
  — explaining why it's calling, answering simple questions, guiding the
  employee back into the flow — conversationally. Verification that feels
  like a robocall form gets hung up on; the conversational layer earns the
  completion.
- **A flow, not a free-form chat.** The verification is a designed sequence
  with explicit states (opening, capture, confirm, outcome), and
  conversation is contained within it. That keeps every call auditable:
  which steps completed, what was entered, what the outcome was.
- **Failure is a first-class outcome.** No answer, failed checks and
  incomplete calls route to retry or human escalation rather than being
  silently dropped. A verification system is only as good as its handling
  of the people it couldn't verify.
- **Outcomes recorded per employee.** Every call ends in a recorded,
  reportable outcome, so the process owner sees completion state across
  the whole list — not a pile of call logs to interpret.

## Tech stack

Python · AI voice agent · telephony / IVR platform with DTMF capture ·
structured verification reporting

## Outcomes

Employee verification runs as a consistent, auditable calling process:
conversational where it helps completion, keypad-exact where certainty
matters, with every employee ending in a recorded outcome or an explicit
escalation path.

## What I'd do next

- Add call-quality analytics: where employees drop off in the flow, which
  prompts get misunderstood, and completion rate by step — then tune the
  script against evidence.
- Language options for the conversational layer, keeping DTMF capture
  identical across languages.
- A pre-call notification (message before the call) so employees expect
  the verification and completion rates rise.
