# Setup Guide — Agent Health & Disconnection Auto-Alerter

By [NeetroX](https://neetrox.com) · ~15 minutes to go live

This guide takes you from a fresh import to a running watchdog. Follow it top to bottom.

---

## Step 0 — Before you start

You'll need:

- An **n8n** instance you can log into (self-hosted or cloud).
- Your **Wazuh Manager API** details: base URL (e.g. `https://10.0.0.5:55000`), an API **username** and **password**.
- The credentials for whichever alert channels you want: **Slack**, **Discord**, **Email (SMTP)**, **Jira**.

> 💡 The workflow ships in **dry-run mindset**: nothing is sent until you attach channel credentials and pick a destination. You can safely import and test first.

---

## Step 1 — Import the workflow

1. In n8n, open the **Workflows** list.
2. Top-right menu (**⋮**) → **Import from File**.
3. Choose `workflow/agent-health-disconnection-auto-alerter.json`.
4. The canvas opens with ~15 nodes and 3 colored sticky notes. Save it.

---

## Step 2 — Create the Wazuh Manager API credential

The **Manager Auth** node authenticates to Wazuh and hands a bearer token to **Get Agents**.

1. Click the **Manager Auth** node.
2. Under **Credential for Basic Auth**, click **Create new credential**.
3. Enter:
   - **User** = your Wazuh API username (e.g. `wazuh-wui` or a read-only user).
   - **Password** = that user's password.
4. Save. Name it something like `Wazuh Manager API`.

> 🔒 The node already has **Ignore SSL Issues** enabled, because Wazuh ships a self-signed cert by default. If you use a trusted cert, you can turn it off in the node's **Options**.

---

## Step 3 — Configure the Config node

Open the **Config** node. This is the **only** place you tune behavior. Edit the values near the top:

```js
const managerUrl = env('WAZUH_MANAGER_URL', 'https://YOUR_WAZUH_MANAGER:55000') // ← set this
```

Then set, inside `cfg`:

| Setting | What to put |
|---|---|
| `managerUrl` (above) | Your Wazuh Manager API base URL + port `55000` |
| `disconnectMins` | Minutes offline before an **alert** (default `15`) |
| `silenceMins` | Minutes with no keepalive before flagged **silent** (default `30`) |
| `escalateHours` | Hours down before **Jira escalation** (default `2`) |
| `slackChannel` / `emailTo` / `emailFrom` / `onCall` | Display targets shown in messages |
| `schedule.timezone` | Your IANA timezone, e.g. `Africa/Casablanca`, `Europe/London` |
| `schedule.businessHours` | `days` (1=Mon … 7=Sun), `start`, `end` |
| `schedule.alwaysOnAgents` | Agent **IDs or names** watched 24/7 — your servers |

> Prefer env vars over editing code? Every value reads from `AHD_*` / `WAZUH_*` environment variables first. See **CONFIGURATION.md**.

**Example — a Mon–Fri 8:00–18:00 shop in Casablanca, with two 24/7 servers:**

```js
schedule: {
  timezone: 'Africa/Casablanca',
  businessHours: { days: [1,2,3,4,5], start: '08:00', end: '18:00' },
  defaultPolicy: 'business-hours',
  alwaysOnAgents: ['001', 'ACME-DC01'],   // ← servers / NVRs / firewalls
  businessHoursAgents: [],
},
```

---

## Step 4 — Wire your alert channels

The workflow splits into two tiers:

- **Alert tier** (15 min – 2 h, or silent) → **Email + Slack + Discord**
- **Escalation tier** (down ≥ 2 h) → **Email + Slack + Discord + Jira**

You only need to configure the channels you actually use. For each, attach a credential and choose a destination. **Message content is already wired** — you don't write any text.

### 📧 Send an Email
1. Open **Send an Email**.
2. Attach an **SMTP** credential (host, port, user, password).
3. That's it — From/To/Subject/HTML body are already mapped from the alert.

### 💬 Send a message (Slack)
1. Open **Send a message**.
2. Attach a **Slack** credential (OAuth2 or Bot token).
3. Set **Channel** to your alerts channel (e.g. `#msp-alerts`).
4. Message text is already mapped.

### 🎮 Send a message1 (Discord)
1. Open **Send a message1**.
2. Easiest path: set **Connection Type → Webhook**, then paste a channel **Webhook URL** credential. (No server/channel picking needed.)
   - *Or* use **Bot Token** and select **Server + Channel**.
3. Content is already mapped.

### 🪲 Create an issue (Jira) — escalation only
1. Open **Create an issue**.
2. Attach a **Jira** credential (Jira Cloud or Server).
3. Select your **Project** and **Issue Type** (e.g. *Incident*).
4. Summary + description are already mapped.

> ⚠️ **Read the "Stateless caveat" sticky note before going live on Jira.** Because the workflow keeps no state, a machine still down on the next run will be re-alerted, and Jira would open a **new ticket every 15 min**. See *Going further* below for the one-node fix.

**Don't want a channel?** Delete that node, or disable it (select it → **D**).

---

## Step 5 — Test it (dry run)

1. Click **Execute workflow** (top bar).
2. Watch the nodes light up. Open **Evaluate Agents** → it outputs one item per **actionable** agent (disconnected / silent / out-of-policy). If everything is healthy and in-hours, it outputs nothing — that's correct.
3. To force a visible result for testing, temporarily lower `disconnectMins` to `0` in **Config**, or stop a test agent, then re-run. Remember to set it back.
4. Confirm the channel nodes fire (check Slack/Discord/Email/Jira). If a channel errors, it's almost always a missing credential or unselected destination.

---

## Step 6 — Go live

1. Set every threshold back to production values.
2. Top-right toggle → **Active**.
3. The schedule now runs every 15 minutes automatically.

✅ Done. Your MSP now sees dark endpoints within 15 minutes.

---

## Going further (recommended for production)

**Stop duplicate Jira tickets (dedup).** Add a tiny state check before **Create an issue**:

- **Option A — n8n Data Table:** key on `agent id + date`; skip creation if a row already exists today; insert after creating.
- **Option B — search-before-create:** a Jira *Search Issues* node with JQL like
  `project = OPS AND labels = agent-down AND summary ~ "<agent name>" AND statusCategory != Done`
  then an **IF** that only creates when the search returns nothing.

Both are ~2 nodes and turn this from "great alerter" into "production-grade escalation."

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| **Get Agents** returns nothing / 401 | Wrong Wazuh user/password, or token didn't pass. Check **Manager Auth** ran and returned `data.token`. |
| `self signed certificate` error | Keep **Ignore SSL Issues** on (Manager Auth → Options), already default. |
| Connection refused / timeout | n8n can't reach `:55000`. Check firewall/network between n8n and the Wazuh manager. |
| No alerts ever fire | You may be outside business hours (business-hours machines are silent then), or all agents are healthy. Lower `disconnectMins` to test. |
| Workstations alert overnight | Add them to business-hours policy (default already does this) — make sure they are **not** in `alwaysOnAgents`. |
| A server isn't watched at night | Add its **id or name** to `schedule.alwaysOnAgents`. |
| Jira opens a new ticket every 15 min | Expected (stateless). Add the dedup guard above. |

---

Built with ❤️ by **[NeetroX](https://neetrox.com)** — production SOC & MSP automations.
