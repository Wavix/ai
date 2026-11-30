---
name: wavix-sub-accounts
description: Create and manage Wavix sub-accounts under a master account - for example one per reseller customer - rename them, set their default webhooks for inbound messages and delivery reports, suspend or re-enable them, and read a sub-account's billing transactions for a date range. Use when the user wants to add a customer as a sub-account, list or find their sub-accounts, change a sub-account's SMS or delivery report webhook, suspend or reactivate a sub-account, or see what a sub-account was charged. Load this skill before calling the Wavix MCP tools sub_accounts_*.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix sub-accounts

Create and manage sub-accounts under the user's master account and read what each one was charged.

## Create a sub-account

1. List the existing sub-accounts. If one already exists for this customer, use it instead of creating a duplicate.
2. Ask the user for the sub-account name.
3. Ask whether to set default webhooks: `sms_endpoint` receives inbound messages, and `dlr_endpoint` receives delivery reports.
4. Create the sub-account. Through these tools the result shows only `redacted_api_key`, the last 4 characters of the new key; the full `api_key` is never returned here. Give the user the sub-account `id` and those 4 characters, and tell them the full key is not shown through this connection. Never present the 4 characters as the key.

## Manage a sub-account

1. Find the sub-account by listing (filter by status `enabled` or `disabled`) and read it by `id`.
2. Every update overwrites the values it sends, so show the user the sub-account and each old and new value, and wait for a yes before updating. Send only the fields that change; the others stay as they are.
3. To suspend a sub-account, set its status to `disabled`. To reactivate it, set `enabled`. Name the sub-account when asking.

There is no delete for sub-accounts in the API. Suspend one with `disabled` instead.

## Read transactions

1. Find the sub-account's `id`.
2. Ask the user for the date range. Both a start and an end date are required; both are inclusive.
3. List the sub-account's transactions for that range. Narrow by transaction type codes only when the user names them.
4. Results are paginated. Read further pages when the user needs the whole range.
5. Each transaction shows its amount, the sub-account balance after it, the date, and details. Report these as returned; do not compute totals the user did not ask for.

## Statuses

- `enabled`: the sub-account is active and can be used.
- `disabled`: the sub-account is suspended.

## Pitfalls

- **Restricted API key.** On a restricted key, the `subaccounts` resource must allow Read to list and read, and Write to create or update. API keys are managed in the Wavix portal under **Administration → API Keys**.
- **Transactions temporarily unavailable (`503`).** Try again later.
- **Sub-account not found (`404`).** Check the `id` by listing the sub-accounts again.
- **WhatsApp for a sub-account.** Sub-accounts cannot request WhatsApp access; only the main account can.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `sub_accounts_list` | List sub-accounts | `subaccounts:read` | Read-only | - |
| `sub_accounts_create` | Create a sub-account | `subaccounts:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `sub_accounts_get` | Retrieve a sub-account | `subaccounts:read` | Read-only | - |
| `sub_accounts_update` | Update a sub-account | `subaccounts:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |
| `sub_accounts_transactions_list` | List sub-account transactions | `subaccounts:read` | Read-only | - |

## Rules for every Wavix skill

- A tool marked "Confirm with the user first" is called first without `confirmation_token`: that call changes and charges nothing and returns a preview with a `confirmation_token`. Show the preview and any charge, and wait for an explicit yes in the user's next message: the request itself is not that yes, even when it names every value. Then call again with the same arguments and the token. Never pass a token the user has not approved; if any argument changes, get a new preview. Deleting, charging the balance, and placing calls or messages cannot be undone.
- A timeout or error does not prove that nothing happened. Read the current state before retrying a tool that charges the balance or reaches outside Wavix.
- A successful response means Wavix accepted the request, not that a message or call was delivered. Check the status or the delivery events.
- A `403` usually means the connection lacks the tool's scope (the Scope column); it can also mean the feature is disabled for the account (wavix-troubleshooting). For a missing scope: with an API key, the user widens the key in the Wavix portal under **Administration** → **API Keys**. With OAuth, the user revokes the app under **My Account** → **Connected apps** and connects again. A tool missing over OAuth has the same cause; with an API key, refresh the connection or restart the client first.
- When a step needs a person (a Wavix administrator's approval or an action in the Wavix portal at https://app.wavix.com), say so and stop. Do not work around it with other tools.
- Phone numbers are in E.164 format; each tool's schema says whether the leading `+` is required.
- Take every value from the user, a previous tool result, or the docs below. Do not guess IDs, numbers, or settings.

## Docs

- [Create a sub-account](https://docs.wavix.com/api-reference/sub-accounts/create-a-sub-account.md)
- [Update a sub-account](https://docs.wavix.com/api-reference/sub-accounts/update-a-sub-account.md)
- [List sub-account transactions](https://docs.wavix.com/api-reference/sub-accounts/list-sub-account-transactions.md)
- [Authentication](https://docs.wavix.com/api-reference/authentication.md)
