---
name: wavix-whatsapp
description: Send WhatsApp template messages through Wavix and track their delivery, create WhatsApp message templates and follow their Meta review, and look up the account's WhatsApp Business Accounts (WABAs) and senders. Use when the user wants to send a WhatsApp message, create or check a WhatsApp template, find out whether a template is approved, see which WhatsApp numbers they can send from, check a WhatsApp message's delivery status, read inbound WhatsApp messages, or find out why WhatsApp is not available on their account. Load this skill before calling the Wavix MCP tools whatsapp_wabas_*, whatsapp_senders_*, whatsapp_templates_*, whatsapp_messages_*.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix WhatsApp

Send WhatsApp template messages from the user's registered senders and track templates and delivery. WhatsApp on Wavix is in preview.

## Before anything else

WhatsApp must be enabled for the account. If a call says WhatsApp is not available or not enabled yet, the user requests access in the Wavix portal under **WhatsApp**. Only the main account can request it; sub-accounts, sub-users, and sandbox accounts cannot. The Wavix team then connects the WABA, registers the sender, and submits the first templates. Connecting a WABA or a sender is not something you can do; tell the user and stop.

## Send a message

1. List the senders. The sender's number goes in `from`. A sender with status `connected` can send.
2. List the templates and pick one with status `approved`. The send names it by `name` and `language`.
3. Fill the template's placeholders in order with values from the user.
4. Set an `idempotency_key` tied to the business event, for example an order ID, so a retry does not send twice.
5. Show the user the sender, recipient, template, and filled text, and wait for an explicit yes. Then send.
6. The send returns the message right away. Read the message later for the delivery outcome.

The API sends only template messages. Free-form text is not supported through the API.

## Create a template

1. Agree on the category with the user: Marketing (promotions), Utility (updates on a transaction or account the customer started), or Authentication (one-time codes).
2. If the account has more than one WABA, specify `waba_id` or `sender`. The WABA must have a connected sender.
3. Create the template. Meta reviews it; most reviews take minutes, manual review up to 48 hours. Read the template later to see `approved` or `rejected`.

## Statuses

- **Template:** `approved` and `flagged` can be sent. `paused`, `disabled`, and `rejected` cannot. `pending` is still in review.
- **Message:** `sent` (not delivered yet), `delivered`, `undelivered`, `expired`, `rejected`, `unknown`. Inbound messages from customers appear in the message list too.
- **Sender:** `restricted` reached its messaging limit and can only reply to customers who wrote in. `flagged` has a low quality rating.

## Pitfalls

- **Duplicate send.** Repeating a send with the same `idempotency_key` returns the original message and sends nothing. Keys match exactly, so `ORDER-1` and `order-1` are different. Keys must not start with `campaign:`.
- **Template already exists.** A WABA cannot have two templates with the same name and language (`409`).
- **Category changed.** Meta can change a template's category in review if the content does not match.
- **Opt-in.** Meta requires customers to agree to receive WhatsApp messages from the business first. Unwanted messages lower the quality rating.
- **Low quality rating.** Blocks, reports, and negative feedback lower it. Meta can restrict a sender whose rating stays low.
- **Sender number in the WhatsApp app.** A number registered as a sender cannot be used in the WhatsApp or WhatsApp Business app at the same time.
- **Messaging limit.** New businesses can start conversations with 250 unique customers in a rolling 24 hours. Replies inside the customer service window do not count.
- **Rate limited (`429`).** Wait the number of seconds in `Retry-After`, then retry. `500` and `503` errors can be retried.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `whatsapp_wabas_list` | List WhatsApp Business Accounts | `whatsapp:read` | Read-only | - |
| `whatsapp_wabas_get` | Retrieve a WhatsApp Business Account | `whatsapp:read` | Read-only | - |
| `whatsapp_senders_list` | List WhatsApp senders | `whatsapp:read` | Read-only | - |
| `whatsapp_senders_get` | Retrieve a WhatsApp sender | `whatsapp:read` | Read-only | - |
| `whatsapp_templates_list` | List WhatsApp templates | `whatsapp:read` | Read-only | - |
| `whatsapp_templates_create` | Create a WhatsApp template | `whatsapp:write` | Reaches outside Wavix | Confirm with the user first |
| `whatsapp_templates_get` | Retrieve a WhatsApp template | `whatsapp:read` | Read-only | - |
| `whatsapp_messages_send` | Send a WhatsApp message | `whatsapp:write` | Cannot be undone, Charges the balance, Reaches outside Wavix | Confirm with the user first |
| `whatsapp_messages_list` | List WhatsApp messages | `whatsapp:read` | Read-only | - |
| `whatsapp_messages_get` | Retrieve a WhatsApp message | `whatsapp:read` | Read-only | - |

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

- [WhatsApp overview](https://docs.wavix.com/messaging/whatsapp/overview.md)
- [WhatsApp concepts](https://docs.wavix.com/messaging/whatsapp/concepts.md)
- [Request WhatsApp access](https://docs.wavix.com/messaging/whatsapp/request-access.md)
- [Send a WhatsApp message](https://docs.wavix.com/api-reference/whatsapp/send-a-whatsapp-message.md)
