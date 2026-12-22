# Wavix AI

This repository holds [Agent Skills](https://agentskills.io/specification) for Wavix, one directory per skill under `skills/`. A skill that calls tools has a Tools table; each tool's own description comes from the Wavix Model Context Protocol (MCP) server. A guide skill, such as `wavix-us-10dlc`, has no Tools table: the user performs the steps that change something, and the agent only reads. A skill with more detail than fits in its `SKILL.md` keeps it in `references/` next to it and lists those files under **References**.

## Using the skills

- Before calling Wavix MCP tools, load the skill whose description matches the task. A skill that calls tools lists them, the scope each one needs, and which calls need the user's confirmation.
- To write code that calls the Wavix API, load `wavix-api-integration` first, then the skill for the task. Its API and SDK table gives the endpoint and the SDK method of each call. The code authenticates with an API key and doesn't use the MCP server.
- The Wavix MCP server is `https://mcp.wavix.com/mcp`. Client setup: https://docs.wavix.com/mcp/overview.
- The root `plugin.json` and `mcp.json` make this repository an [Agent Plugins](https://agent-plugins.org/specification) plugin. Manifests for one client live in folders named after that client, such as `.cursor-plugin/`, and use the same `skills/` folder. The Claude plugin is the folder `claude/`, with its own copy of the skills in `claude/skills/`.

## Changing the skills

The skills under `skills/` and the files `.antigravity-plugin/plugin.json`, `.cursor-plugin/mcp.json`, `.cursor-plugin/plugin.json`, `AGENTS.md`, `README.md`, `assets/icon.svg`, `assets/logo.svg`, `claude/.claude-plugin/plugin.json`, `claude/.mcp.json`, `claude/README.md`, `claude/assets/icon.svg`, `claude/skills/`, `mcp.json`, `mcp_config.json`, and `plugin.json` are generated and replaced by the next sync, so edits made to them here are lost. To report a mistake in a skill, open an issue.

## Skills

| Skill | What it does |
|---|---|
| [wavix-2fa-otp](skills/wavix-2fa-otp/SKILL.md) | Send one-time passcodes (OTP) over SMS or voice with the Wavix 2FA API, resend a code on another channel, cancel a verification, review a 2FA service's verifications and their events, and check codes in an application. |
| [wavix-ai-voice-agent](skills/wavix-ai-voice-agent/SKILL.md) | Build an AI voice agent on Wavix phone calls. |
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
| [wavix-voice-calls](skills/wavix-voice-calls/SKILL.md) | Place and control plain Wavix phone calls through the API. |
| [wavix-webhooks](skills/wavix-webhooks/SKILL.md) | Receive Wavix webhooks in an application (inbound SMS and MMS, message delivery reports, call status and call events, transcription callbacks, 10DLC status events, and WhatsApp events), find where each callback URL is set, write a handler that acknowledges and processes them, verify WhatsApp event signatures, and allow the Wavix webhook IP address through a firewall. |
| [wavix-whatsapp](skills/wavix-whatsapp/SKILL.md) | Send WhatsApp messages through Wavix, as templates or as free-form replies inside the 24-hour customer service window, and track their delivery, create WhatsApp message templates and follow their Meta review, look up the account's WhatsApp Business Accounts (WABAs) and senders, and set up the webhooks that deliver WhatsApp events. |
