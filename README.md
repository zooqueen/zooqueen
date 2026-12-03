<p align="center">
  <a href="https://hanzo.ai">
    <img src="./assets/header.svg" alt="Antje Worring — CEO @ Hanzo AI" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://hanzo.ai"><img src="https://img.shields.io/badge/Start_Building-hanzo.ai-09090b?style=for-the-badge" alt="Start Building at hanzo.ai" /></a>
  <a href="https://cloud.hanzo.ai"><img src="https://img.shields.io/badge/Hanzo_Cloud-Get_API_Key-18181b?style=for-the-badge" alt="Hanzo Cloud" /></a>
  <a href="https://docs.hanzo.ai"><img src="https://img.shields.io/badge/Docs-docs.hanzo.ai-27272a?style=for-the-badge" alt="Hanzo Docs" /></a>
  <a href="https://www.linkedin.com/in/antje-worring/"><img src="https://img.shields.io/badge/LinkedIn-Antje_Worring-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/hanzoai"><img src="https://img.shields.io/badge/X-@hanzoai-000000?style=for-the-badge&logo=x&logoColor=white" alt="X @hanzoai" /></a>
</p>

Hi — I'm **Antje Worring**, CEO of **[Hanzo AI](https://hanzo.ai)** and co-founder of **[Zoo Labs Foundation](https://github.com/zoo-labs)**.

We build **open, provider-agnostic AI infrastructure** — frontier & Zen foundational models, an OpenAI-compatible `/v1` inference API, an open-source cloud control plane, and 260+ MCP tools — so developers can ship AI agents and apps without vendor lock-in.

---

### Try Hanzo in 30 Seconds

**1. Drop-in OpenAI-Compatible API** — keep your existing SDK, point `base_url` to `https://api.hanzo.ai/v1`, and route across Zen + 66+ models ([get a key at hanzo.ai](https://hanzo.ai)):

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.hanzo.ai/v1",
    api_key="sk-YOUR-HANZO-KEY",
)

resp = client.chat.completions.create(
    model="zen6",
    messages=[{"role": "user", "content": "Ship faster without vendor lock-in."}],
)
print(resp.choices[0].message.content)
```

**2. Install the Hanzo CLI & AI Coding Agent** (single Rust binary):

```bash
curl -fsSL https://hanzo.sh | sh
```

---

### Building Open-Source AI? We'll Cover Your Compute.

If you maintain an open-source **AI agent, MCP server, coding assistant, LLM gateway, or developer tool**, we'd love to support what you're building with **complimentary Hanzo AI compute credits** — no strings attached.

- **Independent OSS builders & active maintainers:** complimentary starter & ongoing API credits
- **Growing projects & strategic integrations:** dedicated compute sponsorship + engineering support
- **Get started:** sign up at **[hanzo.ai](https://hanzo.ai)** and send me a quick note on **[LinkedIn](https://www.linkedin.com/in/antje-worring/)** or **[X (@hanzoai)](https://x.com/hanzoai)** with your repo link.

---

### Open-Source Stack I'm Building With the Team

| Project | What It Does | Stars |
| --- | --- | --- |
| **[hanzoai/ai](https://github.com/hanzoai/ai)** | OpenAI-compatible `/v1` LLM control plane, RAG & model hub (66+ models, pure Go) | ![Stars](https://img.shields.io/github/stars/hanzoai/ai?style=flat-square&color=18181b) |
| **[hanzoai/cli](https://github.com/hanzoai/cli)** | AI coding agent + every Hanzo Cloud product in one Rust binary (`hanzo.sh`) | ![Stars](https://img.shields.io/github/stars/hanzoai/cli?style=flat-square&color=18181b) |
| **[hanzoai/mcp](https://github.com/hanzoai/mcp)** | Model Context Protocol server with **260+ tools** for autonomous AI agents | ![Stars](https://img.shields.io/github/stars/hanzoai/mcp?style=flat-square&color=18181b) |
| **[hanzoai/cloud](https://github.com/hanzoai/cloud)** | Hanzo Cloud OSS core — single Go binary (Apache-2.0 / MIT) | ![Stars](https://img.shields.io/github/stars/hanzoai/cloud?style=flat-square&color=18181b) |
| **[hanzoai/ui](https://github.com/hanzoai/ui)** | React component library for AI applications ([ui.hanzo.ai](https://ui.hanzo.ai)) | ![Stars](https://img.shields.io/github/stars/hanzoai/ui?style=flat-square&color=18181b) |
| **[hanzoai/engine](https://github.com/hanzoai/engine)** | Native Rust LLM & embedding inference engine for foundational models | ![Stars](https://img.shields.io/github/stars/hanzoai/engine?style=flat-square&color=18181b) |
| **[hanzoai/python-sdk](https://github.com/hanzoai/python-sdk)** | Complete Python SDK: agents, MCP tools, memory, inference, cloud & KMS | ![Stars](https://img.shields.io/github/stars/hanzoai/python-sdk?style=flat-square&color=18181b) |
| **[zooqueen/antjeworring.com](https://github.com/zooqueen/antjeworring.com)** | Open-source personal homepage & blog — AI research essays, ventures & Hanzo OSS links | ![Stars](https://img.shields.io/github/stars/zooqueen/antjeworring.com?style=flat-square&color=18181b) |
| **[zoo-labs/zoo](https://github.com/zoo-labs/zoo)** | Zoo Labs Foundation — open decentralized AI & DeSci research network | ![Stars](https://img.shields.io/github/stars/zoo-labs/zoo?style=flat-square&color=18181b) |

---

<p align="center">
  <a href="https://hanzo.ai"><strong>hanzo.ai</strong></a> ·
  <a href="https://cloud.hanzo.ai">cloud.hanzo.ai</a> ·
  <a href="https://docs.hanzo.ai">docs.hanzo.ai</a> ·
  <a href="https://hanzo.app">hanzo.app</a> ·
  <a href="https://github.com/zooqueen/antjeworring.com">Personal Blog &amp; Homepage (OSS)</a>
</p>
