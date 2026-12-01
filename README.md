<!-- Generated file. Do not edit: changes are overwritten by the next sync. -->

# Wavix AI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Agent skills for the Wavix MCP server. Each skill tells a coding agent which Wavix tools to call, in what order, and when to ask the user first: phone numbers, SMS and MMS, voice calls, 2FA, 10DLC, WhatsApp, SIP trunking, and more.

## Install the skills

```bash
npx skills add Wavix/ai
```

## Connect the Wavix MCP server

The skills use the tools of the hosted Wavix MCP server at `https://mcp.wavix.com/mcp`. In Claude Code:

```bash
claude mcp add --transport http wavix https://mcp.wavix.com/mcp
```

[`mcp.json`](mcp.json) defines the same server for clients that read `mcpServers`; use it for any client except the Wavix Cursor plugin, which uses `cursor-mcp.json`. To connect with an API key, or to set up another client, see [Wavix MCP server](https://docs.wavix.com/mcp/overview).

## Use the Cursor plugin

This repository is also the Wavix plugin for Cursor: it adds the hosted Wavix MCP server and the skills below. Install **Wavix** from the Cursor Marketplace, then sign in to your Wavix account when Cursor asks. There is nothing to configure and no API key to set.

## Skills

| Skill | What it does |
|---|---|
| [wavix-2fa-otp](skills/wavix-2fa-otp/SKILL.md) | Send one-time passcodes (OTP) over SMS or voice with the Wavix 2FA API, check the code the user enters, resend it on another channel, cancel a verification, and review a 2FA service's verifications and their events. |
| [wavix-ai-voice-agent](skills/wavix-ai-voice-agent/SKILL.md) | Build an AI voice agent on Wavix phone calls. |
| [wavix-cdrs-recordings-analytics](skills/wavix-cdrs-recordings-analytics/SKILL.md) | Find past Wavix calls in call detail records (CDRs), get call recordings and their download links, read call transcriptions and summaries, search transcriptions for keywords or phrases, request a new transcription of a recorded call, and read Speech Analytics results for uploaded audio files. |
| [wavix-getting-started](skills/wavix-getting-started/SKILL.md) | First stop for any Wavix task. |
| [wavix-number-validation](skills/wavix-number-validation/SKILL.md) | Check phone numbers with the Wavix Number Validator, one number or a batch, for validity, country, line type, carrier, ported status, risky destinations, reachability, and roaming. |
| [wavix-numbers-buy-configure](skills/wavix-numbers-buy-configure/SKILL.md) | Search and buy Wavix phone numbers (local, mobile, national, and toll-free) by country, region, and city, check out the cart, then configure owned numbers - inbound call routing to a SIP trunk, SIP URI, or PSTN number, SMS and the inbound message callback URL, call recording, and transcription - and release numbers that are no longer needed. |
| [wavix-sip-trunking](skills/wavix-sip-trunking/SKILL.md) | Create, change, and delete Wavix SIP trunks, route Wavix phone numbers to a trunk, and connect an IP-PBX, softphone, or dialer (3CX, Asterisk, FreePBX, FreeSWITCH, Zoiper, or any SIP platform) to Wavix for inbound and outbound calls. |
| [wavix-sms-mms](skills/wavix-sms-mms/SKILL.md) | Send SMS and MMS messages through Wavix, register and manage Sender IDs, track delivery status with a callback URL, read inbound messages, opt numbers out, and create short links with click metrics. |
| [wavix-sub-accounts](skills/wavix-sub-accounts/SKILL.md) | Create and manage Wavix sub-accounts under a master account - for example one per reseller customer - rename them, set their default webhooks for inbound messages and delivery reports, suspend or re-enable them, and read a sub-account's billing transactions for a date range. |
| [wavix-troubleshooting](skills/wavix-troubleshooting/SKILL.md) | Diagnose failed Wavix API calls - 401 unauthorized, 403 forbidden or feature disabled, 404 not found, 400 and 422 validation errors, 409 conflicts, 429 rate limits, 500 and 503 errors, and "Something went wrong" - explain the likely cause, say whether a retry can help, and point to the next step or the right product skill. |
| [wavix-us-10dlc](skills/wavix-us-10dlc/SKILL.md) | Explain US A2P 10DLC registration on Wavix - the order of Brand registration, optional vetting, Campaign registration, and linking phone numbers - what each step needs, what each status means, and where the user completes it (Wavix portal or 10DLC API). |
| [wavix-voice-calls](skills/wavix-voice-calls/SKILL.md) | Place and control plain Wavix phone calls through the API. |
| [wavix-whatsapp](skills/wavix-whatsapp/SKILL.md) | Send WhatsApp messages through Wavix, as templates or as free-form replies inside the 24-hour customer service window, and track their delivery, create WhatsApp message templates and follow their Meta review, and look up the account's WhatsApp Business Accounts (WABAs) and senders. |

## License

[MIT](LICENSE) © Wavix
