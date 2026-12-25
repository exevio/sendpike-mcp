<img src="logo.svg" alt="SendPike" width="88">

# SendPike MCP server

[SendPike](https://sendpike.com) sends the email your app depends on: sign-in codes, password resets and notifications. Connect your AI assistant and ask why a message did not arrive, check delivery, or set up a new app.

| | |
|---|---|
| **Address** | `https://mcp.sendpike.com` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth in the browser, or a token |

You need a [SendPike account](https://app.sendpike.com).

## Connect

**Claude Code**

```bash
claude mcp add --transport http sendpike https://mcp.sendpike.com
```

**VS Code**: [install SendPike](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522sendpike%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.sendpike.com%2522%257D), or add it to `.vscode/mcp.json`:

```json
{
  "servers": {
    "sendpike": { "type": "http", "url": "https://mcp.sendpike.com" }
  }
}
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/exevio/sendpike-mcp
```

**Claude and other chat apps**: add a custom connector with the address above and sign in. For **ChatGPT**, use `https://mcp.sendpike.com/chatgpt`.

## What to ask

- Why did ana@example.net not get the sign-in code?
- How much mail bounced in Parkly this week, and why?
- Is example.com set up correctly?
- Add a project Parkly with the domain example.com and send me a test email.

## Tools

| Tool | Kind | What it does |
|---|---|---|
| `list_projects` | Read | Your projects, with 30-day counts and health |
| `get_stats` | Read | Volume, delivery and bounce numbers |
| `search_activity` | Read | Finds messages by recipient, tag, status or time |
| `get_message` | Read | The full journey of one message, explained |
| `list_suppressions` | Read | Who is suppressed, and why |
| `check_domain` | Read | Domain status, and what to fix |
| `send_email` | Write | Sends one message |
| `reactivate_recipient` | Write | Takes an address off the suppression list |
| `create_project` | Write | Creates a project |
| `add_domain` | Write | Adds a domain and answers its DNS records |

## You stay in control

- An assistant reaches only the one space you choose.
- It only reads, until an owner or admin allows it to send and change things.
- Every call is in the audit log, and you can disconnect an assistant at any time.

## Links

[Documentation](https://sendpike.com/docs/mcp/) · [Privacy](https://sendpike.com/legal/privacy/) · [Terms](https://sendpike.com/legal/terms/) · [support@sendpike.com](mailto:support@sendpike.com)

SendPike is a hosted service. This repository holds its connection details, not its code.
