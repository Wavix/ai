---
name: wavix-sip-trunking
description: Create, change, and delete Wavix SIP trunks, route Wavix phone numbers to a trunk, and connect an IP-PBX, softphone, or dialer (3CX, Asterisk, FreePBX, FreeSWITCH, Zoiper, or any SIP platform) to Wavix for inbound and outbound calls. Use when the user wants to set up a SIP trunk, connect a PBX to Wavix, send a number's calls to a trunk, or find out why calls through a trunk fail. Load this skill before calling the Wavix MCP tools sip_trunks_*. Before calling my_numbers_*, load this skill or wavix-numbers-buy-configure, whichever fits the task.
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
   - **IP authentication**: Wavix accepts calls from the user's static IP addresses. A Wavix administrator must approve it, so the trunk stays pending until then.
3. Pick the Caller ID from the user's own numbers (list their numbers). A trunk has one Caller ID by default. Several Caller IDs need Caller ID Passthrough, which also needs administrator approval.
4. Ask whether to set limits: maximum call duration, simultaneous calls, and maximum call cost. Without them the account's global limits apply.
5. Create the trunk. The username is the 5-digit SIP trunk ID that Wavix generates (`name` in the result). For Digest, the password is the one set when creating the trunk.
6. To receive calls on the trunk, route a number to it: read the number first to see its current destinations, then update its `destinations` with transport `5` (SIP trunk) and the trunk's `id` as `trunk_id`.

## Connect the PBX

- Registrar and outbound proxy: `[region].wavix.net`, for example `us.wavix.net`. Regions: `us`, `nl`, `sg`, `au`.
- Port `5060` over UDP (recommended) or TCP, `5061` for TLS.
- Codecs: G.711u (PCMU) and G.722.
- For 3CX, Asterisk, FreePBX, FreeSWITCH, and Zoiper, send the user to the matching setup guide.

## Pitfalls

- **No audio or one-way audio.** Media IPs change often. The firewall must allow RTP on ports 10000-20000 from any IP address.
- **Calls blocked by the firewall.** Allow SIP from the Wavix signaling hosts. Use the DNS names; the IP addresses are in the Wavix IP addresses page.
- **IP authentication does not work yet.** It waits for administrator approval. Offer Digest in the meantime.
- **Limits reset on a trial account.** Every update on a trial account applies the trial limits: calls of at most 300 seconds and one call at a time.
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
| `my_numbers_update` | Update a phone number | `numbers:write` | Cannot be undone, Reaches outside Wavix | Confirm with the user first |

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

- [SIP Trunks API overview](https://docs.wavix.com/sip-trunking/sip-trunks.md)
- [How to create a SIP trunk](https://docs.wavix.com/sip-trunking/create-sip-trunk.md)
- [SIP Trunking setup guides](https://docs.wavix.com/sip-trunking/guides/setup-guides.md)
- [Wavix IP addresses](https://docs.wavix.com/sip-trunking/ip-allowlisting.md)
