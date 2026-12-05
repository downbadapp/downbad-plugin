---
name: deploy-maintenance
description: Put DownBad monitors into maintenance around a deploy, so a planned restart doesn't send alerts. Use when the user asks to deploy, release or restart a service that DownBad monitors, or to silence DownBad alerts during planned work. Needs a DownBad connection that allows changes, on a plan with maintenance.
---

# Wrap a deploy in DownBad maintenance

During maintenance DownBad keeps checking the monitors but sends no alert for
them until it ends. Use it so a deploy's restart doesn't wake anyone.

It uses these tools from the DownBad MCP server: `list_bundles`,
`list_monitors`, `list_maintenance`, `start_maintenance`, `end_maintenance`.
Starting maintenance needs a connection that allows changes, on a plan that
includes maintenance.

## Steps

1. **Find what to cover.** Call `list_bundles` and pick the bundle whose
   `domain` matches the service (a bundle is every monitor DownBad set up for
   one domain). For a single monitor instead, call `list_monitors` and pick it
   by name or address. If it's unclear which, ask the user.

2. **Start maintenance.** Call `start_maintenance` with the bundle or monitor
   ids and a `durationMinutes` a little longer than the deploy usually takes,
   such as `{ "bundleIds": ["<bundle id>"], "durationMinutes": 30 }`. Always
   set `durationMinutes`, so maintenance ends on its own if the deploy fails
   part-way or you are interrupted. Keep the window's `id` from the answer.

3. **Deploy**, the way the user's project deploys.

4. **End maintenance.** Call `end_maintenance` with the window's `id` as
   `windowId`, even if
   the deploy failed, unless the user asks you to keep it on. Alerts resume
   five minutes later, so a service still starting doesn't alert at once.

5. **Confirm.** Call `list_maintenance`: the window is no longer listed. Tell
   the user that maintenance ended, and that a monitor still failing after
   five minutes alerts as usual.

## Rules

- Never start maintenance without a `durationMinutes`.
- Don't leave maintenance on after the work is done: it silences real
  outages too.
- If `start_maintenance` is refused (no write access, or the plan doesn't
  include maintenance), say what the refusal says and ask the user whether to
  deploy without it. Don't look for a way around it.
