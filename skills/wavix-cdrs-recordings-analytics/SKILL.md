---
name: wavix-cdrs-recordings-analytics
description: Find past Wavix calls in call detail records (CDRs), get call recordings and their download links, read call transcriptions and summaries, search transcriptions for keywords or phrases, request a new transcription of a recorded call, and read Speech Analytics results for uploaded audio files. Use when the user asks about call history, call logs, call cost or duration, missed or failed calls, a call recording, what was said on a call, calls that mention a word or phrase, or the transcription or sentiment of a call or audio file. Load this skill before calling the Wavix MCP tools cdrs_*, call_recording_*, speech_analytics_*.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix CDRs, recordings, and call analytics

Look up past calls, their recordings, and what was said on them.

## Find calls

1. List CDRs for a date range and a direction: `type` is `placed` (outbound) or `received` (inbound). Both are required.
2. Narrow the list with the disposition, the originating or destination number (full or partial), the SIP trunk login (outbound calls only), or the call ID.
3. Retrieve one CDR by call ID for its full details, including `recording_url`. Set `show_transcription` to include the transcription.

## Get a recording

1. With the call ID, `call_recording_get_by_call` (scope `recordings:read`) returns the recording's `download_url` directly.
2. Otherwise list recordings filtered by date range, number, call ID (`call_uuid`), or SIP trunk, and retrieve the recording by its `id` to get its download URL.

The download tools return `download_url` instead of the file. When the result's `note` says the URL is pre-signed, fetch it without auth; otherwise fetch it with the same API key or token.

## Read and search transcriptions

1. Retrieve the transcription of a recorded call by call ID. It has the transcript, speaker turns, language, score, and a summary.
2. To find calls by what was said, search transcriptions. `type`, `from`, and `to` are required. Without `disposition` the search returns only answered calls; set it to `all` for every call. Keywords can be scoped to the `agent`, the `client`, or `any` speaker:
   - `must`: all keywords and phrases (AND).
   - `match`: any keyword or phrase (OR).
   - `exclude`: none of the keywords or phrases.
3. To transcribe a recorded call again, confirm with the user first: it is billed per minute and replaces the earlier transcription. Pass `language` only to override auto-detection. It runs in the background; retrieve the transcription later for the result.

## Speech Analytics for uploaded files

Speech Analytics results for an uploaded audio file are read by the `request_id` returned at upload.

1. Retrieve the result. A `202` response with status `pending` means it is not ready; wait the `poll_after` seconds and try again.
2. The result has a transcript per channel, turns with sentiment, a `transcription_score`, and a `transcription_summary`. A score from 1.0 to 3.0 means a negative conversation; 4.0 to 5.0 means positive.
3. `speech_analytics_file_get` (scope `calls:read`) returns a `download_url` for the original audio file of a `request_id`.
4. Retranscribing a file replaces its existing transcript. Confirm first.

## Pitfalls

- **No transcription without recording.** A call is transcribed only if it was recorded: through the SIP trunk or phone number setting, or per call when placing or answering it. Automatic transcription on a SIP trunk is for Flex Pro accounts only. A recorded call without a transcription can be transcribed later with the retranscribe tool, which is billed.
- **Transcriptions take time.** Most calls are transcribed within 10 minutes, depending on call length and queue size.
- **Speakers are labeled by call direction** as `agent` or `client`.
- **Uploading a file for Speech Analytics is not available here.** The user uploads it through the Speech Analytics API; read the result by its `request_id`.
- **Deleting a recording is permanent.** The audio file cannot be recovered. A `400` on delete means the recording was already deleted.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `cdrs_list` | List CDRs | `calls:read` | Read-only | - |
| `cdrs_search` | Search transcriptions | `calls:read` | Read-only | - |
| `cdrs_get` | Retrieve a CDR | `calls:read` | Read-only | - |
| `cdrs_transcriptions` | Retrieve a transcription | `calls:read` | Read-only | - |
| `cdrs_retranscribe` | Transcribe a call recording | `calls:write` | Cannot be undone, Charges the balance, Reaches outside Wavix | Confirm with the user first |
| `call_recording_list` | List call recordings | `recordings:read` | Read-only | - |
| `call_recording_get` | Retrieve a recording | `recordings:read` | Read-only | - |
| `call_recording_delete` | Delete a call recording | `recordings:write` | Cannot be undone | Confirm with the user first |
| `speech_analytics_get` | Retrieve a speech analytics transcription | `calls:read` | Read-only | - |
| `speech_analytics_retranscribe` | Retranscribe a file | `calls:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |

## Rules for every Wavix skill

- A tool marked "Confirm with the user first" is called first without `confirmation_token`: that call changes and charges nothing and returns a preview with a `confirmation_token`. Show the preview and any charge, and wait for an explicit yes in the user's next message: the request itself is not that yes, even when it names every value. Then call again with the same arguments and the token. Never pass a token the user has not approved; if any argument changes, get a new preview. Deleting, charging the balance, and placing calls or messages cannot be undone.
- A timeout or error does not prove that nothing happened. Read the current state before retrying a tool that charges the balance or reaches outside Wavix.
- A successful response means Wavix accepted the request, not that a message or call was delivered. Check the status or the delivery events.
- A `403` usually means the connection lacks the tool's scope (the Scope column); it can also mean the feature is disabled for the account (wavix-troubleshooting). For a missing scope: with an API key, the user widens the key in the Wavix portal under **Administration** → **API Keys**. With OAuth, the user revokes the app under **My Account** → **Connected apps** and connects again. A tool missing over OAuth has the same cause; with an API key, refresh the connection or restart the client first.
- When a step needs a person (a Wavix administrator's approval or an action in the Wavix portal at https://app.wavix.com), say so and stop. Do not work around it with other tools.
- Phone numbers are in E.164 format; each tool's schema says whether the leading `+` is required.
- Take every value from the user, a previous tool result, or the docs below. Do not guess IDs, numbers, or settings.

## Docs

- [Retrieve call logs (CDRs)](https://docs.wavix.com/voice/cdr.md)
- [Call transcription with Speech Analytics API](https://docs.wavix.com/voice/call-transcription.md)
- [Call transcription with Speech Analytics API (file upload)](https://docs.wavix.com/voice/file-transcription.md)
- [List call recordings](https://docs.wavix.com/api-reference/call-recording/list-call-recordings.md)
