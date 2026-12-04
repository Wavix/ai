---
name: wavix-2fa-otp
description: Send one-time passcodes (OTP) over SMS or voice with the Wavix 2FA API, check the code the user enters, resend it on another channel, cancel a verification, and review a 2FA service's verifications and their events. Use when the user wants to add phone verification or two-factor authentication, send or verify an OTP or verification code, resend a code that did not arrive, cancel a pending verification, or see why a code was not delivered, including when adding phone verification to an application with the Wavix API or SDKs. Load this skill before calling the Wavix MCP tools two_fa_verification_*, two_fa_sessions_*, two_fa_events_*.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix 2FA and OTP

Send a one-time passcode to a phone number and check the code the user enters.

## Before you start

Every verification needs a 2FA service. There is no tool to create or list services. The user creates one in the Wavix portal at https://app.wavix.com under **Solutions** → **2FA** and copies its **Service ID**. The service sets:

- The code length and the service name shown in messages.
- The channels: SMS, voice, or both. SMS uses a shared or a dedicated Sender ID. Shared Sender IDs do not cover every country, and a dedicated one must be registered in each country it sends to. Voice uses a Caller ID from the account.
- Channel failover, for example a voice call when SMS fails. It needs **Channel failover** on and **Voice** as a channel.
- Phone number validation before a code is sent.

## Verify a number

1. Create a verification with the service ID, the number, and the channel (`sms` or `voice`). Wavix generates and sends the code. Each code sent is billed.
2. Keep the returned `session_id`. Every later step uses it.
3. When the user enters the code, check it. Each check uses one of the attempts and cannot be undone, so the tool asks for confirmation: show the code you will check and wait for the user's yes. `is_valid` tells whether it matches.
4. If the code did not arrive, resend it, on another channel if needed. The earlier codes stop working.
5. If the flow is abandoned, cancel the verification. No more codes are sent, and sent codes stop working.

## In your code

Load wavix-api-integration before writing code: it has the SDK package names, the client setup, and error handling.

1. Create verifications from the application's server, never from the browser or a mobile app: the request needs the API key.
2. Store the `session_id` with the sign-in or sign-up attempt it belongs to.
3. When the user submits the code, check it with that `session_id` and accept the user only when `is_valid` is true. The user entering the code is their approval; the confirmation step above applies only to an agent checking a code on the user's behalf.
4. Offer a resend after the code has had time to arrive, and cancel the verification when the user leaves the flow.
5. Reflect the limits under Pitfalls in the user interface. After a `429` on a check, start a new verification.

## Investigate

- List the verifications of a service for a date range. When nothing matches, the list returns `404` with `Sessions not found`. A Service ID that does not exist on the account gets the same answer, so if the user expected verifications in that range, ask them to check the Service ID in the Wavix portal.
- List the events of one verification to see the number lookup (only when the service validates numbers), each code sent by SMS or voice, and each check.

## Pitfalls

- **Codes expire after 5 minutes.**
- **Each check uses an attempt.** There are 5 attempts per code. When they run out, checks return `429` until a new verification is created. Check only the code the user entered.
- **At most 5 codes per verification.** After that, start a new verification.
- **Voice codes are read in English** once the user answers the call.
- **A canceled verification cannot be reused.** Create a new one to send another code.
- **Codes go to real phones.** Confirm the number with the user before sending.
- **Sandbox limits.** In the sandbox, codes go only to the account's verified number, and at most 10 verifications can be created in 24 hours.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `two_fa_verification_create` | Create a 2FA Verification | `two_fa:write` | Cannot be undone, charges the balance, reaches outside Wavix | Confirm with the user first |
| `two_fa_verification_check` | Validate a code | `two_fa:write` | Cannot be undone | Confirm with the user first |
| `two_fa_verification_resend` | Resend a code | `two_fa:write` | Cannot be undone, charges the balance, reaches outside Wavix | Confirm with the user first |
| `two_fa_verification_cancel` | Cancel a 2FA verification | `two_fa:write` | Cannot be undone | Confirm with the user first |
| `two_fa_sessions_list` | List 2FA verifications | `two_fa:read` | Read-only | - |
| `two_fa_events_list` | List 2FA verification events | `two_fa:read` | Read-only | - |

## API and SDK

In code, each tool is this API endpoint and SDK method (setup: wavix-api-integration). The method is named as in the Node.js SDK; wavix-api-integration shows the name in Python, Ruby, and Go. Each call takes the tool's parameters, named as in the SDK's `reference.md`.

| MCP tool | API | SDK method |
|---|---|---|
| `two_fa_verification_create` | `POST /v1/two-fa/verification` | `client.twoFa.verification.create` |
| `two_fa_verification_check` | `POST /v1/two-fa/verification/{session_id}/check` | `client.twoFa.verification.check` |
| `two_fa_verification_resend` | `POST /v1/two-fa/verification/{session_id}` | `client.twoFa.verification.resend` |
| `two_fa_verification_cancel` | `PATCH /v1/two-fa/verification/{session_id}/cancel` | `client.twoFa.verification.cancel` |
| `two_fa_sessions_list` | `GET /v1/two-fa/service/{service_id}/sessions` | `client.twoFa.sessions.list` |
| `two_fa_events_list` | `GET /v1/two-fa/session/{session_id}/events` | `client.twoFa.events.list` |

## Related skills

- wavix-api-integration

## Rules for every Wavix skill

- A tool marked "Confirm with the user first" is called first without `confirmation_token`: that call changes and charges nothing and returns a preview with a `confirmation_token`. Show the preview and any charge, and wait for an explicit yes in the user's next message: the request itself is not that yes, even when it names every value. Then call again with the same arguments and the token. Never pass a token the user has not approved; if any argument changes, get a new preview. Deleting, charging the balance, placing a call, and sending a message cannot be undone.
- A timeout or error does not prove that nothing happened. Read the current state before retrying a tool that charges the balance or reaches outside Wavix.
- A successful response means Wavix accepted the request, not that a message or call was delivered. Check the status or the delivery events.
- A `403` usually means the connection lacks the tool's scope (the Scope column of the Tools table, when the skill has one); it can also mean the feature is disabled for the account (wavix-troubleshooting). For a missing scope: with an API key, the user widens the key in the Wavix portal under **Administration** → **API keys**. With OAuth, the user revokes the app under **Administration** → **Connected apps** and connects again. If a tool is missing over OAuth, the cause is the same. If a tool is missing with an API key, refresh the connection or restart the client first.
- When a step needs a person (a Wavix administrator's approval or an action in the Wavix portal at https://app.wavix.com), say so and stop. Do not work around it with other tools.
- Phone numbers are in E.164 format; each tool's schema says whether the leading `+` is required.
- Take every value from the user, a previous tool result, or the docs below. Do not guess IDs, numbers, or settings.

## Docs

- [Wavix 2FA API overview](https://docs.wavix.com/messaging/2fa.md)
- [Set up and configure a 2FA service](https://docs.wavix.com/messaging/2fa-setup.md)
- [Integrate SMS and Voice 2FA via API](https://docs.wavix.com/messaging/2fa-integration.md)
- [Validate a code](https://docs.wavix.com/api-reference/2fa/validate-a-code.md)
