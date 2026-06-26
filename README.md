<div align="center">

# 🛰️ Agent Health & Disconnection Auto-Alerter
### A free n8n automation for Wazuh / MSP teams — by **[NeetroX](https://neetrox.com)**

*Know the moment a client endpoint goes dark — before they do.*

</div>

---

## Why this exists

Blind spots kill MSPs. A client endpoint that quietly stops reporting is a security and SLA liability — and "we didn't notice" is not a sentence you ever want to say to a customer.

This workflow watches every Wazuh agent on a **15-minute heartbeat**. The second a machine disconnects or goes silent, your team gets a **Slack / Discord / Email** alert with the agent name, client, and last-seen time. If it stays dark for **2+ hours**, it auto-opens a **Jira** ticket and escalates to on-call.

It's intentionally smart about noise: **workstations that power off after hours don't page anyone**, while **servers are watched 24/7**.

---

## What it does

| | |
|---|---|
| ⏱️ **Trigger** | Scheduled every 15 minutes |
| 🔎 **Detects** | Agents disconnected > 15 min, or silent (no keepalive) > 30 min |
| 🏢 **Business-hours aware** | Machines that close after hours are only watched during business hours; always-on assets 24/7 |
| 🧰 **Maintenance windows** | Suppresses alerts during planned maintenance |
| 📣 **Alerts** | Slack + Discord + Email to the MSP team (agent, client, last seen, reason) |
| 🚨 **Escalates** | Down > 2h → auto-creates a Jira ticket + pings on-call |
| 🧱 **Stateless** | No database required — runs anywhere n8n runs |

---

## What's in the box

```
neetrox-agent-health-alerter/
├── workflow/
│   └── agent-health-disconnection-auto-alerter.json   ← import this into n8n
├── README.md            ← you are here
├── SETUP-GUIDE.md       ← step-by-step, ~15 min to live
├── CONFIGURATION.md     ← every setting explained
└── LICENSE.txt
```

---

## Requirements

- **n8n** (self-hosted or cloud) — v1.x or newer
- **Wazuh** 4.x with the **Manager API** reachable from n8n (default port `55000`)
- A Wazuh API user (read access to `/agents` is enough)
- At least one alert channel: **Slack**, **Discord**, **Email (SMTP)**, and/or **Jira**

---

## 60-second quick start

1. In n8n: **Workflows → Import from File →** select `workflow/agent-health-disconnection-auto-alerter.json`.
2. Open the **Config** node and set your Wazuh Manager URL + business hours.
3. On **Manager Auth**, attach an HTTP **Basic Auth** credential (your Wazuh API user/password).
4. Attach credentials to the channel nodes you want (Slack / Discord / Email / Jira).
5. Click **Execute workflow** to test, then toggle the workflow **Active**.

👉 Full walkthrough with every click: **[SETUP-GUIDE.md](SETUP-GUIDE.md)**

---

## Like this? There's more.

This is a free lead magnet from **NeetroX** — we build production SOC & MSP automations (Wazuh SOAR, phishing triage, alert noise reduction, multi-tenant dashboards).

🔗 **[neetrox.com](https://neetrox.com)**

---

<div align="center">
<sub>Free to use and modify. Not for resale. No warranty — test before production. © NeetroX.</sub>
</div>
