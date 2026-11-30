<p align="center"><img src="https://www.callhuman.es/icons/icon-512.png" width="96" alt="CallHuman"></p>

# CallHuman MCP server

[![CallHuman MCP connector](https://glama.ai/mcp/connectors/es.callhuman/callhuman/badges/score.svg)](https://glama.ai/mcp/connectors/es.callhuman/callhuman)

Let an AI agent **phone a real person, read them a message and get back the option they choose**, by keypress or by voice. Use it when an agent needs a human decision before it acts: approve a refund, confirm a deploy, authorize a payment, reconfirm a booking or acknowledge an alert.

This is a **remote MCP server** (Streamable HTTP). There is nothing to install or run:

```text
https://api.callhuman.es/mcp
```

Website: [callhuman.es](https://www.callhuman.es) · Docs: [callhuman.es/docs/mcp](https://www.callhuman.es/docs/mcp) · Official MCP Registry: `es.callhuman/callhuman`

## Connect

The first time, your browser opens CallHuman: sign in, choose the project whose plan the calls count against, and allow it (OAuth 2.1 with Dynamic Client Registration). No keys to copy.

| App | How |
|---|---|
| **Claude** (claude.ai, Desktop) | Settings → Connectors → **Add custom connector** → paste the URL |
| **Claude Code** | `claude mcp add --transport http callhuman https://api.callhuman.es/mcp`, then `/mcp` to sign in |
| **ChatGPT** | Settings → Apps & Connectors → Advanced → Developer mode → create a connector with the URL |
| **Cursor** | `mcp.json` below, then **Connect** |
| **VS Code** | `.vscode/mcp.json` below, then **Start** |
| **Cline** | MCP Servers → Remote Servers → add the URL |

```json
{
  "mcpServers": {
    "callhuman": { "url": "https://api.callhuman.es/mcp" }
  }
}
```

```json
{
  "servers": {
    "callhuman": { "type": "http", "url": "https://api.callhuman.es/mcp" }
  }
}
```

**Without a browser** (scripts, CI, n8n): send an [API key](https://www.callhuman.es/docs/quickstart) instead of signing in.

```json
{
  "mcpServers": {
    "callhuman": {
      "url": "https://api.callhuman.es/mcp",
      "headers": { "Authorization": "Bearer ch_live_xxxxxxxxxxxx" }
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `call_human` | Calls a person, reads your message and up to 9 options, and **returns the option they chose** (keypress or voice, matched by meaning). |
| `notify_human` | Calls a person and reads a one-way message (an alert, a one-time code). No options. |
| `get_call` | Status and answer of a call. Can wait until it ends. |
| `cancel_call` | Stops a queued call or hangs up one in progress. |
| `list_calls` | The project's recent calls, newest first. |
| `get_project` | Plan, calls left this cycle, limits, settings and the countries you can call. |

## Example

> **You:** Refund order 8812 if Laura approves it.
>
> **Agent:** *(calls `call_human`: "Pedro García asks for a refund of 640 euros for order 8812. Press 1 or say approve, press 2 or say reject." Laura's phone rings and she says "approve it".)*
>
> **Agent:** Laura approved it (by voice). Refund sent.

```json
{
  "to": "+34600111222",
  "message": "Hi Laura, Pedro García asks for a refund of 640 euros for order 8812.",
  "options": [
    { "id": "approve", "label": "Approve", "reply": "Done, I'll refund it now." },
    { "id": "reject", "label": "Reject", "reply": "Understood, I won't refund it." }
  ]
}
```

## Good to know

- **Not a voice AI agent.** No free-form conversation: calls are short, predictable and cheap, and the agent always gets a structured answer.
- **Real phone numbers.** Your own local number on Launch plans and above.
- **19 languages and accents**; calls to **30 countries** (most of the EU, the UK, Norway, Iceland, the US and Canada).
- **Safe for agents.** Idempotency keys so a retry never calls twice; one-time codes wrapped in `[[…]]` are spoken but never stored.
- **Transactional calls only.** Marketing and sales calls are not allowed; every call is screened before it is placed.
- **Pricing.** Requires a CallHuman account with an active plan: flat monthly or yearly fee from $19.90/month, only answered calls count, no per-minute fees. See [plans](https://www.callhuman.es/docs/limits-and-billing).

Also available as a [REST API](https://www.callhuman.es/docs/api-reference) and an [n8n community node](https://github.com/miquelgomis/n8n-nodes-callhuman).

## Privacy and support

[Privacy policy](https://www.callhuman.es/privacy) · [Terms](https://www.callhuman.es/terms) · Data hosted in the EU · Support: hello@callhuman.es

This repository holds the public listing for the hosted server; the server itself runs at `api.callhuman.es`.
