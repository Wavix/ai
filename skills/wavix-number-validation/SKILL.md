---
name: wavix-number-validation
description: Check phone numbers with the Wavix Number Validator, one number or a batch, for validity, country, line type, carrier, ported status, risky destinations, reachability, and roaming. Use when the user wants to validate, clean, or look up phone numbers, find out whether a number is mobile or landline, which carrier it belongs to, or whether it is reachable, or check a contact list before sending SMS or placing calls. Load this skill before calling the Wavix MCP tools number_validator_*.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix number validation

Check phone numbers before you message or call them.

## Choose the request type

Ask the user what they need and pick the lightest type that answers it:

- **format**: validity, country, local and E.164 format.
- **analysis**: adds line type, MCC and MNC, current carrier, ported status, unallocated range, and risky destination.
- **validation**: adds timezone, reachability, and roaming. Reachability and roaming come back for mobile numbers in selected countries only.

## Validate

1. One number: validate it directly and read the result.
2. A list of up to 500 numbers: send one batch. A batch of 500 numbers takes about 30 seconds.
3. More than 500 numbers: set `async` to `true`. An async batch takes up to 100,000 numbers.
4. An async batch returns a request ID. Poll the results with it until `pending` is 0.
5. More than 100,000 numbers: split them into several async batches. On a Flex Pro account, the user can also upload a CSV of up to 100,000 rows in the Wavix portal at https://app.wavix.com under **Solutions** → **Number validator**.

## Read the results

- Use the validity and line type of each number to drop bad or non-mobile numbers before sending SMS.
- `error_code` is per number: `000` is success, `021` is an invalid format, `041` is a remote timeout, `091` is insufficient funds. `013` is an internal error and `042` is a failed remote query. It is separate from the HTTP status of the request.
- Each result shows what it was charged.

## Pitfalls

- **Results may be cached.** In a batch, set `force` to `true` to get a fresh validation. Validating a single number has no such option.
- **No reachability in the result.** It is mobile-only and available in selected countries. The user's account manager has the details.
- **Validation costs money.** Confirm the count and type with the user before a large batch.
- **The portal validator needs Flex Pro.** The Number Validator in the portal is for Flex Pro accounts only.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `number_validator_get` | Validate a number | `validator:read` | Cannot be undone, Charges the balance, Reaches outside Wavix | Confirm with the user first |
| `number_validator_create_bulk` | Validate multiple numbers | `validator:write` | Cannot be undone, Charges the balance, Reaches outside Wavix | Confirm with the user first |
| `number_validator_results_get` | Retrieve validation results | `validator:read` | Read-only | - |

## Rules for every Wavix skill

- A tool marked "Confirm with the user first" is called first without `confirmation_token`: that call changes and charges nothing and returns a preview with a `confirmation_token`. Show the preview and any charge, and wait for an explicit yes in the user's next message: the request itself is not that yes, even when it names every value. Then call again with the same arguments and the token. Never pass a token the user has not approved; if any argument changes, get a new preview. Deleting, charging the balance, and placing calls or messages cannot be undone.
- A timeout or error does not prove that nothing happened. Read the current state before retrying a tool that charges the balance or reaches outside Wavix.
- A successful response means Wavix accepted the request, not that a message or call was delivered. Check the status or the delivery events.
- A `403` usually means the connection lacks the tool's scope (the Scope column); it can also mean the feature is disabled for the account (wavix-troubleshooting). For a missing scope: with an API key, the user widens the key in the Wavix portal under **Administration** → **API Keys**. With OAuth, the user revokes the app under **My Account** → **Connected apps** and connects again. A tool missing over OAuth has the same cause; with an API key, refresh the connection or restart the client first.
- When a step needs a person (a Wavix administrator's approval or an action in the Wavix portal at https://app.wavix.com), say so and stop. Do not work around it with other tools.
- Phone numbers are in E.164 format; each tool's schema says whether the leading `+` is required.
- Take every value from the user, a previous tool result, or the docs below. Do not guess IDs, numbers, or settings.

## Docs

- [Number Validator API](https://docs.wavix.com/numbers/number-validator.md)
- [Number Validator](https://docs.wavix.com/numbers/number-validator-portal.md)
- [Validate multiple numbers](https://docs.wavix.com/api-reference/number-validator/validate-multiple-numbers.md)
