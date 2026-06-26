# Configuration Reference

By [NeetroX](https://neetrox.com)

Everything is set in the **Config** node. Each value also reads from an environment
variable first (handy for multi-instance / containerized deploys), falling back to
the default shown. Edit the node, or set the env var — your choice.

---

## Connection

| Config field | Env var | Default | Meaning |
|---|---|---|---|
| `managerUrl` | `WAZUH_MANAGER_URL` | `https://YOUR_WAZUH_MANAGER:55000` | Wazuh **Manager API** base URL + port |

The agent query is built automatically:
`{managerUrl}/agents?select=status,lastKeepAlive,name,group,ip,os.name,id,version&limit=500`

> Monitoring **more than 500 agents?** Raise `limit` in the `agentsUrl` line, or
> add pagination. 500 covers the vast majority of single-manager deployments.

---

## Detection thresholds

| Config field | Env var | Default | Meaning |
|---|---|---|---|
| `disconnectMins` | `AHD_DISCONNECT_MINS` | `15` | Minutes offline (or non-`active` status) before an **alert**. Also the morning boot-up grace for business-hours machines. |
| `silenceMins` | `AHD_SILENCE_MINS` | `30` | Minutes with no keepalive before the agent is flagged **silent**. |
| `escalateHours` | `AHD_ESCALATE_HOURS` | `2` | Hours down before the **escalation tier** (Jira + on-call). |
| `includeNeverConnected` | `AHD_INCLUDE_NEVER_CONNECTED` | `false` | Include agents that registered but **never** connected. Off by default (avoids noise from half-provisioned hosts). |
| `DRY_RUN` | `AHD_DRY_RUN` | `true` | Carried on each alert item as `dryRun`. Informational flag for your own gating/branching. |

---

## Notification display targets

These appear **inside** the alert text/tickets. (The actual delivery destination —
Slack channel, Discord webhook, email server — is set on the channel nodes.)

| Config field | Env var | Default |
|---|---|---|
| `slackChannel` | `AHD_SLACK_CHANNEL` | `#msp-alerts` |
| `emailTo` | `AHD_EMAIL_TO` | `soc@your-msp.example` |
| `emailFrom` | `AHD_EMAIL_FROM` | `wazuh-bot@your-msp.example` |
| `jiraProject` | `AHD_JIRA_PROJECT` | `OPS` |
| `jiraIssueType` | `AHD_JIRA_ISSUETYPE` | `Incident` |
| `onCall` | `AHD_ONCALL` | `@oncall` |

---

## Business-hours scheduling

The headline feature: **machines that close after hours don't page anyone; servers are watched 24/7.**

```js
schedule: {
  timezone: 'UTC',                                    // IANA tz
  businessHours: { days: [1,2,3,4,5], start: '08:00', end: '18:00' },
  defaultPolicy: 'business-hours',                    // 'business-hours' | 'always-on'
  alwaysOnAgents:      [],   // ids/names watched 24/7
  businessHoursAgents: [],   // ids/names watched only in business hours
}
```

| Field | Env var | Notes |
|---|---|---|
| `timezone` | `AHD_TIMEZONE` | IANA zone, e.g. `Europe/London`, `America/New_York`, `Africa/Casablanca`. |
| `businessHours.days` | — | Weekdays as numbers, **1 = Monday … 7 = Sunday**. |
| `businessHours.start` | `AHD_BH_START` | `HH:MM`, local to `timezone`. |
| `businessHours.end` | `AHD_BH_END` | `HH:MM`. Supports **overnight** windows (e.g. `start: '22:00', end: '06:00'`). |
| `defaultPolicy` | `AHD_DEFAULT_POLICY` | Policy for any agent not in either list. |
| `alwaysOnAgents` | — | List of agent **IDs** (`'001'`) or **names** (`'ACME-DC01'`) watched around the clock. |
| `businessHoursAgents` | — | Optional explicit business-hours list. |

### Policy precedence (per agent)
1. Listed in `alwaysOnAgents` → **always-on (24/7)**
2. Else listed in `businessHoursAgents` → **business-hours**
3. Else → **`defaultPolicy`**

### How "down for" is measured
- **Always-on:** real duration = `now − lastKeepAlive`.
- **Business-hours, outside hours:** not evaluated at all (expected to be off → zero noise).
- **Business-hours, inside hours:** duration anchored to **`max(lastKeepAlive, today's opening)`**.
  So a workstation left off overnight reads as *"down 15 min into business hours"* at 08:15,
  not *"down 11 hours"* — it won't instantly trip the 2-hour escalation every morning, but it
  **will** escalate correctly if it's still dark 2 hours into the workday.

---

## Maintenance windows (ad-hoc suppression)

Silence planned outages without disabling the workflow. Add entries to
`maintenanceWindows` in **Config**. `match` can be an agent **name**, an agent
**group**, or `*` (everything).

```js
maintenanceWindows: [
  // Absolute window (one-off): suppress a group during a migration
  { match: 'web-servers', startsAt: '2026-07-01T22:00:00Z', endsAt: '2026-07-02T02:00:00Z' },

  // Recurring window: every Sunday 03:00–05:00 UTC, all agents
  { match: '*', daysOfWeek: [0], start: '03:00', end: '05:00' },
]
```

| Key | Meaning |
|---|---|
| `match` | Agent name, agent group, or `*`. |
| `startsAt` / `endsAt` | ISO timestamps for a **one-off** window. |
| `daysOfWeek` | For **recurring**: `[0–6]`, **0 = Sunday** (UTC). |
| `start` / `end` | For **recurring**: `HH:MM` (UTC). |

> Maintenance windows are evaluated in **UTC**; business hours use your configured `timezone`. Keep that distinction in mind.

---

## Output fields (per actionable agent)

Each alert item carries these, available to any node you add downstream:

| Field | Example |
|---|---|
| `name` / `id` | `ACME-PC07` / `004` |
| `client` | Wazuh agent group(s) |
| `status` | `disconnected`, `never_connected`, … |
| `policy` | `always-on` or `business-hours` |
| `ip` / `os` | `10.0.0.7` / `Windows 10` |
| `lastSeen` | last keepalive ISO time |
| `minutesDown` | policy-adjusted minutes |
| `silent` | `true` if past `silenceMins` |
| `reason` | e.g. `status=disconnected; down 124m; watch=24/7` |
| `tier` | `alert` or `escalate` |
| `notifications` | pre-built `slack` / `email` / `jira` payloads |

---

## A note on state

This workflow is **stateless** — it stores nothing between runs and needs no
database, which makes it trivial to deploy. The trade-off: a still-down agent is
re-alerted every cycle. For production Jira escalation, add a small dedup guard
(n8n Data Table or search-before-create JQL) — see **SETUP-GUIDE.md → Going further**.

---

Need the production-grade, stateful version with dedup, SLA tracking, and
multi-tenant dashboards? That's what we build at **[neetrox.com](https://neetrox.com)**.
