---
name: wavix-ai-voice-agent
description: Build an AI voice agent on Wavix phone calls. Place or answer a call, stream the live call audio to the user's AI service over a WebSocket and play the AI's replies back into the call, play prompts, collect keypad (DTMF) input, and receive call events through call webhooks. Also explains when to connect an AI platform such as OpenAI Realtime, Vapi, Retell AI, ElevenLabs, or LiveKit over SIP instead. Use when the user wants an AI agent, voice bot, LLM, or virtual assistant to talk to callers, wants to stream call audio to their own app, or asks how to connect a voice AI provider to a Wavix number. For plain calls without an AI conversation, use wavix-voice-calls. Before calling call_control_*, call_webhooks_*, load this skill or wavix-voice-calls, whichever fits the task.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix AI voice agent

Connect an AI agent to Wavix phone calls so it can listen and talk to callers in real time.

For calls without an AI conversation (play a message, collect digits, hang up), use the wavix-voice-calls skill.

## Choose the integration

- **SIP integration (bring your own bot)**: the AI platform has native telephony. Wavix sends calls to it over SIP and the platform's agent handles the conversation. Send the user to the matching guide: OpenAI Realtime, Vapi, Retell AI, ElevenLabs, or LiveKit. For OpenAI Realtime, the number's inbound destination is a SIP URI. Trunk and number routing are covered by the wavix-sip-trunking skill.
- **WebSocket media streaming**: the user runs their own AI processing or uses a service without telephony. Wavix streams call audio to the user's WebSocket server, and the server sends audio back. The rest of this skill covers this path.

Both ways support inbound and outbound calls.

## Stream a call to the AI

1. Set up call events. For an outbound call, pass `callback_url` when placing it. For inbound calls, the number needs a call status callback URL, set with the Phone numbers API or in the Wavix portal. Call webhooks add account-wide `on-call` and `post-call` callbacks; list them before creating one.
2. Get the call:
   - **Outbound**: place the call. It is a real, billable call, so confirm first. `from` must be an active or verified number on the account. Use the returned `id` for every later step.
   - **Inbound**: answer the call with the `id` from the inbound call event. Answering can start streaming at once if you pass `stream_url`, `stream_type`, and `stream_channel`.
3. Start streaming only after the call is answered. Use `stream_type` `twoway` for a conversation. Keep the returned `stream_id` to stop the stream later.
4. The user's server receives `connected`, `start`, `media`, and `stop` messages. To speak, it sends `media` messages. It sends `mark` to learn when its audio finished playing and `clear` to cut off buffered audio, for example when the caller interrupts.
5. Streaming stops by itself when the call ends. Stop it earlier with the stream's ID, or end the call to hang up.

## Audio format

Audio in both directions is pcm16, 24 kHz, 16-bit, mono, little-endian, 20 ms frames, base64-encoded in the `payload` field.

## Prompts and keypad input

Playing audio, collecting DTMF digits, tagging, and hanging up work the same as on a plain call. Follow the wavix-voice-calls skill for them and for its pitfalls.

## Pitfalls

- **Wavix connects to the user's server.** The `stream_url` must start with `ws://` or `wss://` and must accept connections from the Wavix call streaming IP address listed on the Wavix IP addresses page.
- **Bidirectional streams carry only inbound audio.** With `twoway`, the `stream_channel` setting is ignored and only the caller's side is streamed.
- **Stream limits per call.** One bidirectional stream and up to 5 unidirectional streams.
- **The audio leaves Wavix.** The stream can include the caller's voice. Confirm the destination URL with the user before starting it.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `call_control_create` | Start a call | `calls:write` | Cannot be undone, Charges the balance, Reaches outside Wavix | Confirm with the user first |
| `call_control_answer` | Answer a call | `calls:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `call_control_get` | Retrieve a call | `calls:read` | Read-only | - |
| `call_control_list` | List active calls | `calls:read` | Read-only | - |
| `call_control_update` | Update a call | `calls:write` | Cannot be undone | Confirm with the user first |
| `call_control_delete` | End a call | `calls:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `call_control_streams_create` | Start call streaming | `calls:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `call_control_streams_delete` | Stop call streaming | `calls:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `call_control_audio_play` | Play audio | `calls:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `call_control_audio_stop` | Stop audio playback | `calls:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `call_control_collect` | Collect DTMF input | `calls:write` | Reaches outside Wavix | Show the user what will change |
| `call_webhooks_list` | List call webhooks | `webhooks:read` | Read-only | - |
| `call_webhooks_create` | Create a call webhook | `webhooks:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `call_webhooks_delete` | Delete a call webhook | `webhooks:write` | Cannot be undone | Confirm with the user first |

## Related skills

- wavix-sip-trunking
- wavix-voice-calls

## Rules for every Wavix skill

- Before a tool marked "Confirm with the user first", tell the user exactly what will happen, including any charge, and wait for an explicit yes. Deleting, charging the balance, and placing calls or messages cannot be undone.
- The user's request to do something is not the confirmation. Even when the user names the action and every value, show the exact change and ask before calling the tool, unless the user already said yes to that exact change in this conversation.
- Before retrying a tool that charges the balance or reaches outside Wavix, read the current state first. A timeout or error does not prove that nothing happened.
- A successful response means Wavix accepted the request, not that a message or call was delivered. Check the status or the delivery events.
- If a Wavix tool is missing or returns 403, the connection does not include the tool's scope (the Scope column). With an API key, the user widens the key in the Wavix portal under **Administration** → **API Keys**. With OAuth, the user revokes the app under **My Account** → **Connected apps** and connects again.
- When a step needs a person (a Wavix administrator's approval or an action in the Wavix portal at https://app.wavix.com), say so and stop. Do not try to work around it with other tools.
- Phone numbers are in E.164 format (country code, then the number). Each tool's schema says whether the leading `+` is required.
- Take every value from the user, a previous tool result, or the docs below. Do not guess IDs, numbers, or settings.

## Docs

- [Getting started with Voice AI](https://docs.wavix.com/voice/voice-ai.md)
- [Stream calls with WebSocket](https://docs.wavix.com/voice/call-streaming.md)
- [Call streaming WebSocket messages](https://docs.wavix.com/api-reference/websocket/websockets/callstreaming.md)
- [How to connect Wavix to the OpenAI Realtime API](https://docs.wavix.com/sip-trunking/guides/openai.md)
- [How to connect Vapi voice AI agents with Wavix](https://docs.wavix.com/sip-trunking/guides/vapi.md)
