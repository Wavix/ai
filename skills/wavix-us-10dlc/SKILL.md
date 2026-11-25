---
name: wavix-us-10dlc
description: Explain US A2P 10DLC registration on Wavix - the order of Brand registration, optional vetting, Campaign registration, and linking phone numbers - what each step needs, what each status means, and where the user completes it (Wavix portal or 10DLC API). This skill only guides; the user submits every step. Use when the user asks how to send SMS from US local numbers, what 10DLC is, how to register a Brand or Campaign, why a Brand is UNVERIFIED, why a Campaign is pending or declined, or why messages from a US local number are blocked as an inactive Campaign. Load this skill before calling the Wavix MCP tools ten_dlc_*; it explains why those calls are left to the user.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix US 10DLC registration

Guide the user through registering a 10DLC Brand and Campaign so they can send A2P messages from US local 10-digit numbers.

## Do not submit anything

Explain the steps and statuses, then let the user act. Every step is done by the user in the Wavix portal (https://app.wavix.com) or through the 10DLC API. Several steps charge non-refundable fees, so never submit a Brand, vetting, Campaign, or number link yourself.

## When 10DLC is needed

Only when the sender is a US local 10-digit number. Toll-free numbers and short codes do not need it.

Before the Campaign step, the account needs an active US local phone number. Carriers set message throughput after registration, based on the Brand details and message content, so accurate details matter.

## Order of steps

1. **Register the Brand.** The user gives the company's legal identity: legal name, EIN (US) or Tax ID, address, contact details, and entity type. The Campaign Registry (TCR) verifies the EIN or Tax ID, legal name, and legal address, so they must match official records exactly. Submitting charges a non-refundable Brand registration fee.
   - **Quick** registration is for sole proprietors without an EIN or Tax ID. It allows a single 10DLC number and low throughput.
   - **Standard** registration needs full company details and gives higher throughput.
2. **Vetting (optional).** External vetting can unlock special use cases, raise throughput, or help a Brand pass verification. Providers are `AEGIS`, `CV`, and `WMC`. It charges a vetting fee. An existing external vetting can be imported instead.
3. **Register a Campaign.** Only after the Brand is `VERIFIED` or `VETTED_VERIFIED`. The user declares a use case, a detailed description, the opt-in workflow, message samples, content attributes, and STOP, START, and HELP keywords with their replies. The use case cannot be changed after creation. Campaigns are billed for the first three months upfront, then renew monthly. Review can take several days.
4. **Link phone numbers.** The user links US local numbers on their account to the Campaign. Wavix creates a Sender ID for each number automatically. Provisioning can take several hours.

To be notified of status changes, the user can subscribe 10DLC webhooks for `brand`, `campaign`, and `number` events.

## Status meanings

- **Brand:** `REVIEW` (verification in progress), `VERIFIED` (passed), `UNVERIFIED` (did not pass), `VETTED_VERIFIED` (also passed third-party vetting), `SUSPENDED` (blocked from sending).
- **Campaign:** `REVIEW`, `APPROVED` (can send), `DECLINED` (rejected in review), `DELETED`, `EXPIRED` (registration lapsed), `SUSPENDED` (blocked from sending), `PORTED_OUT` (moved to another provider).
- **Number:** only numbers with status `APPROVED` can be used as Sender IDs.

## Pitfalls

- **Brand is `UNVERIFIED`.** Correct the legal name, address, or EIN/Tax ID and resubmit. If the details are already correct, the user can file an identity appeal with supporting evidence.
- **Editing a Brand.** Changing identity fields resets the Brand to `UNVERIFIED` and resubmits it. A `VETTED_VERIFIED` Brand or one with active Campaigns cannot be updated or deleted.
- **Entity type.** `GOVERNMENT` and `NON_PROFIT` are for US organizations only; others use `PRIVATE_PROFIT`. `PUBLIC_PROFIT` needs the stock exchange and ticker.
- **Message samples.** Some use cases need at least two samples. The "Qualify a 10DLC Brand for a use case" method shows what a use case requires.
- **Number already in a Campaign.** Each number can belong to only one Campaign. Unlink it first.
- **Numbers linked early.** Numbers can be linked before the Campaign is approved, but outbound messages work only after approval.
- **Deleting a Campaign.** Its numbers can no longer be used as Sender IDs.
- **Messages blocked as spam or inactive Campaign.** Content, links, and traffic must match the registered Campaign and use case. See the 10DLC errors in the SMS troubleshooting guide.

## Tools

This skill is guidance only. Do not call Wavix tools to carry it out; explain the steps and let the user perform them.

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

- [10DLC Brand and Campaign registration](https://docs.wavix.com/messaging/10dlc.md)
- [10DLC API](https://docs.wavix.com/messaging/10dlc-api.md)
- [Register a 10DLC Campaign](https://docs.wavix.com/api-reference/10dlc/register-a-10dlc-campaign.md)
- [SMS troubleshooting guide](https://docs.wavix.com/messaging/troubleshooting.md)
