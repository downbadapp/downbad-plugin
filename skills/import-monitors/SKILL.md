---
name: import-monitors
description: Move uptime monitors from another monitoring service into DownBad, showing a preview before anything is created. Use when the user wants to switch to DownBad, or bring monitors over from UptimeRobot, Pingdom, Better Stack or another service. Needs a DownBad API key.
---

# Import monitors into DownBad

Convert the user's monitors from their current service into DownBad's import
format, show them a preview, and import only after they say yes.

The DownBad MCP server has no import tool, so this skill calls DownBad's
public API over HTTPS with the user's DownBad API key. A **Read** key can
preview; importing needs a **Read and write** key. The user makes keys in
DownBad under **Account › API keys**. Every request goes to
`https://downbad.app/api/public/v1`.

## Steps

1. **Get the monitors out of the old service.** Ask which service the user
   uses now, and get an export file (CSV or JSON) from them, or read that
   service's API if you can call it.

2. **Read DownBad's import format.** It is a JSON Schema, served without a
   key at `GET https://downbad.app/api/public/v1/import/schema`.

3. **Convert the monitors** into one JSON file in that format:
   - `"format": "downbad.import.v1"`
   - `"source"`: the name of the old service, such as `"UptimeRobot"`.
   - `"monitors"`: one entry per monitor, with `name`, `kind` (`url`,
     `port`, `dns`, `ssl` or `whois`), `target` (a full `https://` address
     for `url`, a host for `port`, a domain for `dns`, `ssl` and `whois`),
     `port` for port monitors, `intervalSeconds` when the service has one,
     and `bundle` (a domain such as `example.com`) when the service groups
     monitors by site.
   - Keep monitors DownBad doesn't import (keyword, ping and others) in the
     list with their own kind. The preview lists them and says why.
   - `"heartbeats"`: cron or heartbeat monitors, each with `name` and
     `schedule`, such as `{"type": "interval", "periodSeconds": 3600}` or
     `{"type": "cron", "expression": "0 3 * * *", "timezone": "UTC"}`.

4. **Preview.** This changes nothing in the user's account:
   `POST https://downbad.app/api/public/v1/import/preview` with the file as
   the JSON body and the header `Authorization: Bearer <DownBad API key>`.

5. **Show the preview** and wait for the user's answer: the bundles it will
   make, the monitors it will create, every interval it raised to the plan's
   minimum, everything it skipped with the reason, and anything over the
   plan's limits.

6. **Only after the user says yes, apply it:**
   `POST https://downbad.app/api/public/v1/import/apply` with the body
   `{"previewId": "<previewId from the preview>"}`. A preview lasts one hour;
   if it expired, preview again. Applying the same preview twice is safe: the
   second time creates nothing.

7. **Report** what was created and what was skipped, with each skipped
   item's `helpUrl`.

## Rules

- Never apply without the user's yes to the preview they saw.
- Never repeat the user's API keys back to them, and never store them in a
  file, a commit or a log.
- Don't delete or pause anything in the old service unless the user asks.
- If the API refuses a request, pass on what it says (the rule, what to do,
  and when to try again) and stop. Don't look for a way around it.
