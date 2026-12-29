# Voice verification · state-machine design

The original project account describes an outbound employee verification agent combining dialogue and keypad responses. The repository review did not locate the telephony runtime or call records. This study documents the design and the evidence needed to validate it.

## Architecture

![06-ai-voice-verification-agent — Architecture](../docs/diagrams/06-ai-voice-verification-agent-1.png)

[Open full-size diagram](../docs/diagrams/06-ai-voice-verification-agent-1.png) · [Mermaid source](../docs/diagrams/06-ai-voice-verification-agent-1.mmd)

## Why the interaction has two channels

Conversation can explain what the caller is asking. A DTMF event can represent a discrete menu choice without speech transcription. A keypress alone cannot establish who pressed it. The verification policy must define what evidence is acceptable, what to do on refusal and when human review is required.

## Distinguish the attempt from the outcome

| Event | Intended handling | Evidence to retain |
| --- | --- | --- |
| No answer or interrupted call | Leave the case unresolved | Attempt identifier, time and last completed step |
| Question during a prompt | Clarify and resume the same step | State transition and prompt version |
| Explicit denial | Record the negative response separately | Decision category and review status |
| Repeated callback | Avoid a duplicate completion | Event identifier and previous outcome |

A proposed report should distinguish attempts from unique cases. Counting retries as new people would inflate the denominator. Raw keypad contents should stay out of routine logs.

## What would establish implementation

A redacted event schema, state transition tests and a synthetic call trace would show how the provider integration handles interruptions and duplicates. The reviewed source does not establish a particular provider, a completion rate or deployment status.

[Back to all case studies](../README.md)
