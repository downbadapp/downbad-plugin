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

## What your agent can do

Through the DownBad MCP server, beyond monitors, incidents and alerting, your
agent can:

- **Start the day:** read **Now** (open incidents, grouped as the app groups
  them), **Soon** (certificates and domains expiring in the next 30 days) and
  the **hardening checklist** (SPF, DMARC, DNSSEC and the other checks the app
  ranks).
- **Look back:** read the history of resolved incidents, a monitor's recent
  checks and response time, a monitor's or bundle's uptime, and the alerts an
  incident sent.
- **Add a domain:** preview the monitors a **domain bundle** would make, then
  add it, folding in monitors you already have.
- **Manage a bundle:** read its report, monitors and uptime as its page shows
  them, change its alert profile, pause or resume all its monitors at once,
  look the domain up again and save the new report, and delete it, keeping
  any monitors you choose.
- **Organize:** list, create, change and delete monitor **groups**, and hand a
  group's notification profile to its monitors.
- **Act on a monitor:** mute and unmute its alerts, set a domain's auto-renew,
  run a test check now, and replace a heartbeat's ping URL.
- **Publish:** create and change **status pages**, choose their monitors, and
  assign a bundle or group to one.
- **Import:** preview an import of your monitors from another service, then
  apply it once you say yes.
- **Manage the account:** read and change how DownBad looks, which account
  emails you get and your data settings, read your firewall check header and
  give it a new value, read your notifications and mark them read, and list
  the feedback your account has sent.

## What's inside

| Path                              | What it is                                                  |
| --------------------------------- | ----------------------------------------------------------- |
| `.claude-plugin/plugin.json`      | Claude Code plugin manifest                                 |
| `.claude-plugin/marketplace.json` | Claude Code marketplace, so this repository installs as one |
| `.grok-plugin/plugin.json`        | Grok Build plugin manifest                                  |
| `.mcp.json`                       | The DownBad MCP server, for Claude Code and Grok Build      |
| `gemini-extension.json`           | Gemini CLI extension manifest, with the same MCP server     |
| `GEMINI.md`                       | Context Gemini CLI loads with the extension                 |
| `skills/`                         | The skills, one folder each with a `SKILL.md`               |
| `server.json`                     | DownBad's entry for the official MCP Registry               |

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
  DownBad's import format, previews the import through the MCP server, shows
  you the preview, and imports only after you say yes.

## What it connects to

The plugin runs no code on your machine. It declares one remote MCP server,
`downbad` at `https://mcp.downbad.app/mcp`, and calls nothing else.

The first time your agent uses `downbad`, it opens DownBad in your browser so
you can sign in and choose whether the agent may only read, or also make
changes. Your agent never sees your password.

DownBad also has a no-account address, `https://mcp.downbad.app/tools`, for
trying the health check and DownBad's status without an account. It isn't
part of the plugin; the setup guides show how to add it by hand.

The `import-monitors` skill imports through the `downbad` server's
`preview_import` and `apply_import` tools, with no key from you. It reads the
import format from DownBad's public API at
`https://downbad.app/api/public/v1`, which needs no key. Only if the `downbad`
server isn't connected does it preview and import through that API instead,
with a DownBad API key you give your agent.

## Install

### Claude Code

```sh
claude plugin marketplace add downbadapp/downbad-plugin
claude plugin install downbad@downbad
```

Then start Claude Code, type `/mcp`, choose **plugin:downbad:downbad** and sign in.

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

Reading works on every plan, Free included, and so does previewing an import.
Importing works on every plan too, Free included, within the plan's limits,
with a connection that allows changes. Any connection may send feedback.
Other changes (adding monitors, groups, status pages, maintenance, rechecks,
notes, account settings) need a paid plan and a connection that allows changes. Groups and
status pages need a plan that includes them, and rechecking from several
regions needs Pro or above. Importing and these other changes also need you
to be an Owner or Editor on the account. A refused tool says which rule refused
it and what to do.

## Privacy and support

- Privacy policy: https://downbad.app/privacy
- Terms: https://downbad.app/terms
- Support: https://downbad.app/contact

## License

MIT. See [LICENSE](LICENSE).
