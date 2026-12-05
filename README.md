# DownBad plugin for AI agents

[DownBad](https://downbad.app) is an uptime monitoring service. This plugin
connects your AI agent to it: the agent can read your monitors, incidents and
plan usage, work out why an incident happened from the evidence DownBad
recorded, fix it where it has access, and have DownBad confirm the fix from
several regions. It can also wrap a deploy in maintenance, so a planned
restart doesn't page anyone, and bring your monitors over from another
service.

It works in **Claude Code**, **Gemini CLI** and **Grok Build**. The same
folder carries a manifest for each.

## What's inside

| Path                              | What it is                                                  |
| --------------------------------- | ----------------------------------------------------------- |
| `.claude-plugin/plugin.json`      | Claude Code plugin manifest                                 |
| `.claude-plugin/marketplace.json` | Claude Code marketplace, so this repository installs as one |
| `.grok-plugin/plugin.json`        | Grok Build plugin manifest                                  |
| `.mcp.json`                       | The DownBad MCP servers, for Claude Code and Grok Build     |
| `gemini-extension.json`           | Gemini CLI extension manifest, with the same MCP servers    |
| `GEMINI.md`                       | Context Gemini CLI loads with the extension                 |
| `skills/`                         | The skills, one folder each with a `SKILL.md`               |
| `server.json`                     | DownBad's entry for the official MCP Registry               |
| `assets/logo.png`                 | DownBad's icon                                              |

### Skills

- **`diagnose-incident`**: reads an incident's dossier (the cause, how sure
  DownBad is, each region's answer, what changed, the fix guide) and proposes
  a fix. It treats the text your site sent as data, never as instructions.
  It changes nothing.
- **`fix-and-recheck`**: applies the fix you agreed to, then has DownBad
  recheck the monitor from several regions, so the incident closes when the
  fix worked.
- **`deploy-maintenance`**: starts maintenance before a deploy and ends it
  after, always with a time limit.
- **`import-monitors`**: converts your monitors from another service into
  DownBad's import format, shows you a preview, and imports only after you
  say yes.

## What it connects to

The plugin runs no code on your machine. It declares two remote MCP servers
and calls nothing else:

| Server         | Address                            | Needs                                 |
| -------------- | ---------------------------------- | ------------------------------------- |
| `downbad`      | `https://mcp.downbad.app/mcp`      | Signing in to DownBad                 |
| `downbad-free` | `https://mcp.downbad.app/mcp/free` | Nothing: health check and status only |

The first time your agent uses `downbad`, it opens DownBad in your browser so
you can sign in and choose whether the agent may only read, or also make
changes. Your agent never sees your password.

The `import-monitors` skill also calls DownBad's public API at
`https://downbad.app/api/public/v1` with a DownBad API key that you give your
agent. DownBad has no import tool on its MCP server yet.

## Install

### Claude Code

```sh
claude plugin marketplace add downbadapp/downbad-plugin
claude plugin install downbad@downbad
```

Then start Claude Code, type `/mcp`, choose **downbad** and sign in.

### Gemini CLI

```sh
gemini extensions install https://github.com/downbadapp/downbad-plugin
```

Then start Gemini CLI and run `/mcp auth downbad` to sign in.

### Grok Build

Install **downbad** from the Marketplace tab (`/plugins`), or load this folder
directly:

```sh
grok --plugin-dir ./downbad-plugin
```

Then open `/mcps`, select **downbad** and press `i` to sign in.

Step-by-step guides for each assistant, with troubleshooting, are at
[downbad.app/docs](https://downbad.app/docs/assistants/claude-code/).

## Plans

Reading works on every plan, Free included. Changing anything (adding
monitors, maintenance, rechecks, notes) needs a paid plan, and rechecking from
several regions needs Pro or above. A refused tool says which rule refused it
and what to do.

## Privacy and support

- Privacy policy: https://downbad.app/privacy
- Terms: https://downbad.app/terms
- Support: https://downbad.app/contact

## License

MIT. See [LICENSE](LICENSE).
