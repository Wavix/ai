# Wavix

The Wavix plugin connects Claude to your Wavix account and teaches it how to get Wavix tasks done. It adds the hosted Wavix Model Context Protocol (MCP) server and the Wavix agent skills. Each skill tells Claude which steps to take, in what order, and when to ask you first.

With the plugin, Claude can buy and configure phone numbers, send SMS, MMS, and WhatsApp messages, send and check two-factor authentication (2FA) codes, validate phone numbers, look up call history and recordings, set up SIP trunks, manage sub-accounts, and guide you through US 10DLC registration. It can also write the code that calls the Wavix API from your application, with the official SDKs for Node.js, Python, Ruby, and Go, including the code that places and controls calls. Claude can't place live calls itself through this plugin.

## Connect your account

The plugin connects to `https://mcp.wavix.com/mcp`. The first time Claude uses a Wavix tool, you sign in to your Wavix account in the browser. The plugin stores no API key.

Documentation: [Wavix MCP server](https://docs.wavix.com/mcp/overview).

## Install in Claude Code

In Claude Code, run:

```text
/plugin marketplace add Wavix/ai
/plugin install wavix@wavix
```

## Skills

| Skill | What it does |
|---|---|
| [wavix-2fa-otp](skills/wavix-2fa-otp/SKILL.md) | Send one-time passcodes (OTP) over SMS or voice with the Wavix 2FA API, resend a code on another channel, cancel a verification, review a 2FA service's verifications and their events, and check codes in an application. |
| [wavix-ai-voice-agent](skills/wavix-ai-voice-agent/SKILL.md) | Write the code for an AI voice agent on Wavix phone calls. |
| [wavix-api-integration](skills/wavix-api-integration/SKILL.md) | Set up code that calls the Wavix API, from creating and restricting an API key and authenticating with a Bearer token to installing the official Wavix SDK for Node.js, Python, Ruby, or Go, handling errors, retries, rate limits, and pagination, and testing in the sandbox. |
| [wavix-cdrs-recordings-analytics](skills/wavix-cdrs-recordings-analytics/SKILL.md) | Find past Wavix calls in call detail records (CDRs), get call recordings, read call transcriptions and summaries, search transcriptions for keywords or phrases, request a new transcription of a recorded call, and read Speech Analytics results for uploaded audio files. |
| [wavix-getting-started](skills/wavix-getting-started/SKILL.md) | Connect an AI client to the Wavix MCP server (OAuth sign-in or an API key as a Bearer token), check the account balance, profile, API keys, and financial statements, update the profile, and change or delete API keys (the user creates new keys in the Wavix portal). |
| [wavix-number-validation](skills/wavix-number-validation/SKILL.md) | Check phone numbers with the Wavix Number Validator, one number or a batch, for validity, country, line type, carrier, ported status, risky destinations, reachability, and roaming. |
| [wavix-numbers-buy-configure](skills/wavix-numbers-buy-configure/SKILL.md) | Search and buy Wavix phone numbers (local, mobile, national, and toll-free) by country, region, and city, check out the cart, then configure owned numbers (inbound call routing to a SIP trunk, SIP URI, or PSTN number, SMS and the inbound message callback URL, call recording, and transcription), and release numbers that are no longer needed. |
| [wavix-sip-trunking](skills/wavix-sip-trunking/SKILL.md) | Set up Wavix SIP trunks (the user creates them in the Wavix portal), change and delete them, route Wavix phone numbers to a trunk, and connect an IP-PBX, softphone, or dialer (3CX, Asterisk, FreePBX, FreeSWITCH, Zoiper, or any SIP platform) to Wavix for inbound and outbound calls. |
| [wavix-sms-mms](skills/wavix-sms-mms/SKILL.md) | Send SMS and MMS messages through Wavix, register and manage Sender IDs, track delivery status with a callback URL, read inbound messages, opt numbers out, and create short links with click metrics. |
| [wavix-sub-accounts](skills/wavix-sub-accounts/SKILL.md) | Create and manage Wavix sub-accounts under a main account, for example one per reseller customer, rename them, set their default webhooks for inbound messages and delivery reports, suspend or re-enable them, and read a sub-account's billing transactions for a date range. |
| [wavix-troubleshooting](skills/wavix-troubleshooting/SKILL.md) | Diagnose failed Wavix API calls (401 unauthorized, 403 forbidden or feature disabled, 404 not found, 400 and 422 validation errors, 409 conflicts, 429 rate limits, 500 and 503 errors, and "Something went wrong"), explain the likely cause, say whether a retry can help, and point to the next step or the right product skill. |
| [wavix-us-10dlc](skills/wavix-us-10dlc/SKILL.md) | Explain US A2P 10DLC registration on Wavix, with the order of Brand registration, optional vetting, Campaign registration, and linking phone numbers, what each step needs, what each status means, and where the user completes it (Wavix portal or 10DLC API). |
| [wavix-voice-calls](skills/wavix-voice-calls/SKILL.md) | Write the code that places and controls plain Wavix phone calls with the Wavix API or SDKs. |
| [wavix-webhooks](skills/wavix-webhooks/SKILL.md) | Receive Wavix webhooks in an application (inbound SMS and MMS, message delivery reports, call status and call events, transcription callbacks, 10DLC status events, and WhatsApp events), find where each callback URL is set, write a handler that acknowledges and processes them, verify WhatsApp event signatures, and allow the Wavix webhook IP address through a firewall. |
| [wavix-whatsapp](skills/wavix-whatsapp/SKILL.md) | Send WhatsApp messages through Wavix, as templates or as free-form replies inside the 24-hour customer service window, and track their delivery, create WhatsApp message templates and follow their Meta review, look up the account's WhatsApp Business Accounts (WABAs) and senders, and set up the webhooks that deliver WhatsApp events. |

## Support

To report a mistake in a skill, [open an issue](https://github.com/Wavix/ai/issues).

## License

[MIT](https://github.com/Wavix/ai/blob/main/LICENSE) © Wavix
