# Max Simon

[![Max Simon. Hands-on builder and engineering leader. Leading teams, still shipping code. 16+ years · identity · AI agents · mobile · LLM & voice.](./assets/banner.png)](https://www.linkedin.com/in/max-s-29585710)

I'm a hands-on engineer and engineering leader with 16+ years shipping products used by millions: mobile apps, backends and APIs, enterprise SDKs, and lately LLM and voice products of my own. I'm Senior Engineering Manager at [HYPR](https://www.hypr.com), the identity assurance company, where I lead a cross-functional team of 15 across two product lines.

I made an AI-native way of building software my team's default: agent skills, shared context, coding agents and a full end-to-end test suite, on a tier-0 product where a bug locks people out. I still code and review every day.

- [AgentPass](https://www.globenewswire.com/news-release/2026/11/18/3405704/0/en/hypr-launches-agentpass-to-assign-every-ai-agent-to-an-accountable-human.html). My team at HYPR built it, and HYPR launched it in November 2026. It ties every AI agent to an accountable human and holds high-risk actions for passkey approval.
- [teechr](https://teechr.co). I built it and run it. It turns a university course into a ~2-minute retention video, and teachers and students use it.
- [Pépite](https://kerapps.github.io/pepite-live/), [The Identity Brief](https://kerapps.github.io/identity-live/) and [The People Brief](https://kerapps.github.io/peoplebrief-live/). I built the pipeline behind these three newsletters. They find, rank, write and publish their own issues, and have done so almost every day since June 2026.

[Resume (PDF)](https://github.com/kerapps/kerapps/raw/main/Max_Simon_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/max-s-29585710) · [teechr.co](https://teechr.co)

---

## 📈 By the numbers

<table>
<tr>
<td align="center" valign="top" width="33%">
<h3>16+</h3>
<b>years shipping products</b><br>
<sub>from banking apps to AI agents</sub>
</td>
<td align="center" valign="top" width="33%">
<h3>~3M</h3>
<b>downloads of the app I shipped</b><br>
<sub>Aaptiv · 99.84% crash-free</sub>
</td>
<td align="center" valign="top" width="33%">
<h3>1.4M+</h3>
<b>downloads of the app I owned</b><br>
<sub>tsu · 4.2★ from 43K+ reviews</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<h3>15</h3>
<b>people in the team I lead</b><br>
<sub>two product lines at HYPR</sub>
</td>
<td align="center" valign="top" width="33%">
<h3>99.99%</h3>
<b>availability target</b><br>
<sub>tier-0 platform I'm on call for</sub>
</td>
<td align="center" valign="top" width="33%">
<h3>10 → 130+</h3>
<b>Aaptiv headcount</b><br>
<sub>through to its acquisition</sub>
</td>
</tr>
</table>

---

## Current Focus

- **Leading at HYPR.** A team of 15 across mobile, server, Windows, macOS, QA, XOps, support, pre- and post-sales, owning certificate-based authentication and AgentPass. I run hiring end to end and mentor engineers, including two juniors today.
- **AI-native engineering.** Coding agents in the daily loop, Claude Code skills and subagents, shared context and AI-assisted end-to-end tests, with quality held on a tier-0 product.
- **Accountable AI agents.** AgentPass gives every agent its own identity and a named human supervisor, across LLM providers.
- **Building outside work.** LLM and voice products, mostly for people I know: teechr, autonomous newsletters and Claude Code tooling.

---

## What I Build

### [AgentPass](https://www.globenewswire.com/news-release/2026/11/18/3405704/0/en/hypr-launches-agentpass-to-assign-every-ai-agent-to-an-accountable-human.html) · at HYPR
Identity, access and accountability for AI agents. Every agent gets its own identity and a named human supervisor, starts with no access, and reaches only the tools its supervisor's role allows. High-risk actions wait for passkey approval. It finds coding agents such as Claude Code, Codex and Cursor on enrolled macOS and Windows machines, and doesn't collect prompts, responses or file contents.
**Launched Nov 18, 2026** · Built by the team I lead · Works with Okta, Microsoft Entra and Ping Identity · Available through HYPR's Private Access Program

### [teechr](https://teechr.co)
Turns a university course into a ~2-minute retention video that students watch before or after class. The hard part is the distillation: a ~100:1 compression of a 3-hour course into ~280 spoken words, designed around the science of learning, then voiced and rendered.
**Live** · Used by teachers and students · TypeScript · Claude · ElevenLabs · Remotion · Cloudflare

### Autonomous newsletters
Three daily newsletters with no human in the loop. Each one scans its sources, ranks stories with a transparent scoring model (freshness, momentum, under-the-radar, relevance), writes the issue with an LLM (GPT-4o in production) and publishes a site with an archive and RSS. Every pick shows the reasons it was ranked.
**Live** · Published almost every day since June 2026 · [Pépite](https://kerapps.github.io/pepite-live/) (AI for builders) · [The Identity Brief](https://kerapps.github.io/identity-live/) · [The People Brief](https://kerapps.github.io/peoplebrief-live/) (HR) · Python · GPT-4o · GitHub Actions

### ProductWatch
A Claude Code plugin that reads a product's git repos and keeps a plain-language picture of it for people outside engineering: a spec, an API list, a release timeline and release notes, on a local dashboard. Nothing is hosted.
**Private repository** · Claude Code plugin · Node 22, no npm packages

### [kerApps](https://kerapps.com)
A modular SaaS for small local businesses in Brittany. Each feature is an independent "brick": invoicing with Factur-X e-invoicing, contacts, booking, a dashboard and an AI assistant.
**Site live** · [kerapps.com](https://kerapps.com) · Nuxt · Cloudflare Workers, D1, R2, Workers AI

### [BuzzKill](https://github.com/kerapps/BuzzKill)
A Chrome extension that translates LinkedIn corporate speak into plain language, and plain text back into corporate tone. No backend: it runs on your own OpenAI or Anthropic key.
**Open source (MIT)** · v1.2.25 · Install from source or the release ZIP; the Chrome Web Store listing is pending

---

## Project map

Selected projects I build on my own, grouped by what they're for. Each appears once.

[AI products](#ai-products) · [Agents & Claude Code](#agents--claude-code) · [Autonomous publishing](#autonomous-publishing) · [Data, ML & health](#data-ml--health) · [Built for people I know](#built-for-people-i-know)

```mermaid
flowchart TB
  accTitle: Map of projects by Max Simon
  accDescr: Five groups connect to 16 selected projects
  hub(["Projects by Max Simon"])
  hub --> ai["01 · AI products"]
  ai --> ai_p["teechr<br/>kerApps<br/>BuzzKill"]
  hub --> agents["02 · Agents & Claude Code"]
  agents --> agents_p["ProductWatch<br/>cro"]
  hub --> pub["03 · Autonomous publishing"]
  pub --> pub_p["Pépite<br/>The Identity Brief<br/>The People Brief"]
  hub --> data["04 · Data, ML & health"]
  data --> data_p["edge<br/>GM Five<br/>medwatch<br/>Medly CRM"]
  hub --> people["05 · Built for people I know"]
  people --> people_p["School enrollment<br/>Basketball scoresheet<br/>Choir & service planner<br/>Wedding booklet"]
  classDef hub fill:#E8A24C,color:#13323C,stroke:#F4EFE6,stroke-width:3px
  classDef route fill:#13323C,color:#F4EFE6,stroke:#CDD7DA,stroke-width:2px
  classDef projects fill:#0B2229,color:#CDD7DA,stroke:#3E6470
  class hub hub
  class ai,agents,pub,data,people route
  class ai_p,agents_p,pub_p,data_p,people_p projects
```

### AI products

| Project | What it does | Status |
|---|---|---|
| **[teechr](https://teechr.co)**<br><kbd>LLM</kbd> <kbd>Voice</kbd> <kbd>Video</kbd> | Turns a course deck into a ~2-minute retention video for students. | Live |
| **[kerApps](https://kerapps.com)**<br><kbd>SaaS</kbd> <kbd>Cloudflare</kbd> <kbd>AI assistant</kbd> | Invoicing, contacts, booking and an AI assistant for small local businesses. | Site live |
| **[BuzzKill](https://github.com/kerapps/BuzzKill)**<br><kbd>Chrome extension</kbd> <kbd>LLM</kbd> | Translates LinkedIn corporate speak into plain language, and back. | Open source |

### Agents & Claude Code

| Project | What it does | Status |
|---|---|---|
| **ProductWatch**<br><kbd>Claude Code plugin</kbd> <kbd>Local-first</kbd> | Writes a spec, timeline and release notes from a product's git repos. | Private |
| **cro**<br><kbd>Claude Code skills</kbd> <kbd>Subagents</kbd> | Runs a product's growth plan: posts, outreach and next steps. teechr is its first product. | Private |

### Autonomous publishing

| Project | What it does | Status |
|---|---|---|
| **[Pépite](https://kerapps.github.io/pepite-live/)**<br><kbd>Python</kbd> <kbd>GPT-4o</kbd> <kbd>GitHub Actions</kbd> | Daily AI newsletter for builders, ranked for "undiscovered but taking off". | Live, daily |
| **[The Identity Brief](https://kerapps.github.io/identity-live/)**<br><kbd>Python</kbd> <kbd>GPT-4o</kbd> <kbd>GitHub Actions</kbd> | Daily digital-identity newsletter: access, passkeys, fraud, digital ID, breaches. | Live, daily |
| **[The People Brief](https://kerapps.github.io/peoplebrief-live/)**<br><kbd>Python</kbd> <kbd>GPT-4o</kbd> <kbd>GitHub Actions</kbd> | Daily HR and people newsletter, from newsrooms to labour research. | Live, daily |

### Data, ML & health

| Project | What it does | Status |
|---|---|---|
| **[edge](https://edge.kerapps.com)**<br><kbd>Python</kbd> <kbd>Modelling</kbd> | Sports analytics: an NFL projection model, being tested against a held-out backtest. Its promise is "show your work". | Site live, experiment |
| **[GM Five](https://gm-five.pages.dev)**<br><kbd>Simulation</kbd> <kbd>Image-model training</kbd> | A basketball management simulation: draft, trade and train players across leagues. | Live |
| **[medwatch](https://medwatch.mfivi.com)**<br><kbd>Python</kbd> <kbd>Playwright</kbd> <kbd>Supabase</kbd> | Early warning for French drug shortages, built to check the national agency every 15 minutes and send alerts. | Site live, experiment |
| **Medly CRM**<br><kbd>Node.js</kbd> <kbd>React</kbd> <kbd>PostgreSQL</kbd> | A CRM for medical representatives, with fast search over a 2M+ record database. | Private |

### Built for people I know

| Project | What it does | Status |
|---|---|---|
| **School enrollment**<br><kbd>Next.js</kbd> <kbd>Cloudflare D1 & R2</kbd> | Families fill in one file for all their children; the school gets a dashboard and a spreadsheet export. | MVP built; rollout planned |
| **Basketball scoresheet**<br><kbd>Node.js</kbd> <kbd>PostgreSQL</kbd> | A digital match sheet with scores, fouls, timeouts, coach signatures and PDF reports. | Private |
| **Choir & service planner**<br><kbd>TypeScript</kbd> <kbd>OpenAI</kbd> | Pulls the day's readings, suggests songs from the choir's repertoire and exports a Word document. | Private |
| **Wedding booklet**<br><kbd>React</kbd> <kbd>Cloudflare Workers</kbd> | Personalised, print-ready PDF booklets. | Private |

---

## Background

**At HYPR (2022 → now):** as Principal Engineer, then Senior Engineering Manager, I own the architecture across mobile, backend services and APIs, through deployment, monitoring and support, for a product that ships on mobile, server, Windows and macOS. I'm on call for tier-0 incidents: when authentication breaks, everything breaks, so we run to four nines.

**16+ years:** Software Engineer → Lead Developer → Senior Engineer → Staff Engineer & Tech Lead → Principal Engineer → Senior Engineering Manager. Still coding and reviewing every day.

**Why still hands-on?** I like owning problems end to end, from architecture to on-call, and I keep building outside work, mostly for people I know.

**Leadership experience:**
- Built, hired and led the mobile team at Aaptiv, and grew with the company from 10 people to 130+ and an acquisition
- Lead a cross-functional team of 15 at HYPR, after a promotion from Principal Engineer to Senior Engineering Manager
- Set engineering standards for testing, CI and code review, and lead tier-0 incidents
- Run hiring end to end and mentor engineers, including two juniors today

<details>
<summary><strong>Career, company by company</strong> · 2008 → now</summary>

**[HYPR](https://www.hypr.com)** · The Identity Assurance Company — *Principal Engineer → Senior Engineering Manager* · 2022 – now
> Founded in 2014 as "the Passwordless Company" and FIDO2 certified. HYPR says it's trusted by 2 of the 4 largest US banks; named customers include Charles Schwab, Rakuten and Norwegian Air. Backed by Silver Lake Waterman.

- Lead 15 people (mobile, server, Windows, macOS, QA, XOps, support, pre- and post-sales) across two product lines: certificate-based authentication and AgentPass.
- Built **[AgentPass](https://www.globenewswire.com/news-release/2026/11/18/3405704/0/en/hypr-launches-agentpass-to-assign-every-ai-agent-to-an-accountable-human.html)** (launched Nov 2026), an AI-native product that controls AI agents across LLM providers. Every agent gets its own identity and a named human supervisor, starts with no access, and has its high-risk actions held for passkey approval. It finds coding agents such as Claude Code, Codex and Cursor on enrolled macOS and Windows machines, and works with Okta, Microsoft Entra and Ping Identity.
- Made an AI-native SDLC the team's standard: agent skills, shared context, coding agents and a full end-to-end test suite.
- Own the architecture across mobile, backend services and APIs, through deployment, monitoring and support.

**Aaptiv** · acquired by Pear Sports in 2021 — *Staff Software Engineer & Tech Lead* · New York · 2016 – 2022
> The #1 audio fitness app, which its founder called "the Netflix of fitness". Backed by Amazon's Alexa Fund, Disney and Warner Music Group; 200,000 paying members by 2018 and 36M+ classes taken by the acquisition.

- Grew from individual contributor to building, hiring and leading the mobile team.
- Designed a server-driven UI with the backend, offline-first support and a custom audio player; built a lightweight A/B testing framework.

**tsu** · social network — *Senior Software Engineer* · New York · 2014 – 2016
> The social network that shared 90% of its ad revenue with the people who posted. It reached ~5M users by late 2015; Facebook blocked its links that November, then lifted the block.

- Owned the mobile app from day one: 1.4M+ downloads, 4.2★ from 43K+ reviews.

**MyStudioFactory** · digital agency — *Lead Developer* · Paris · 2013 – 2014
> A Paris mobile UX and app agency founded in 2007, described as a French market leader in mobile user experience. Majority-acquired by Webhelp in 2016.

- Led banking, real-time stock market and marketing apps for Crédit Agricole, LCL, Bourse Direct, Lacoste, Pernod Ricard, SeLoger and Louis Vuitton.

**Groupe Crédit Mutuel CIC** — *Software Engineer* · Strasbourg · 2010 – 2013
> In the group's IT branch.

- Built the CM-CIC mobile banking app, the NRJ app and regional newspaper apps.

<details>
<summary><b>Earlier roles</b> (2008 – 2010)</summary>

- **SII** — Software Engineer, 3D/OpenGL mobile app, Rennes
- **Université de Rennes 1** — CS teacher, class of 30, Rennes
- **CIRM** — Developer, ChainEdit software in Java/XSL, Rennes

</details>

</details>

**Tech:**
- **AI & agents:** Claude Code (skills, subagents, plugins), Anthropic and OpenAI APIs, ElevenLabs TTS, agentic workflows, AI-assisted E2E testing
- **Backend & APIs:** Node.js, TypeScript, Python, PostgreSQL; system, API and SDK design
- **Mobile:** Kotlin, Android, Flutter; custom audio players, offline-first
- **Web:** React, Next.js, Nuxt, Chrome extensions
- **Cloud:** Cloudflare (Workers, D1, R2, Pages), Supabase, Render, GitHub Actions
- **Security & identity:** certificate-based authentication, cryptography, identity
- **ML:** image-model training, odds modelling

**Teaching:** Lecturer, Android course, BMCC, New York (2016–2017) · CS teacher, Université de Rennes 1 (2008–2010)
**Education:** Advanced Master's Degree in Multimedia Engineering & Human-Machine Interfaces, IFSIC, Rennes (2009–2010)
**Languages:** French (native), English (fluent)
**Outside work:** Troop leader, Scouts d'Europe (2000–2007): led 24 teens year-round and on summer camps

---

## Links

- 📄 [Resume (PDF)](https://github.com/kerapps/kerapps/raw/main/Max_Simon_Resume.pdf)
- 🔗 [LinkedIn](https://www.linkedin.com/in/max-s-29585710)
- 🎓 [teechr.co](https://teechr.co) - A course turned into a 2-minute retention video
- 📰 [Pépite](https://kerapps.github.io/pepite-live/) - Daily AI newsletter for builders
- 🔐 [The Identity Brief](https://kerapps.github.io/identity-live/) - Daily digital-identity newsletter
- 👥 [The People Brief](https://kerapps.github.io/peoplebrief-live/) - Daily HR & people newsletter
- 🧩 [kerapps.com](https://kerapps.com) - kerApps, tools for small local businesses
- 🏀 [gm-five.pages.dev](https://gm-five.pages.dev) - GM Five, basketball management simulation
- 📈 [edge.kerapps.com](https://edge.kerapps.com) - edge, sports analytics
- 💊 [medwatch.mfivi.com](https://medwatch.mfivi.com) - medwatch, drug-shortage early warning
- 🛠️ [BuzzKill](https://github.com/kerapps/BuzzKill) - Chrome extension, open source
