---
name: wavix-getting-started
description: First stop for any Wavix task. Explains how to connect an AI client to the Wavix MCP server (OAuth sign-in or an API key as a Bearer token), checks the account balance, profile, and API keys, and points to the right Wavix skill for SMS and MMS, US 10DLC, buying numbers, AI voice agents, voice calls, 2FA, WhatsApp, SIP trunking, call records and recordings, sub-accounts, number validation, and troubleshooting. Use when the user is new to Wavix, asks what Wavix can do or where to start, wants to connect or sign in to Wavix, asks about their balance or recent charges, or the request does not clearly match another Wavix skill. Load this skill before calling the Wavix MCP tools profile_*, api_keys_*, billing_transactions_*.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Getting started with Wavix

Connect to Wavix, check the account, and pick the skill that fits the task.

## Pick a skill

- Send SMS or MMS, manage Sender IDs, opt-outs, and short links: **wavix-sms-mms**.
- Register a US 10DLC Brand and Campaign to text US numbers: **wavix-us-10dlc**.
- Find, buy, and configure phone numbers: **wavix-numbers-buy-configure**.
- Connect an AI voice agent to phone calls: **wavix-ai-voice-agent**.
- Place, answer, and control voice calls: **wavix-voice-calls**.
- Send and check one-time verification codes: **wavix-2fa-otp**.
- Send WhatsApp messages and templates: **wavix-whatsapp**.
- Connect a PBX or softphone over SIP: **wavix-sip-trunking**.
- Search call records, recordings, and transcriptions: **wavix-cdrs-recordings-analytics**.
- Manage sub-accounts: **wavix-sub-accounts**.
- Check numbers before sending: **wavix-number-validation**.
- Find out why a message or call failed: **wavix-troubleshooting**.

## Connect

The MCP server is at `https://mcp.wavix.com/mcp`. There are two ways to sign in:

- **OAuth.** The user signs in to Wavix in the browser and approves a consent screen at `app.wavix.com`. Each section gets **No access**, **Read**, or **Write**. Use it where the client supports it.
- **API key.** The user creates a key in the Wavix portal under **Administration** → **API Keys** and sends it as `Authorization: Bearer <key>`. A **Restricted** key can limit each resource.

## Check the account

1. Read the account settings for the current balance and the global limits.
2. Read the profile for the account details.
3. List transactions for a date range to see recent charges and top-ups.
4. To add funds, send the user to the Wavix portal at https://app.wavix.com. There is no tool for it.

## Pitfalls

- **New accounts start in the sandbox.** Sandbox API access is rolling out gradually, so not every new account has it yet. Messages and calls go only to the verified number on the account. SMS gets a `[WAVIX TRIAL]` prefix. Buying numbers does not work. To leave the sandbox, Wavix reviews the account, and then the user selects an account level in the portal.
- **A tool is missing under OAuth.** Tools outside the granted permissions are not listed at all. To widen access, the user revokes the app under **My Account** → **Connected apps** and connects again.
- **API key tools are never available over OAuth.** Listing API keys needs a connection made with an API key.
- **A tool is listed but the call is refused.** The client has a stale tool list. Restart the client.
- **Every call returns 401 with an API key.** The key is inactive, deleted, or mistyped. Check it under **Administration** → **API Keys**.
- **Write access spends money.** Sending messages, placing calls, and buying numbers charge the balance. Over MCP these actions first return a preview, and the charge happens only after the preview is approved.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `profile_get` | Retrieve a profile | `account:read` | Read-only | - |
| `profile_config_get` | Retrieve account settings | `account:read` | Read-only | - |
| `api_keys_list` | List API keys | - | Read-only | - |
| `billing_transactions_list` | List transactions | `billing:read` | Read-only | - |

## Related skills

- wavix-2fa-otp
- wavix-ai-voice-agent
- wavix-cdrs-recordings-analytics
- wavix-number-validation
- wavix-numbers-buy-configure
- wavix-sip-trunking
- wavix-sms-mms
- wavix-sub-accounts
- wavix-troubleshooting
- wavix-us-10dlc
- wavix-voice-calls
- wavix-whatsapp

## Rules for every Wavix skill

- A tool marked "Confirm with the user first" is called first without `confirmation_token`: that call changes and charges nothing and returns a preview with a `confirmation_token`. Show the preview and any charge, and wait for an explicit yes in the user's next message: the request itself is not that yes, even when it names every value. Then call again with the same arguments and the token. Never pass a token the user has not approved; if any argument changes, get a new preview. Deleting, charging the balance, and placing calls or messages cannot be undone.
- A timeout or error does not prove that nothing happened. Read the current state before retrying a tool that charges the balance or reaches outside Wavix.
- A successful response means Wavix accepted the request, not that a message or call was delivered. Check the status or the delivery events.
- A `403` usually means the connection lacks the tool's scope (the Scope column); it can also mean the feature is disabled for the account (wavix-troubleshooting). For a missing scope: with an API key, the user widens the key in the Wavix portal under **Administration** → **API Keys**. With OAuth, the user revokes the app under **My Account** → **Connected apps** and connects again. A tool missing over OAuth has the same cause; with an API key, refresh the connection or restart the client first.
- When a step needs a person (a Wavix administrator's approval or an action in the Wavix portal at https://app.wavix.com), say so and stop. Do not work around it with other tools.
- Phone numbers are in E.164 format; each tool's schema says whether the leading `+` is required.
- Take every value from the user, a previous tool result, or the docs below. Do not guess IDs, numbers, or settings.

## Docs

- [Wavix MCP server](https://docs.wavix.com/mcp/overview.md)
- [Authentication](https://docs.wavix.com/api-reference/authentication.md)
- [Sandbox](https://docs.wavix.com/getting-started/sandbox.md)
- [Wavix MCP tool catalog](https://docs.wavix.com/mcp/tools.md)
