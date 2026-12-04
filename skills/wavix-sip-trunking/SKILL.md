---
name: wavix-sip-trunking
description: Create, change, and delete Wavix SIP trunks, route Wavix phone numbers to a trunk, and connect an IP-PBX, softphone, or dialer (3CX, Asterisk, FreePBX, FreeSWITCH, Zoiper, or any SIP platform) to Wavix for inbound and outbound calls. Use when the user wants to set up a SIP trunk, connect a PBX to Wavix, send a number's calls to a trunk, or find out why calls through a trunk fail. Also covers doing this from an application's code with the Wavix API or SDKs. Load this skill before calling the Wavix MCP tools sip_trunks_*. Before calling my_numbers_*, load this skill or wavix-numbers-buy-configure, whichever fits the task.
metadata:
  author: wavix
  generated: 'true'
---

<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix SIP trunking

A SIP trunk connects the user's IP-PBX or calling platform to Wavix to make and receive calls.

## Set up a trunk

1. List the existing trunks. If one already fits, change it instead of creating a duplicate. An update overwrites the values it sends, so show the user each old and new value and wait for a yes. Send only the fields that change.
2. Choose the authentication method with the user:
   - **Digest**: the PBX signs in with a username and password. Works without a static IP.
   - **IP authentication**: the user gives the public static IP of their SIP endpoint in `host_request`, and Wavix authenticates all SIP traffic from that IP. The Wavix team reviews the request: the trunk's `status` is `pending` until then, and `rejected` if the review fails. A `pending` or `rejected` trunk can't place calls. Not available on trial accounts.
3. Pick the Caller ID from the user's own numbers (list their numbers). A trunk has one Caller ID by default. To allow any active or verified number on the account as the Caller ID, set `multiple_numbers` to `true`; this clears the trunk's single Caller ID. Caller ID Passthrough (`passthrough`) is a separate setting that needs administrator approval.
4. Ask whether to set limits: maximum call duration, simultaneous calls, and maximum call cost. Without them the account's global limits apply.
5. Create the trunk. The username is the 5-digit SIP trunk ID that Wavix generates (`name` in the result). For Digest, the password is the one set when creating the trunk.
6. To receive calls on the trunk, route a number to it: find the number's record `id` by listing the numbers with `search` set to the phone number, read the number to see its current destinations, then update its `destinations` with transport `5` (SIP trunk), the trunk's login (`name`) as `destination`, the trunk's `id` as `trunk_id`, and a `priority`.

## In your code

Load wavix-api-integration before writing code: it has the SDK package names, the client setup, and error handling.

1. Store the trunk's record `id` and its 5-digit login (`name`) from the create response. The PBX signs in with the login and the password set at creation.
2. An update overwrites every value it sends: send only the fields that change.
3. To route a number to the trunk, update the number's `destinations` with transport `5`, the login as `destination`, and the trunk's `id` as `trunk_id` (wavix-numbers-buy-configure).
4. With IP authentication, check the trunk's `status` before placing calls: `pending` is still under review, `rejected` was refused.
5. On a trial account, every update applies the trial limits again.

## Connect the PBX

- Registrar and outbound proxy: `[region].wavix.net`, for example `us.wavix.net`. Regions: `us`, `nl`, `sg`, `au`.
- Port `5060` over UDP (recommended) or TCP, `5061` for TLS.
- Codecs: G.711u (PCMU) and G.722.
- For 3CX, Asterisk, FreePBX, FreeSWITCH, and Zoiper, send the user to the matching setup guide.

## Pitfalls

- **No audio or one-way audio.** Media IPs change often. The firewall must allow RTP on ports 10000-20000 from any IP address.
- **Calls blocked by the firewall.** Allow SIP from the Wavix signaling hosts. Use the DNS names; the IP addresses are on the Wavix IP addresses page.
- **IP authentication does not work yet.** Read the trunk's `status`: `pending` is still under review, `rejected` was refused. Offer Digest in the meantime.
- **Limits reset on a trial account.** Every update on a trial account applies the trial limits: calls of at most 300 seconds and one call at a time.
- **`404` on a trunk.** No trunk has that `id`, or the account is not provisioned for SIP trunks. If the `id` came from the trunk list, the account is not set up for trunks: tell the user and stop.
- **Trunk login is not its ID.** In a number's destinations, a SIP trunk destination holds the trunk's 5-digit login (`name`, for example `74753`), not its record `id`. To read that trunk, use the destination's `trunk_id`, or find the trunk by `name` in the trunk list.
- **Deleting a trunk** is permanent and stops call routing through it at once. Check which numbers route to it first.

## Tools

Parameters come from each tool's schema.

| MCP tool | What it does | Scope | Effect | Before calling |
|---|---|---|---|---|
| `sip_trunks_list` | List SIP trunks | `trunks:read` | Read-only | - |
| `sip_trunks_get` | Retrieve a SIP trunk | `trunks:read` | Read-only | - |
| `sip_trunks_create` | Create a SIP trunk | `trunks:write` | Changes account data | Show the user what will change |
| `sip_trunks_update` | Update a SIP trunk | `trunks:write` | Cannot be undone | Confirm with the user first |
| `sip_trunks_delete` | Delete a SIP trunk | `trunks:write` | Cannot be undone | Confirm with the user first |
| `my_numbers_list` | List phone numbers | `numbers:read` | Read-only | - |
| `my_numbers_get` | Retrieve a phone number | `numbers:read` | Read-only | - |
| `my_numbers_update` | Update a phone number | `numbers:write` | Cannot be undone, reaches outside Wavix | Confirm with the user first |

## API and SDK

In code, each tool is this API endpoint and SDK method (setup: wavix-api-integration). The method is named as in the Node.js SDK; wavix-api-integration shows the name in Python, Ruby, and Go. Each call takes the tool's parameters, named as in the SDK's `reference.md`.

| MCP tool | API | SDK method |
|---|---|---|
| `sip_trunks_list` | `GET /v1/trunks` | `client.sipTrunks.list` |
| `sip_trunks_get` | `GET /v1/trunks/{id}` | `client.sipTrunks.get` |
| `sip_trunks_create` | `POST /v1/trunks` | `client.sipTrunks.create` |
| `sip_trunks_update` | `PUT /v1/trunks/{id}` | `client.sipTrunks.update` |
| `sip_trunks_delete` | `DELETE /v1/trunks/{id}` | `client.sipTrunks.delete` |
| `my_numbers_list` | `GET /v1/numbers` | `client.numbers.list` |
| `my_numbers_get` | `GET /v1/numbers/{id}` | `client.numbers.get` |
| `my_numbers_update` | `PATCH /v1/numbers/{id}` | `client.numbers.update` |

## Related skills

- wavix-api-integration
- wavix-numbers-buy-configure

## Rules for every Wavix skill

- A tool marked "Confirm with the user first" is called first without `confirmation_token`: that call changes and charges nothing and returns a preview with a `confirmation_token`. Show the preview and any charge, and wait for an explicit yes in the user's next message: the request itself is not that yes, even when it names every value. Then call again with the same arguments and the token. Never pass a token the user has not approved; if any argument changes, get a new preview. Deleting, charging the balance, placing a call, and sending a message cannot be undone.
- A timeout or error does not prove that nothing happened. Read the current state before retrying a tool that charges the balance or reaches outside Wavix.
- A successful response means Wavix accepted the request, not that a message or call was delivered. Check the status or the delivery events.
- A `403` usually means the connection lacks the tool's scope (the Scope column of the Tools table, when the skill has one); it can also mean the feature is disabled for the account (wavix-troubleshooting). For a missing scope: with an API key, the user widens the key in the Wavix portal under **Administration** → **API keys**. With OAuth, the user revokes the app under **Administration** → **Connected apps** and connects again. If a tool is missing over OAuth, the cause is the same. If a tool is missing with an API key, refresh the connection or restart the client first.
- When a step needs a person (a Wavix administrator's approval or an action in the Wavix portal at https://app.wavix.com), say so and stop. Do not work around it with other tools.
- Phone numbers are in E.164 format; each tool's schema says whether the leading `+` is required.
- Take every value from the user, a previous tool result, or the docs below. Do not guess IDs, numbers, or settings.

## Docs

- [SIP Trunks API overview](https://docs.wavix.com/sip-trunking/sip-trunks.md)
- [How to create a SIP trunk](https://docs.wavix.com/sip-trunking/create-sip-trunk.md)
- [SIP Trunking setup guides](https://docs.wavix.com/sip-trunking/guides/setup-guides.md)
- [Wavix IP addresses](https://docs.wavix.com/sip-trunking/ip-allowlisting.md)
