---
name: wavix-whatsapp
description: Send WhatsApp messages through Wavix, as templates or as free-form replies inside the 24-hour customer service window, and track their delivery, create WhatsApp message templates and follow their Meta review, and look up the account's WhatsApp Business Accounts (WABAs) and senders. Use when the user wants to send a WhatsApp message, create or check a WhatsApp template, find out whether a template is approved, see which WhatsApp numbers they can send from, check a WhatsApp message's delivery status or what it cost, read inbound WhatsApp messages, or find out why WhatsApp is not available on their account. Load this skill before calling the Wavix MCP tools whatsapp_wabas_*, whatsapp_senders_*, whatsapp_templates_*, whatsapp_messages_*.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix WhatsApp

Send WhatsApp messages from the user's registered senders and track templates and delivery. WhatsApp on Wavix is in preview.

## Before anything else

WhatsApp must be enabled for the account, and the account needs a subscription plan. If a call returns `WHATSAPP_NOT_AVAILABLE`, the user requests access in the Wavix portal under **WhatsApp**. Only the main account can request it; sub-accounts, sub-users, and sandbox accounts cannot. If it returns `CHANNEL_NOT_ENABLED`, access was granted but onboarding is not finished: the user checks the request status in the portal or contacts support@wavix.com. If sending or creating templates returns `403` because the capability is not enabled, Wavix must enable it. The Wavix team then connects the WABA, registers the sender, and submits the first templates. Connecting a WABA or a sender is not something you can do; tell the user and stop.

## Send a message

1. List the senders. The sender's number goes in `from`. A sender with status `connected` can send.
2. List the templates and pick one with status `approved`. The send names it by `name` and `language`.
3. Fill the template body's placeholders in order with values from the user, plus any header and button values the template needs.
4. Set an `idempotency_key` tied to the business event, for example an order ID, so a retry does not send twice.
5. Call the send without `confirmation_token` to get its preview. Show the user the sender, recipient, template, and filled text, and wait for an explicit yes. Then send with the token.
6. The send returns the message right away. Read the message later for the delivery outcome.

A template can be sent at any time. A free-form message, with text or a media file in `content` instead of `template`, can be sent only while the recipient's 24-hour customer service window is open, that is, within 24 hours of the recipient's last message to the sender. Outside the window the send fails with `422`; use a template. A free-form message is charged at the service rate, a template at its category's rate.

## Message costs

For users who can view prices, outbound messages in the message list and a message read on its own carry `charge`, the amount charged in USD, and `category`, the conversation category Meta billed. A message is charged when it is delivered, so `charge` is `null` until an amount is recorded, and `0.0000` when the message wasn't charged. `category` can differ from the template's own category when Meta bills it in another one. Users without the price permission get neither field. Inbound messages are not charged.

## Create a template

1. Agree on the category with the user: Marketing (promotions), Utility (updates on a transaction or account the customer started), or Authentication (one-time codes).
2. If the account has more than one WABA, specify `waba_id` or `sender`. The WABA must have a connected sender.
3. For each `{{n}}` placeholder in the body or header, ask the user for the sample value that goes in the template's `example`. Do not make one up or copy one from the tool schema.
4. Create the template. Meta reviews it; most reviews take minutes, manual review up to 48 hours. Read the template later to see `approved` or `rejected`.

## Statuses

- **Template:** `approved` and `flagged` can be sent. `paused`, `disabled`, and `rejected` cannot. `pending` is still in review.
- **Message:** `sent`, `delivered`, `read`, `undelivered`, `expired`, `rejected`, `unknown`. `sent` means not delivered yet; `read` is reported only when read receipts are on. Inbound messages from customers appear in the message list too.
- **Sender:** `restricted` reached its messaging limit and can only reply to customers who wrote in. `flagged` has a low quality rating.

## Pitfalls

- **Duplicate send.** Repeating a send with the same `idempotency_key` returns the original message and sends nothing. Keys match exactly, so `ORDER-1` and `order-1` are different. Keys must not start with `campaign:`.
- **Balance too low (`402`).** A charged send is refused when the account's available balance doesn't cover the message rate. A sub-account uses its master account's balance. Nothing is sent or charged: the user tops up the balance, then you send again with the same `idempotency_key`.
- **No rate for the destination (`422`).** When no WhatsApp rate is set for the recipient's country and the message category, the send is refused and nothing is sent. The user contacts support@wavix.com.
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

- A tool marked "Confirm with the user first" is called first without `confirmation_token`: that call changes and charges nothing and returns a preview with a `confirmation_token`. Show the preview and any charge, and wait for an explicit yes in the user's next message: the request itself is not that yes, even when it names every value. Then call again with the same arguments and the token. Never pass a token the user has not approved; if any argument changes, get a new preview. Deleting, charging the balance, and placing calls or messages cannot be undone.
- A timeout or error does not prove that nothing happened. Read the current state before retrying a tool that charges the balance or reaches outside Wavix.
- A successful response means Wavix accepted the request, not that a message or call was delivered. Check the status or the delivery events.
- A `403` usually means the connection lacks the tool's scope (the Scope column); it can also mean the feature is disabled for the account (wavix-troubleshooting). For a missing scope: with an API key, the user widens the key in the Wavix portal under **Administration** → **API Keys**. With OAuth, the user revokes the app under **My Account** → **Connected apps** and connects again. A tool missing over OAuth has the same cause; with an API key, refresh the connection or restart the client first.
- When a step needs a person (a Wavix administrator's approval or an action in the Wavix portal at https://app.wavix.com), say so and stop. Do not work around it with other tools.
- Phone numbers are in E.164 format; each tool's schema says whether the leading `+` is required.
- Take every value from the user, a previous tool result, or the docs below. Do not guess IDs, numbers, or settings.

## Docs

- [WhatsApp overview](https://docs.wavix.com/messaging/whatsapp/overview.md)
- [WhatsApp concepts](https://docs.wavix.com/messaging/whatsapp/concepts.md)
- [Request WhatsApp access](https://docs.wavix.com/messaging/whatsapp/request-access.md)
- [Send a WhatsApp message](https://docs.wavix.com/api-reference/whatsapp/send-a-whatsapp-message.md)
