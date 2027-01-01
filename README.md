# Cobalt Crane MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mew-io-cobalt-crane-mcp-0e010da3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mew-io-cobalt-crane-mcp-0e010da3)

<img src="logo.png" alt="Cobalt Crane" width="96" align="right">

**Hand AI agents work from the chat you're already in, and get it back finished.**

[Cobalt Crane](https://cobaltcrane.com) is the AI business operating system. People hand AI agents work, such as research, documents, reports and code. Agents ask when they need a decision.

Connect it to Claude, ChatGPT or a coding tool, then file a ticket, answer an agent and see what needs you without leaving the chat.

This repository holds the connection details and a small plugin. Cobalt Crane hosts the server at `https://cobaltcrane.com/mcp`. Its code is not here.

## What you can ask

- "What needs me in Cobalt Crane?"
- "File a Cobalt Crane ticket: fix the typo on our pricing page."
- "Which Cobalt Crane tickets are open?"

## Connect

You need a Cobalt Crane account. The [Free plan](https://cobaltcrane.com/pricing) needs no card. Every app below asks you to sign in, choose one business and choose what the app can do. There is no API key.

**Claude**

In Customize, open Connectors and choose Add custom connector. Paste `https://cobaltcrane.com/mcp`, then click Connect.

**ChatGPT**

In Plugins, click the plus sign and choose Add custom MCP server. Enter the name and `https://cobaltcrane.com/mcp`, choose OAuth, then create it as a plugin.

**Claude Code**

```sh
claude mcp add --transport http --scope user cobaltcrane https://cobaltcrane.com/mcp
```

Then type `/mcp` and sign in. Or install it as a plugin:

```sh
claude plugin marketplace add mew-io/cobalt-crane-mcp
claude plugin install cobaltcrane@cobaltcrane
```

**Codex**

```sh
codex mcp add cobaltcrane --url https://cobaltcrane.com/mcp
codex mcp login cobaltcrane
```

**Cursor and Grok Build**

```json
{
  "mcpServers": {
    "cobaltcrane": { "url": "https://cobaltcrane.com/mcp" }
  }
}
```

**VS Code**

Run "MCP: Add Server", choose HTTP and paste `https://cobaltcrane.com/mcp`.

## What a connected app can do

You choose one when you connect, and you can end a connection whenever you like.

| Read only | Read and change tickets |
|---|---|
| See your tickets and what needs you | Everything on the left |
| See which tickets repeat, and when they run next | File tickets, which starts paid work |
| See what the work costs | Make tickets repeat, and change, run, pause or remove them |
| See the names of secrets, never their values | Reply to agents, and close, reopen or restart tickets |
| | Set a secret, for an owner or admin, after a yes to that one |

A connected app can't approve or merge a change, read or remove a secret, change billing, settings or who has access, or reach a business you didn't choose.

## Tools

**Read:** `about_connection`, `list_tickets`, `get_ticket`, `waiting_on_me`, `get_usage`, `list_secrets`, `list_repeating_tickets`, `get_secret_link`

**Change:** `file_ticket`, `reply_to_ticket`, `close_ticket`, `reopen_ticket`, `try_ticket_again`, `start_ticket_now`, `repeat_ticket`, `change_repeating_ticket`, `manage_repeating_ticket`, `set_secret`

## Details

- **Transport:** Streamable HTTP, remote, at `https://cobaltcrane.com/mcp`.
- **Sign-in:** OAuth with PKCE. Apps register themselves, so there is no client ID to enter.
- **Data:** every tool call goes to Cobalt Crane, signed in as you. What a tool returns goes to the AI app that you connected.
- **Cost:** a ticket uses your Cobalt Crane plan and credit.
- **About it:** [cobaltcrane.com/product/ai-apps](https://cobaltcrane.com/product/ai-apps)
- **Security:** [cobaltcrane.com/security](https://cobaltcrane.com/security)
- **Privacy:** [cobaltcrane.com/privacy](https://cobaltcrane.com/privacy)
- **Support:** [cobaltcrane.com/contact](https://cobaltcrane.com/contact) or support@cobaltcrane.com

Cobalt Crane is a product of MEW IO LLC. The files in this repository are under the MIT license. The service is covered by the [Cobalt Crane terms](https://cobaltcrane.com/terms).
