<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=Emmanuel%20Sobowale&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Backend%20engineer%20%7C%20Payments%2C%20ERP%2C%20and%20guardrails%20for%20AI%20agents&descAlignY=58&descSize=16" alt="Emmanuel Sobowale" />
</p>

<p align="center">
  <a href="https://github.com/Matutozi">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=4FC3F7&center=true&vCenter=true&width=620&lines=I+build+systems+that+have+to+be+right.;No+receipt%2C+no+action.;Payments+that+confirm+themselves.;From+ESP32+firmware+to+Go+services." alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://emmanelsobowale.dev"><img src="https://img.shields.io/badge/Portfolio-emmanelsobowale.dev-0f172a?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/emmanuel-sobowale-920990200"><img src="https://img.shields.io/badge/LinkedIn-Emmanuel%20Sobowale-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:sobowalegz2@gmail.com"><img src="https://img.shields.io/badge/Email-sobowalegz2%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### 👋 About me

I'm a backend engineer in **Lagos, Nigeria**. I build the parts of a system that are expensive to get wrong: payments, approvals, ERP workflows, and lately the layer between AI agents and the tools they're allowed to touch.

I came into software from **electrical and electronics engineering** (B.Eng, University of Lagos), so I'm just as comfortable reading a datasheet for an ESP32 as I am designing an idempotent payment webhook.

- 💼 Backend engineer on an **escrow payments platform** (Node.js)
- 🧾 About two years building **custom Odoo ERP modules** (v16 to v19) for real estate, hospitality and retail clients
- 🛡️ Building **[ConsequenceOS](https://github.com/Matutozi/Consequence-OS)**, an open source approval layer for AI agents, in Go
- 🎓 ALX Software Engineering (Backend specialization) · IEEE Computer Society chapter lead at UNILAG · TechX Ambassador
- 💬 Open to backend roles, contract work and collaborations on reliable systems

---

### 🛡️ Flagship: ConsequenceOS

> **No receipt, no action.** ConsequenceOS sits between an AI agent and the MCP tool server it calls. It checks every tool call against your policy, holds risky calls until a person approves, and attaches a signed receipt to every call it lets through. The service on the other end refuses any call without a valid receipt.

```mermaid
flowchart LR
    A[🤖 AI agent] -->|tool call| G{ConsequenceOS<br/>policy gate}
    G -->|allow| R[🔏 Signed receipt]
    G -->|ask| H[👤 Human approval]
    H -->|approved| R
    G -->|deny| X[⛔ Blocked and logged]
    R --> T[🔧 MCP tool server<br/>verifies receipt]
    G -.-> L[(📜 Tamper-evident<br/>audit log)]
```

| Project | Where it applies the idea | Stack |
|---|---|---|
| **[Consequence-OS](https://github.com/Matutozi/Consequence-OS)** | The core gate, policy engine, signed receipts and audit log | Go |
| **[Edge Guard](https://github.com/Matutozi/consequenceos-edge-guard)** · [live demo](https://edge-guard-f1314.web.app) | On-device risk checks with Gemini Nano; the brain in the cloud, the conscience on the device | TypeScript |
| **[Safe Rovo Actions](https://github.com/Matutozi/consequenceos-safe-rovo-actions)** | A Forge app that gates Jira Rovo agents (Atlassian Codegeist 2026) | TypeScript, Forge |
| **[Guarded Election Assistant](https://github.com/Matutozi/ai4elections-guarded-assistant)** | An election-body assistant that can't be talked into harm (#AI4Elections) | Python |

---

### 🔨 Things I've shipped

<table>
<tr>
<td width="50%" valign="top">

#### 💳 [Pay by Transfer for Odoo POS](https://github.com/Matutozi/Odoo-Monnify-pos)
The cashier taps one button, a one-time bank account appears, the customer transfers from any banking app, and the sale confirms itself when the money lands. Verified server to server, never on a cashier's word. [Demo video](https://www.youtube.com/watch?v=bb7SxZPfe-U)

`Odoo 18` `Python` `Monnify API` `Webhooks`

</td>
<td width="50%" valign="top">

#### 📦 [CableERP](https://github.com/Matutozi/CableERP)
A vertical ERP for cable distributors in Nigeria. Build a quotation on your phone in a minute, see the margin on every quote, and turn it into a price-free waybill for the driver.

`Python` `PDF generation` `Mobile-first`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🗂️ [Burrow](https://github.com/Matutozi/Burrow)
A Chrome extension for declaring tab bankruptcy without losing anything. It puts away the tabs you're done with and finds any of them again in seconds. Nothing leaves your computer.

`TypeScript` `Chrome Extensions MV3`

</td>
<td width="50%" valign="top">

#### 🚑 [FirstHour](https://github.com/Matutozi/FirstHour)
A WhatsApp number bystanders message during a medical emergency. Voice notes in English, Pidgin, Yoruba, Hausa or Igbo become first aid steps, and the nearest responders get the location. Built for the IEEE CS PeerLink Hackathon.

`Python` `Gemini` `WhatsApp API`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🏛️ [Society Portal](https://github.com/Matutozi/Society-Portal)
A multi-tenant backend for student societies and a shared welfare feed, with a role hierarchy that scopes each admin to the societies they actually manage.

`FastAPI` `SQLModel` `PostgreSQL`

</td>
<td width="50%" valign="top">

#### ⚡ [ESP32 Power Monitor](https://github.com/Matutozi/Final_project)
AC voltage and current monitoring for a power electronics test bench, using LEM transducers sampled by an ESP32.

`C++` `ESP32` `Embedded`

</td>
</tr>
</table>

---

### ⚙️ How I build

- **Spec before code.** I write the implementation spec first, so the build is the easy part.
- **Design for the bad day.** Idempotency keys, retries, dead-letter queues and reconciliation are part of the first version, not a later fix.
- **Leave a trail.** Anything that moves money or takes an action gets an audit record you can trust.
- **Ship it.** Tests, CI, a README a stranger can follow, and a demo link.

---

### 🧰 Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=go,python,ts,js,nodejs,fastapi,django,express&perline=8" alt="Languages and frameworks" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=postgres,redis,rabbitmq,docker,linux,git,githubactions,gcp&perline=8" alt="Data and infrastructure" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=c,cpp,arduino,raspberrypi,react,nextjs,vercel,firebase&perline=8" alt="Embedded and frontend" />
</p>

**Also:** Odoo (v16 to v19, QWeb, POS, eCommerce) · MCP servers · pgvector and Qdrant · Celery · ESP-IDF · LoRaWAN and ChirpStack · MQTT over TLS

---

### 📈 GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Matutozi&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Matutozi&theme=tokyo-night&hide_border=true&area=true" alt="Contribution graph" width="95%" />
</p>

---

### 🌍 Community

- 🎓 Lead, **IEEE Computer Society** Student Branch Chapter, University of Lagos
- 🤝 Co-lead for Accelerators, **IEEE CS SYP Committee**, and webmaster for the IEEE CS Accelerator
- 🚀 **TechX Ambassador**, 2026 cohort
- 🏆 Hackathons: Atlassian Codegeist 2026, #AI4Elections, IEEE CS PeerLink, API Conference Lagos 2026 Developer Challenge

---

<p align="center">
  <b>Have something that has to be right the first time? Let's talk.</b><br/>
  <a href="https://emmanelsobowale.dev">emmanelsobowale.dev</a> · <a href="https://www.linkedin.com/in/emmanuel-sobowale-920990200">LinkedIn</a> · <a href="mailto:sobowalegz2@gmail.com">sobowalegz2@gmail.com</a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" width="100%" alt="" />
