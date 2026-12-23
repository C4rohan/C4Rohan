<div align="center">
  <img src="banner.svg" alt="Rohan Salvi — Conversational AI Architect" width="100%" />

  <p>
    <img src="https://img.shields.io/github/followers/C4rohan?label=Followers&style=for-the-badge&color=F75C7E&logo=github" alt="followers" />
  </p>

  <a href="https://c4rohan.github.io">
    <img src="https://img.shields.io/badge/%F0%9F%94%8A_Hear_my_intro-161b22?style=for-the-badge&labelColor=F75C7E" alt="Hear my intro" />
  </a>
</div>

---

## 👨🏻‍💻 About Me

<div align="center">
  <img src="chat.svg" alt="Chat with Rohan" width="540" />
</div>

<details>
<summary>📄 More about me</summary>

- 🎓 **M.S. in Information Systems** (Data Science) — University of Maryland, Baltimore County
- 🎓 **B.E. in Computer Engineering** — Savitribai Phule Pune University
- ⚙️ Comfortable across **Agile** and **Waterfall**; happiest taking something from a blank repo to production.

</details>

---

## ⚡ Now

- 💡 **[Lampline v0.5](https://github.com/C4rohan/lampline/releases)**: conversation tests for phone agents, including Dialogflow CX and CX Agent Studio, with real calls graded by an AI caller. It runs from Claude Code, Cursor, Codex or CI. Next up: Google Cloud deployment and Genesys Cloud AudioHook.
- 🚗 **[ioniq6-pilot](https://github.com/C4rohan/ioniq6-pilot):** road-testing lane centering and a new steering controller.
- 🤝 **Open to** conversations about voice AI, contact-center automation and self-hosted LLM agents.

---

## ⚙️ Tech Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=3776AB)
![TypeScript](https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=3178C6)
![JavaScript](https://img.shields.io/badge/JavaScript-161b22?style=flat-square&logo=javascript&logoColor=F7DF1E)
![SQL](https://img.shields.io/badge/SQL-161b22?style=flat-square&logo=postgresql&logoColor=4479A1)

**Conversational AI & VUI**  
![Dialogflow](https://img.shields.io/badge/Dialogflow-161b22?style=flat-square&logo=dialogflow&logoColor=FF9800)
![Kore.ai](https://img.shields.io/badge/Kore.ai-161b22?style=flat-square&logoColor=3360FF)
![OpenAI](https://img.shields.io/badge/OpenAI-161b22?style=flat-square&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-161b22?style=flat-square&logo=claude&logoColor=D97757)
![Gemini](https://img.shields.io/badge/Gemini-161b22?style=flat-square&logo=googlegemini&logoColor=8E75B2)
![Pipecat](https://img.shields.io/badge/Pipecat-161b22?style=flat-square&logo=pipecat&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-161b22?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Nuance Mix](https://img.shields.io/badge/Nuance%20Mix-161b22?style=flat-square)
![Amazon Lex](https://img.shields.io/badge/Amazon%20Lex-161b22?style=flat-square&logo=amazon-aws&logoColor=FF9900)
![Genesys](https://img.shields.io/badge/Genesys-161b22?style=flat-square&logo=genesys&logoColor=FF4F1F)

**GenAI & NLP**  
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-161b22?style=flat-square&logo=huggingface&logoColor=FFD858)
![spaCy](https://img.shields.io/badge/spaCy-161b22?style=flat-square&logo=spacy&logoColor=09A3D5)
![NLTK](https://img.shields.io/badge/NLTK-161b22?style=flat-square)
![BERT](https://img.shields.io/badge/BERT-161b22?style=flat-square&logo=github&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-161b22?style=flat-square&logo=tensorflow&logoColor=FF6F00)
![PyTorch](https://img.shields.io/badge/PyTorch-161b22?style=flat-square&logo=pytorch&logoColor=EE4C2C)

**Web & App**  
![Next.js](https://img.shields.io/badge/Next.js-161b22?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-161b22?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-161b22?style=flat-square&logo=tailwindcss&logoColor=06B6D4)
![Flask](https://img.shields.io/badge/Flask-161b22?style=flat-square&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-161b22?style=flat-square&logo=nodedotjs&logoColor=339933)

**Cloud, Data & Tools**  
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-161b22?style=flat-square&logo=googlecloud&logoColor=4285F4)
![Azure](https://img.shields.io/badge/Azure-161b22?style=flat-square&logo=microsoftazure&logoColor=0078D4)
![Power BI](https://img.shields.io/badge/Power%20BI-161b22?style=flat-square&logo=powerbi&logoColor=F2C811)
![Git](https://img.shields.io/badge/Git-161b22?style=flat-square&logo=git&logoColor=F05032)
![Docker](https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED)
![Twilio](https://img.shields.io/badge/Twilio-161b22?style=flat-square)
![Voximplant](https://img.shields.io/badge/Voximplant-161b22?style=flat-square)
![Telnyx](https://img.shields.io/badge/Telnyx-161b22?style=flat-square&logoColor=00C44F)

---

## 🏗️ How a call flows

> The voice-agent architecture I design — in production on Dialogflow CX + Genesys, and self-hosted with [Lampline](https://github.com/C4rohan/lampline).

```mermaid
flowchart LR
  caller(["📞 Caller"])

  subgraph tel["Telephony"]
    direction TB
    genesys["Genesys CX"]
    sip["Twilio · Telnyx · SIP<br/>via jambonz"]
  end

  subgraph runtime["Agent runtime — Dialogflow CX or Lampline"]
    direction TB
    stt["🎙️ Speech-to-text"]
    router{"Flow / page<br/>router"}
    llm["🧠 LLM step<br/>Claude · Gemini · GPT"]
    scripted["📋 Scripted page<br/>forms · rules"]
    tts["🔊 Text-to-speech"]
    stt --> router
    router --> llm
    router --> scripted
    llm --> tts
    scripted --> tts
  end

  tools[("🔌 Webhooks & MCP tools<br/>billing · records · CRM")]
  human["👩‍💼 Live agent"]

  caller <--> tel
  tel --> stt
  tts --> tel
  llm <--> tools
  scripted <--> tools
  router -. "handoff" .-> human

  classDef accent fill:#F75C7E,stroke:#F75C7E,color:#ffffff
  classDef brain fill:#7C3AED,stroke:#7C3AED,color:#ffffff
  class router accent
  class llm,scripted brain
```

---

## 🚀 Featured Projects

> A mix of what I'm building in the open and the conversational-AI systems I've shipped in production.

<a href="https://github.com/C4rohan/lampline">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/C4rohan/lampline/prod/docs/brand/lampline-logo-dark.png" />
    <img src="https://raw.githubusercontent.com/C4rohan/lampline/prod/docs/brand/lampline-logo-light.png" alt="Lampline" width="200" />
  </picture>
</a>

### 💡 [Lampline](https://github.com/C4rohan/lampline) — *flagship, open source*
**Test and run phone agents on your own machine.** Write conversation tests for any phone agent, including **Dialogflow CX** and **CX Agent Studio**, run them with `vk test` or in CI, and have real phone calls graded by an AI caller. Open source, and free to run with no API keys.

- Tests are plain YAML: what the caller says, which steps the call must reach, and what the agent must or must never say
- `vk bench` compares models by tests passed, response time and cost per call; `vk diff` shows what changed in an agent; test files can run in parallel
- Skills for **Claude Code, Cursor and Codex**, so your coding agent can build an agent, run its tests and fix them
- Runs fully on your own hardware: **20 model providers**, phone and SIP through jambonz, and imports your Dialogflow CX agents

![Stars](https://img.shields.io/github/stars/C4rohan/lampline?style=flat-square&color=F75C7E&labelColor=161b22)
![Release](https://img.shields.io/github/v/release/C4rohan/lampline?style=flat-square&color=7C3AED&labelColor=161b22)
![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=3776AB)
![TypeScript](https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=3178C6)

<a href="https://github.com/C4rohan/lampline">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/C4rohan/lampline/prod/docs/images/builder-dark.webp" />
    <img src="https://raw.githubusercontent.com/C4rohan/lampline/prod/docs/images/builder-light.webp" alt="The Lampline builder" width="100%" />
  </picture>
</a>

### 🛣️ [ioniq6-pilot](https://github.com/C4rohan/ioniq6-pilot)
![Rebased on sunnypilot](https://img.shields.io/github/last-commit/C4rohan/ioniq6-pilot/ioniq6-tizi-custom?display_timestamp=committer&label=rebased%20on%20sunnypilot&style=flat-square&color=7C3AED&labelColor=161b22&logo=git&logoColor=white)

Personal **openpilot** build for a Hyundai Ioniq 6 on a comma 3X — NNLC steering tune, reverse-camera view, sentry mode and a phone dashboard with drive stats and a curve log. Opt-in extras: lane centering, highway smoothing and a StarPilot-based steering controller. Auto-rebased onto new sunnypilot releases. `Python`

### 🤝 HealthAssist — *Production*
Bilingual, cloud-native **Dialogflow CX virtual agent** on **Genesys CX** (us-central1/us-east1 redundancy) automating medical billing & records self-service. **Deflects 20–40% of calls, ~85% lower contact-center cost, 24/7 availability.**

### 🩺 Electronic Visit Verification Bot — *Production*
Multilingual caregiver visit verification over **calls + SMS** using **Voximplant & Telnyx** — real-time compliance tracking and streamlined reporting.

### 🤖 GenAI Suite — *Production*
**GPT-4 + Flask** chatbots and data-analysis tools that cut response times and turn large datasets into decision-ready insights.

---

<details>
<summary>🏆 <b>Where I've Shipped</b> — clients & employers</summary>

<br>

`HCA Healthcare` · `Parallon` · `CereCore` · `Cognizant` · `Verizon` · `University of Maryland Medical Systems` · `Devoted Guardians` · `Prince George's Community College` · `Elara Caring`

</details>

<details>
<summary>🎓 <b>Certifications</b></summary>

<br>

- <img src="https://img.icons8.com/color/48/000000/google-cloud.png" width="20" /> **Google Cloud — Professional Data Engineer**
- <img src="https://img.icons8.com/color/48/000000/azure-1.png" width="20" /> **Microsoft Azure — AI-102: Designing & Implementing an Azure AI Solution**

</details>

---

## 📊 GitHub Stats

<div align="center">
  <img src="stats/stats.svg" height="180" alt="GitHub Stats" />
  <img src="stats/langs.svg" height="180" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=C4rohan&theme=radical&hide_border=true" height="180" alt="GitHub Streak" />
</div>


<!-- Isometric calendar — regenerated daily by .github/workflows/metrics.yml -->
<div align="center">
  <img src="github-metrics.svg" alt="Contributions calendar" />
</div>

<!-- Snake — regenerated daily by .github/workflows/snake.yml -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/C4rohan/C4Rohan/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/C4rohan/C4Rohan/output/github-snake.svg" width="100%" alt="Contribution snake" />
  </picture>
</div>

---

<div align="center">
  <b>If you want to grab coffee ☕️ and talk conversational AI, GenAI, or self-driving cars — reach out!</b>
</div>
