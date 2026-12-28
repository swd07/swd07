<div align="center">

<img src="./assets/profile-hero.svg" width="100%" alt="Eduard Kharaev — Applied AI Engineer and AI Solutions Architect" />

<br/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&pause=1000&color=58A6FF&center=true&vCenter=true&width=900&lines=AI+Agents+under+safety+policies+%E2%80%A2+Business+Platforms+%E2%80%A2+MCP+%E2%80%A2+Computer+Vision;Building+AI+systems+that+survive+real+users+and+real+data;From+prototype+to+production+with+measurable+evaluation" alt="Typing SVG" /></a>

<br/>

[![Website](https://img.shields.io/badge/SWD07.COM-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://swd07.com/)
[![Projects](https://img.shields.io/badge/PROJECTS-8957E5?style=for-the-badge&logo=githubpages&logoColor=white)](https://swd07.github.io/)
[![Portfolio](https://img.shields.io/badge/AI_PORTFOLIO-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/swd07/ai-platform-portfolio)
[![Telegram](https://img.shields.io/badge/TELEGRAM-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Edharaev)
[![Email](https://img.shields.io/badge/EMAIL-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:haraev87@gmail.com)

<br/>

**Latest article:** [Evidence, Not Answers: Why Our VLM Never Made the Final Decision](https://swd07.github.io/articles/evidence-not-answers/)

<br/>

![Remote](https://img.shields.io/badge/REMOTE-OPEN-238636?style=for-the-badge)
![Contract](https://img.shields.io/badge/CONTRACT-AVAILABLE-1F6FEB?style=for-the-badge)
![Relocation](https://img.shields.io/badge/RELOCATION-OPEN-8957E5?style=for-the-badge)

<br/>

<sub><b>Building AI platforms for businesses as an independent engineer · open to Forward-Deployed and AI Solutions Architecture roles</b></sub>

<br/><br/>

**[Recent builds](#-recent-builds-2026) · [Production](#-production-ai-end-to-end) · [Live system](#-what-production-looks-like) · [Engineering](#-featured-engineering) · [Stack](#-ai--ml-stack) · [Principles](#-engineering-dna)**

</div>

---

## 🔥 Recent builds, 2026

Three projects from the last two months, each shipped end to end: agents under a safety policy, a product from hackathon to a real company, and a marketing platform run for a real client.

<table>
<tr>
<td width="34%" valign="top">

[![ProbeForge — AI Field Electrician](https://img.shields.io/badge/PROBEFORGE-AI_FIELD_ELECTRICIAN-E6522C?style=for-the-badge)](https://github.com/swd07/probeforge)

An agent that reads the wiring drawing of a **real transfer switch**, chooses its own measurements and finds the root cause, under a **safety policy enforced in code**. Meta Global AI Developer Hackathon, solo, MIT.

`Muse Spark` `Tool Calling` `Safety Policy` `Sealed Holdout` `Docker + Caddy`

**Evidence (28 unseen faults):**
- hybrid: 0 confidently wrong, never lost the load
- 2.6 readings and $0.006 per case
- frozen components, one run, no reruns

[Case study](https://swd07.github.io/projects/probeforge/) · [Demo video](https://www.youtube.com/watch?v=8GZ8l6iK3yw)

</td>
<td width="33%" valign="top">

[![GrowthOS — AI Marketing Platform](https://img.shields.io/badge/GROWTHOS-AI_MARKETING_PLATFORM-8957E5?style=for-the-badge)](https://swd07.github.io/projects/growthos/)

**MCP server** that lets Claude Code prepare, review and publish content for real clients, with an approval console where a human decides: **the model never holds the code that publishes**.

`MCP` `Human Approval` `Instagram / Meta API` `Client Isolation` `Audits`

**State, stated honestly:**
- publishing verified live (Telegram, Instagram)
- first client onboarded Nov 2026, a Chinese restaurant in Tbilisi
- measurement loop in progress

[Case study](https://swd07.github.io/projects/growthos/) · code is private

</td>
<td width="33%" valign="top">

[![PermitGuard — Work-Permit Compliance](https://img.shields.io/badge/PERMITGUARD-WORK--PERMIT_COMPLIANCE-238636?style=for-the-badge)](https://swd07.github.io/projects/permitguard/)

Native Android app for the worker and a live HR platform that keep **foreign workers in Georgia legal**: deadlines and fines in tested code, document scanning, a grounded assistant in three languages.

`Expo / React Native` `Supabase` `MCP` `Deterministic Rules`

**From hackathon to deployment:**
- built in one weekend (Hacktoberfest Georgia 2026)
- 1,200-employee demo dataset, HR dashboard in GEL
- now being deployed at a company, on its own server

[Case study](https://swd07.github.io/projects/permitguard/) · [Demo video](https://swd07.github.io/projects/permitguard/)

</td>
</tr>
</table>

## ⚡ Production AI, end to end

I design, build and operate **production AI systems with end-to-end technical ownership** — from computer-vision models and GPU inference to LLM agents, business integrations, backend/data layers and product interfaces.

My bias is toward **measurable impact, honest evaluation and systems that stay reliable after the demo is over**.

<table>
<tr>
<td width="25%" align="center">
<h2>~3,800</h2>
<b>Retail outlets</b><br/>
<sub>~1,500 active monthly</sub>
</td>
<td width="25%" align="center">
<h2>9–11k</h2>
<b>Orders / month</b><br/>
<sub>100% via platform</sub>
</td>
<td width="25%" align="center">
<h2>0.91</h2>
<b>Detection F1</b><br/>
<sub>on unseen shelf images</sub>
</td>
<td width="25%" align="center">
<h2>95.8%</h2>
<b>Brand precision</b><br/>
<sub>confirmed end-to-end evaluation</sub>
</td>
</tr>
</table>

<table>
<tr>
<td width="25%" align="center"><b>🧠 20+ typed tools</b><br/><sub>production agent layer</sub></td>
<td width="25%" align="center"><b>⚡ NVIDIA H200</b><br/><sub>self-hosted AI inference</sub></td>
<td width="25%" align="center"><b>🤖 Self-hosted Qwen</b><br/><sub>Qwen2.5-VL 72B · Qwen3.6 35B<br/>served with vLLM</sub></td>
<td width="25%" align="center"><b>🎯 73.1% SKU precision</b><br/><sub>end-to-end retrieval + fusion</sub></td>
</tr>
</table>

> 🔒 **Most production code is private** because it runs inside commercial systems with proprietary data and business integrations. The public repositories below contain **sanitized case studies, architecture, metrics, evaluation methodology and runnable examples**.

## 👁 What production looks like

<div align="center">
<a href="https://github.com/swd07/retail-shelf-detection">
<img src="https://raw.githubusercontent.com/swd07/ai-platform-portfolio/master/assets/shelf-detection-live.jpg" width="92%" alt="Live retail shelf detection output" />
</a>

<sub>Real shelf photo through the production CV pipeline — detections, SKU labels, price-tag reads and explicit <code>Unknown</code> when evidence is insufficient.</sub>
</div>

## 🧩 One system, not isolated models

```mermaid
flowchart LR
    A[Retail shelf photo] --> B[GroundingDINO detection]
    B --> C[Product crops]
    C --> D[Qwen2.5-VL OCR / package evidence]
    D --> E[Qwen3-Embedding-8B]
    E --> F[Qdrant dense retrieval]
    C --> G[DINOv2 visual k-NN]
    C --> H[ArcFace metric retrieval]
    F --> I[Deterministic fusion + guardrails]
    G --> I
    H --> I
    D --> I
    I --> J{Enough evidence?}
    J -->|Yes| K[SKU / brand match]
    J -->|No| L[Unknown / abstain]
```

> **Production principle:** confidence is not correctness. A real AI system should be able to **abstain**, run in shadow before promotion, be evaluated on real populations and roll back cleanly.

## 🚀 Featured engineering

<table>
<tr>
<td width="100%" colspan="2" valign="top">

[![AI Chaban2 — Commercial Operating Platform](https://img.shields.io/badge/AI_CHABAN2-COMMERCIAL_OPERATING_PLATFORM-238636?style=for-the-badge)](https://github.com/swd07/ai-platform-portfolio/blob/master/projects/chaban.md)

Production **field-sales and commercial-operations platform** integrating offline workflows, 1C ERP, KPI/BI, forecasting, merchandising AI, self-hosted inference and operational agents.

`Platform Architecture` `Offline-first` `1C ERP` `PostgreSQL` `AI Agents` `Production Operations`

**Production evidence:**
- ~3,800 retail outlets · ~1,500 active monthly
- 9–11k company orders/month · 100% through the platform
- 45.8k / 46.5k platform orders created offline
- 103 GB PostgreSQL · ~278M rows

</td>
</tr>
<tr>
<td width="50%" valign="top">

[![Retail Shelf Detection — Retrieval + CV](https://img.shields.io/badge/RETAIL_SHELF_DETECTION-RETRIEVAL_%2B_CV-1F6FEB?style=for-the-badge&logo=github&logoColor=white)](https://github.com/swd07/retail-shelf-detection)

Production-engineered **retrieval + computer-vision merchandising pipeline** with explicit uncertainty.

`Detection` `OCR` `VLM` `Qdrant` `DINOv2` `ArcFace`

**Evidence:**
- 95.8% brand precision
- 73.1% SKU precision
- 47k-box replay harness
- shadow → active rollout gates

</td>
<td width="50%" valign="top">

[![Jarvis — Agent Orchestrator](https://img.shields.io/badge/JARVIS-AGENT_ORCHESTRATOR-0A84FF?style=for-the-badge)](https://github.com/swd07/ai-platform-portfolio/blob/master/projects/jarvis.md)

Voice-first **operations and executive command center** that delegates bounded work across specialized agents.

`WebRTC` `Agent Registry` `Command Queue` `Executive AI`

**Capabilities:**
- live agent state and heartbeat
- safe agent-command dispatch
- risks, blockers and deadlines
- voice-opened dashboards

</td>
</tr>
<tr>
<td width="50%" valign="top">

[![Marketing Intelligence — Brand Growth](https://img.shields.io/badge/MARKETING_INTELLIGENCE-BRAND_GROWTH-8957E5?style=for-the-badge)](https://github.com/swd07/ai-platform-portfolio/blob/master/projects/marketing-platform.md)

Multi-source **marketing intelligence platform** connecting social, website, search and campaign analytics.

`Instagram API` `Search` `Traffic` `Content Intelligence`

**Measured window:**
- +2,859 Instagram followers
- +88% website visits
- 17.6% Google Search CTR
- 2.4 average search position

</td>
<td width="50%" valign="top">

[![AI Infra Control Plane — Security & AIOps](https://img.shields.io/badge/AI_INFRA_CONTROL_PLANE-SECURITY_%26_AIOPS-E6522C?style=for-the-badge)](https://github.com/swd07/ai-platform-portfolio/blob/master/projects/infra-monitoring-agent.md)

Self-hosted **operations and security layer for production AI infrastructure** with deterministic detection and AI-assisted investigation.

`AIOps` `Security` `H200 Observability` `Qwen` `Incident Response`

**Production evidence:**
- 15+ detector types
- ~22 monitored endpoints
- 60-second autonomous watch loop
- 152 alerts recorded in Aug 2026

</td>
</tr>
<tr>
<td width="50%" valign="top">

[![Operations Planning — Action Agent](https://img.shields.io/badge/OPERATIONS_PLANNING-ACTION_AGENT-238636?style=for-the-badge)](https://github.com/swd07/ai-platform-portfolio/blob/master/projects/operations-supply-planning-agent.md)

Private **operations and supply-planning platform** with an embedded self-hosted action agent for bounded business workflows.

`Supply Planning` `Scenario Planning` `Qwen` `Tool Calling`

**Capabilities:**
- stock and supply-plan workflows
- alternative planning scenarios
- 11 bounded action/UI tools
- server-owned user identity

</td>
<td width="50%" valign="top">

[![Developer Platform — Release Orchestration](https://img.shields.io/badge/DEVELOPER_PLATFORM-RELEASE_ORCHESTRATION-1F6FEB?style=for-the-badge)](https://github.com/swd07/ai-platform-portfolio/blob/master/projects/developer-delivery-control-plane.md)

Internal **release orchestration control plane** connecting Git state to multi-environment delivery and runtime verification.

`Git` `FastAPI` `Next.js` `Release Engineering` `PM2`

**Workflow:**
- preview → staging → production
- selective commit promotion
- dependency preflight + build
- conflict handling and recovery

</td>
</tr>
</table>

## 🛠 AI / ML stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,postgres,docker,typescript,nextjs,redis,git,github,linux" alt="Core engineering stack" />

<br/><br/>

![Qwen](https://img.shields.io/badge/Qwen-self--hosted-6C5CE7?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![vLLM](https://img.shields.io/badge/vLLM-111111?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-111111?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square)
![Meta Llama API](https://img.shields.io/badge/Meta_Llama_%2F_Muse_Spark-0467DF?style=flat-square&logo=meta&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

`LLM Agents under Safety Policies` · `MCP Servers` · `Human-in-the-loop Approval` · `Computer Vision` · `OCR` · `Vision-Language Models` · `Dense Retrieval` · `Retrieval-Augmented Systems` · `Vector Search` · `LLM Agents` · `Multi-Agent Orchestration` · `Tool Calling` · `MCP` · `GPU Inference` · `Evaluation` · `Observability` · `Business Action Agents` · `Release Engineering` · `Marketing Intelligence`

</div>

## 🧬 Engineering DNA

<table>
<tr>
<td width="25%" valign="top"><b>🎯 Evaluate first</b><br/><br/><sub>Golden-set regression, replay, acceptance gates and population-level validation before promotion.</sub></td>
<td width="25%" valign="top"><b>🛡 Safe rollout</b><br/><br/><sub>Shadow → measure → gate → active, with explicit rollback paths.</sub></td>
<td width="25%" valign="top"><b>⚙️ Deterministic where possible</b><br/><br/><sub>LLMs augment reliable systems; they do not replace reliable logic without reason.</sub></td>
<td width="25%" valign="top"><b>🏗 End-to-end ownership</b><br/><br/><sub>Model layer, backend, data, integrations, frontend, deployment and operations.</sub></td>
</tr>
</table>

---

<div align="center">

### Building AI systems that actually reach production.

**Applied AI · AI Agents under Safety Policies · MCP · Business Platforms · Computer Vision · Growth Systems · AI Infrastructure · Product Engineering**

<br/>

[![Portfolio](https://img.shields.io/badge/EXPLORE_THE_PORTFOLIO-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/swd07/ai-platform-portfolio)
[![Telegram](https://img.shields.io/badge/LET'S_TALK-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Edharaev)

</div>