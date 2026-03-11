<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DAX — Automated Door Access by Reservation</h1>
<p><strong>Vendor:</strong> <a href="https://claude.ai/chat/344208dd-bcc6-4a59-b873-6d5d77fe46dd#">Detrios</a> &lt;!-- TODO: Detrios vendor site --&gt;<br>
<strong>Product:</strong> DAX<br>
<strong>District Deployment:</strong> Hillsboro School District<br>
<strong>Primary Contact:</strong> Emmanuel (HSD IT/Facilities)</p>
<hr>
<h2>What is DAX?</h2>
<p>DAX is a licensed platform from Detrios that automates physical door access based on facility reservation schedules. It connects HSD's reservation system (Facilitron) to the district's access control system (Lenel OnGuard), unlocking and relocking doors automatically based on approved reservation times — with no manual intervention required.</p>
<p>HSD's responsibilities are limited to <strong>configuration and integration management</strong>. DAX itself is a licensed product; its application code is not modified by district staff.</p>
<hr>
<h2>System at a Glance</h2>
<pre><code>┌─────────────────────┐         ┌──────────────────────────┐
│     Facilitron      │◄───────►│   DAX (on HILLDAX)       │
│  (Reservations)     │  API    │                          │
└─────────────────────┘         │  - Imports reservations  │
                                │  - Applies room→reader   │
┌─────────────────────┐         │    mappings              │
│  Lenel OnGuard      │◄───────►│  - Sends unlock/relock   │
│  (Access Control)   │  OA API │    commands on schedule  │
└─────────────────────┘         └──────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│              Auto-Notifier (Retool Workflow)             │
│                                                         │
│  Runs daily → pulls next-day events from Facilitron →   │
│  applies room→reader mappings → emails renters with     │
│  door access details and timeframes                     │
└─────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Wiki Pages</h2>

Page | Description
-- | --
DAX Application | The licensed DAX product — how it works, server info, vendor details
Auto-Notifier | The homegrown Retool Workflow that emails renters daily door access summaries
Configuration | Room-to-Reader mappings and API credential references
Runbook | Common operational tasks and troubleshooting procedures

</body></html><!--EndFragment-->
</body>
</html># DAX — Automated Door Access by Reservation

**Vendor:** [[Detrios](https://claude.ai/chat/344208dd-bcc6-4a59-b873-6d5d77fe46dd#)](#) <!-- TODO: Detrios vendor site -->  
**Product:** DAX  
**District Deployment:** Hillsboro School District  
**Primary Contact:** Emmanuel (HSD IT/Facilities)

---

## What is DAX?

DAX is a licensed platform from Detrios that automates physical door access based on facility reservation schedules. It connects HSD's reservation system (Facilitron) to the district's access control system (Lenel OnGuard), unlocking and relocking doors automatically based on approved reservation times — with no manual intervention required.

HSD's responsibilities are limited to **configuration and integration management**. DAX itself is a licensed product; its application code is not modified by district staff.

---

## System at a Glance

```
┌─────────────────────┐         ┌──────────────────────────┐
│     Facilitron      │◄───────►│   DAX (on HILLDAX)       │
│  (Reservations)     │  API    │                          │
└─────────────────────┘         │  - Imports reservations  │
                                │  - Applies room→reader   │
┌─────────────────────┐         │    mappings              │
│  Lenel OnGuard      │◄───────►│  - Sends unlock/relock   │
│  (Access Control)   │  OA API │    commands on schedule  │
└─────────────────────┘         └──────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│              Auto-Notifier (Retool Workflow)             │
│                                                         │
│  Runs daily → pulls next-day events from Facilitron →   │
│  applies room→reader mappings → emails renters with     │
│  door access details and timeframes                     │
└─────────────────────────────────────────────────────────┘
```

---

## Wiki Pages

| Page | Description |
|---|---|
| [[DAX Application](https://claude.ai/chat/DAX-Application)](DAX-Application) | The licensed DAX product — how it works, server info, vendor details |
| [[Auto-Notifier](https://claude.ai/chat/Auto-Notifier)](Auto-Notifier) | The homegrown Retool Workflow that emails renters daily door access summaries |
| [[Configuration](https://claude.ai/chat/Configuration)](Configuration) | Room-to-Reader mappings and API credential references |
| [[Runbook](https://claude.ai/chat/Runbook)](Runbook) | Common operational tasks and troubleshooting procedures |

---

## Key Links

| Resource | Link |
|---|---|
| DAX Admin Console | http://hilldax/dax |
| Retool Workflow — Auto-Notifier | [<!-- TODO: Retool workflow direct link -->](https://hsd1j.retool.com/workflows/a94ae32f-360d-4a1a-81be-2d10820fd0db) |
| Room-to-Reader Mapping | [<!-- TODO: Google Sheet / Drive doc -->](https://docs.google.com/spreadsheets/d/1DmSXX_WRDscMqNDIQsQpfpLkkl-KvQxGAveR0OU_cZk/edit?usp=sharing) |
| Facilitron API Docs | [[facilitron-dev-1c08d20.zuplo.site](https://facilitron-dev-1c08d20.zuplo.site/api-overview)](https://facilitron-dev-1c08d20.zuplo.site/api-overview) |


---

## Ownership

| Component | Owner | Notes |
|---|---|---|
| DAX Configuration | Emmanuel Moncada | API config, room-to-reader mappings |
| HILLDAX Server / VM | NetOps | Infrastructure only |
| Auto-Notifier (Retool) | Emmanuel Moncada | Full ownership — code, config, maintenance |
| Facilitron Platform | Denise McMillan / Facilitron | District Facilitron admin contact |
| Lenel OnGuard | Hugo Salmeron / Bosch Building Technologies | District access control admin contact |