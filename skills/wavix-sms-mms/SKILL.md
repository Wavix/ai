---
name: wavix-sms-mms
description: Send SMS and MMS messages through Wavix, register and manage Sender IDs, track delivery status with a callback URL, read inbound messages, opt numbers out, and create short links with click metrics. Use when the user wants to send a text or picture message, register an alphanumeric or numeric Sender ID, check whether a message was delivered, see replies or inbound messages, unsubscribe a recipient, shorten a link for an SMS, or see link clicks. For US 10DLC registration use wavix-us-10dlc. Load this skill before calling the Wavix MCP tools sms_and_mms_sender_ids_*, sms_and_mms_opt_outs_*, sms_and_mms_messages_*, link_shortener_*.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix SMS and MMS

Send text and media messages, and track what happens to them.

## Get a Sender ID

1. List the Sender IDs on the account. Check `allowlisted_in` for the destination country. If one fits, use it.
2. To send to the US, register through 10DLC instead (wavix-us-10dlc).
3. Otherwise create a Sender ID with its type, countries, and use case:
   - **Alphanumeric**: 3 to 11 characters, not only digits.
   - **Numeric**: an SMS-enabled number on the account.
4. The API registers only in countries that allow instant registration. If it returns an error that names a country, the user must create the Sender ID in the Wavix portal at https://app.wavix.com and go through review there.
5. A Sender ID has a recurring monthly fee, so confirm before creating it.

## Send a message

1. Send with `from` set to a registered Sender ID and `to` set to the recipient's number.
2. Add media URLs to send MMS. Without media, it is an SMS.
3. Pass `callback_url` to get delivery reports for this message. Without it, reports go to the account's default DLR webhook, set in the portal.
4. Keep the returned `message_id`. Read the message later to see its `status` and `error_message`.

## Inbound messages and opt-outs

- List messages with the inbound direction to see replies. Wavix forwards an inbound message to the webhook set on the receiving number, if it has one (wavix-numbers-buy-configure). Otherwise it uses the account's Inbound SMS webhook, set in the portal under **Account & billing** → **My account** → **Default destinations**.
- Inbound SMS can be enabled on US and Canadian numbers. Other countries are case by case.
- Create an opt-out for a number with a Sender ID, or without one to block all messages to it.

## Short links

Create a short link for an `https://` URL, then list click metrics for a date range. The metrics cover every link on the account; to see one link's clicks, set `phone` and `utm_campaign` when creating it and filter the metrics by them.

## Pitfalls

- **Sender ID not provisioned for the country.** Check `allowlisted_in`. Allow-listing time depends on the country.
- **Unsubscribed recipient.** The person replied STOP, QUIT, or UNSUBSCRIBE. Do not resend.
- **MMS fails.** MMS goes only to US and Canadian numbers. Each file must be 1 MB or less, publicly reachable, and at most 5 per message.
- **Message too long.** The limit is 670 characters for Unicode and 1,630 for GSM-7.
- **Blocked for 60 minutes.** More than 5 identical messages to one number, or 20 messages from the same Sender ID to one number, within 60 minutes blocks that number for an hour.
- **Insufficient funds.** The user adds funds in the portal.
- **Short links redirect anyone.** Only shorten URLs the user trusts.
- **Sending and deleting cannot be undone.** Deleting a Sender ID is permanent.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `sms_and_mms_sender_ids_list` | List Sender IDs | `messages:read` | Read-only | - |
| `sms_and_mms_sender_ids_create` | Create a Sender ID | `messages:write` | Cannot be undone, Charges the balance | Confirm with the user first |
| `sms_and_mms_sender_ids_get` | Retrieve a Sender ID | `messages:read` | Read-only | - |
| `sms_and_mms_sender_ids_delete` | Delete a Sender ID | `messages:write` | Cannot be undone | Confirm with the user first |
| `sms_and_mms_opt_outs_list` | List opted-out phone numbers | `messages:read` | Read-only | - |
| `sms_and_mms_opt_outs_create` | Create an opt-out | `messages:write` | Changes account data | Show the user what will change |
| `sms_and_mms_messages_send` | Send a message | `messages:write` | Cannot be undone, Charges the balance, Reaches outside Wavix | Confirm with the user first |
| `sms_and_mms_messages_list` | List messages | `messages:read` | Read-only | - |
| `sms_and_mms_messages_get` | Retrieve a message | `messages:read` | Read-only | - |
| `link_shortener_create` | Create a short link | `campaigns:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `link_shortener_metrics_list` | List short link metrics | `campaigns:read` | Read-only | - |

## Related skills

- wavix-numbers-buy-configure
- wavix-us-10dlc

## Rules for every Wavix skill

- A tool marked "Confirm with the user first" is called first without `confirmation_token`: that call changes and charges nothing and returns a preview with a `confirmation_token`. Show the preview and any charge, and wait for an explicit yes in the user's next message: the request itself is not that yes, even when it names every value. Then call again with the same arguments and the token. Never pass a token the user has not approved; if any argument changes, get a new preview. Deleting, charging the balance, and placing calls or messages cannot be undone.
- A timeout or error does not prove that nothing happened. Read the current state before retrying a tool that charges the balance or reaches outside Wavix.
- A successful response means Wavix accepted the request, not that a message or call was delivered. Check the status or the delivery events.
- A `403` usually means the connection lacks the tool's scope (the Scope column); it can also mean the feature is disabled for the account (wavix-troubleshooting). For a missing scope: with an API key, the user widens the key in the Wavix portal under **Administration** → **API Keys**. With OAuth, the user revokes the app under **My Account** → **Connected apps** and connects again. A tool missing over OAuth has the same cause; with an API key, refresh the connection or restart the client first.
- When a step needs a person (a Wavix administrator's approval or an action in the Wavix portal at https://app.wavix.com), say so and stop. Do not work around it with other tools.
- Phone numbers are in E.164 format; each tool's schema says whether the leading `+` is required.
- Take every value from the user, a previous tool result, or the docs below. Do not guess IDs, numbers, or settings.

## Docs

- [Send SMS messages](https://docs.wavix.com/messaging/send-sms.md)
- [Receiving message delivery reports](https://docs.wavix.com/messaging/webhooks-delivery-reports.md)
- [Using webhooks to receive inbound messages](https://docs.wavix.com/messaging/webhooks-inbound-messages.md)
- [SMS troubleshooting guide](https://docs.wavix.com/messaging/troubleshooting.md)
