---
name: wavix-2fa-otp
description: Send one-time passcodes (OTP) over SMS or voice with the Wavix 2FA API, check the code the user enters, resend it on another channel, cancel a verification, and review a 2FA service's verifications and their events. Use when the user wants to add phone verification or two-factor authentication, send or verify an OTP or verification code, resend a code that did not arrive, cancel a pending verification, or see why a code was not delivered. Load this skill before calling the Wavix MCP tools two_fa_verification_*, two_fa_sessions_*, two_fa_events_*.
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
- The channels: SMS, voice, or both. SMS uses a shared or a dedicated Sender ID. Voice uses a Caller ID from the account.
- Channel failover, for example a voice call when SMS fails. It needs **Channel failover** on and **Voice** as a channel.
- Phone number validation before a code is sent.

## Verify a number

1. Create a verification with the service ID, the number, and the channel (`sms` or `voice`). Wavix generates and sends the code. Each code sent is billed.
2. Keep the returned `session_id`. Every later step uses it.
3. When the user enters the code, check it. Each check uses one of the attempts and cannot be undone, so the tool asks for confirmation: show the code you will check and wait for the user's yes. `is_valid` tells whether it matches.
4. If the code did not arrive, resend it, on another channel if needed. The earlier codes stop working.
5. If the flow is abandoned, cancel the verification. No more codes are sent, and sent codes stop working.

## Investigate

- List the verifications of a service for a date range.
- List the events of one verification to see the number lookup, each code sent by SMS or voice, and each check.

## Pitfalls

- **Codes expire after 5 minutes.**
- **Each check uses an attempt.** There are 5 attempts per code. When they run out, checks return `429` until a new verification is created. Check only the code the user entered.
- **At most 5 codes per verification.** After that, start a new verification.
- **Voice codes are read in English** once the user answers the call.
- **A canceled verification cannot be reused.** Create a new one to send another code.
- **Codes go to real phones.** Confirm the number with the user before sending.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `two_fa_verification_create` | Create a 2FA Verification | `two_fa:write` | Cannot be undone, Charges the balance, Reaches outside Wavix | Confirm with the user first |
| `two_fa_verification_check` | Validate a code | `two_fa:write` | Cannot be undone | Confirm with the user first |
| `two_fa_verification_resend` | Resend a code | `two_fa:write` | Cannot be undone, Charges the balance, Reaches outside Wavix | Confirm with the user first |
| `two_fa_verification_cancel` | Cancel a 2FA verification | `two_fa:write` | Cannot be undone | Confirm with the user first |
| `two_fa_sessions_list` | List 2FA verifications | `two_fa:read` | Read-only | - |
| `two_fa_events_list` | List 2FA verification events | `two_fa:read` | Read-only | - |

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

- [Wavix 2FA API overview](https://docs.wavix.com/messaging/2fa.md)
- [Set up and configure a 2FA service](https://docs.wavix.com/messaging/2fa-setup.md)
- [Integrate SMS and Voice 2FA via API](https://docs.wavix.com/messaging/2fa-integration.md)
- [Validate a code](https://docs.wavix.com/api-reference/2fa/validate-a-code.md)
