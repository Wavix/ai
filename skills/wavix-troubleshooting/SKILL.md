---
name: wavix-troubleshooting
description: Diagnose failed Wavix API calls - 401 unauthorized, 403 forbidden or feature disabled, 404 not found, 400 and 422 validation errors, 409 conflicts, 429 rate limits, 500 and 503 errors, and "Something went wrong" - explain the likely cause, say whether a retry can help, and point to the next step or the right product skill. Use when a Wavix tool or API request returns an error, when the user asks why a Wavix request failed, whether to retry, why their API key is rejected, or why a feature is not available on their account.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix API troubleshooting

Turn a failed Wavix request into a cause and a next step.

## Read the error first

Read the status code and the error body before guessing. Most endpoints return `success: false` with a `message` that names the problem, often the parameter at fault. WhatsApp endpoints return a problem object with `detail`, `error_code`, and `error_class`: `permanent` means retrying does not help, `retriable` means a retry can succeed, `rate_limited` means retry later.

## By status code

- **401 Unauthorized.** The API key is missing or not valid. Requests send it as `Authorization: Bearer <key>`. If the key was revoked or compromised, the user creates a new one in the Wavix portal under **Administration → API Keys**. Do not retry with the same key. Passing the key as the `appid` query parameter is deprecated; use the Bearer header.
- **403 Forbidden.** The feature is disabled for the account, or the API key has no access to the resource. On a restricted key, each resource is set to No access, Read, or Write; Read cannot create, update, or delete. For WhatsApp, `403` can also mean the account is suspended, blocked, or has no subscription plan, or that the templates or sending capability is not enabled. A key restricted to authorized IPs works only from those IPs.
- **404 Not Found.** No object matches the given ID. List the objects again to get a valid ID. For WhatsApp, `404` can also mean WhatsApp is not available or not enabled yet for the account.
- **400 or 422 validation error.** A parameter is missing or invalid; the message names it. Fix the value with the user and send again. Do not guess values.
  - Listing regions for a country returns `422` when the country has no states or provinces. List its cities instead.
  - Buying from the cart returns `422` when the balance cannot cover it; the error lists the numbers not purchased.
- **409 Conflict.** The object changed or already exists:
  - Number SMS callback or call webhook: the current URL differs from the expected one, and nothing was changed. Read the current value and ask the user.
  - WhatsApp template: a template with the same name and language already exists.
- **429 Too Many Requests.** Sending SMS and WhatsApp return it when the rate limit is reached: wait the seconds in the `Retry-After` header, then retry. Checking a 2FA code returns it when the code's attempts are used up: a retry never helps, so start a new verification (wavix-2fa-otp).
- **500 or 503.** For WhatsApp these can be retried. Sub-account transactions return `503` when temporarily unavailable; try again later.

## "Something went wrong"

A retry is safe for updating a number's SMS callback URL and for creating or deleting a call webhook. For other requests, do not assume a retry is safe, especially for anything that charges the balance or sends a message. Read the current state first.

## Account-level causes

- **Sandbox account.** Calls and messages go only to the verified number, rate limits are lower, and features that need an account level, such as buying numbers, return an error. The user selects an account level to leave the sandbox.
- **Insufficient balance.** Buying numbers, registering a 10DLC Brand, and vetting fail when the balance cannot cover the charge. The account needs enough funds before a retry can succeed.

## Route product failures

- Buying, activating, or configuring numbers: wavix-numbers-buy-configure.
- SIP trunks, PBX connection, call audio: wavix-sip-trunking.
- US 10DLC Brands, Campaigns, and blocked US messages: wavix-us-10dlc.
- WhatsApp senders, templates, and messages: wavix-whatsapp.
- Sub-accounts: wavix-sub-accounts.
- Sending SMS or MMS: wavix-sms-mms. For SMS delivery error codes, the SMS troubleshooting guide lists each code and its fix.
- 2FA codes: wavix-2fa-otp.
- Outbound and inbound voice calls: wavix-voice-calls.

## Tools

This skill is guidance only. Do not call Wavix tools to carry it out; explain the steps and let the user perform them.

## Related skills

- wavix-2fa-otp
- wavix-numbers-buy-configure
- wavix-sip-trunking
- wavix-sms-mms
- wavix-sub-accounts
- wavix-us-10dlc
- wavix-voice-calls
- wavix-whatsapp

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

- [Authentication](https://docs.wavix.com/api-reference/authentication.md)
- [Getting started](https://docs.wavix.com/api-reference/getting-started.md)
- [Sandbox](https://docs.wavix.com/getting-started/sandbox.md)
- [SMS troubleshooting guide](https://docs.wavix.com/messaging/troubleshooting.md)
