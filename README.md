# Ahmad Omar

**AI Engineer — LLMs · Agentic AI · RAG**

M.Sc. Computer Science student at TU Darmstadt (graduating ~2027) and AI Engineer (working
student) at C24 Bank, where I build production LLM and multi-agent systems. My work spans both
sides of the stack: shipping agentic tooling into production (MCP servers, LangGraph multi-agent
workflows, OAuth-secured integrations) and the research that underpins it — reproducible data
curation for multilingual LLM post-training and reasoning benchmarks. I care about systems that
are measurable, grounded, and don't hallucinate. Currently relocating to NRW (Bochum) and open to
working-student roles now and full-time from 2027, remote-friendly.

## What I'm working on

**[Polyglot Thoughts](https://github.com/Ahmad21Omar/Polyglot_Data_Filtering_and_Processing_Pipeline) — multilingual data curation for LLM post-training** *(M.Sc. thesis)*
A reproducible, stage-by-stage pipeline that turns raw public corpora into two training-ready
datasets, used to fine-tune NVIDIA Nemotron and evaluate across five languages:
- **[SFT-Collection-v2](https://huggingface.co/datasets/ahmad21omar/SFT-Collection-v2)** — 23.9M reasoning traces (~89B tokens, 6 languages), filtered and deduplicated from 85.7M raw rows across 15 public datasets.
- **[RL-Collection-v1](https://huggingface.co/datasets/ahmad21omar/RL-Collection-v1)** — 1.08M verifiable-reward prompts with 14 deterministic verifier types, from 9 datasets (for RLVR / GRPO / PPO).

**[Vibe_Watch](https://github.com/Ahmad21Omar/Vibe_Watch) — semantic movie & TV recommender (RAG)**
Describe a mood or theme in natural language and get grounded, LLM-reasoned recommendations
instead of keyword matches. Vector retrieval over a Qdrant index, then generation constrained to
the retrieved titles. Python · FastAPI · Qdrant · Gemini embeddings · LangGraph.

**[SLR-Bench](https://arxiv.org/abs/2506.15787) — a scalable reasoning benchmark for LLMs**
A logical-reasoning benchmark with 19k+ Prolog-verifiable prompts across 20 graded difficulty
levels. Paper: [arXiv:2506.15787](https://arxiv.org/abs/2506.15787) · Code: [ScalableLogicalReasoning](https://github.com/Ahmad21Omar/ScalableLogicalReasoning)

## Selected work at C24 Bank

- Built **MCP (Model Context Protocol) servers** connecting LLM agents to 9 internal enterprise systems (issue tracking, documentation, code, analytics, office documents, and more) — from concept to production.
- **Multi-agent systems** with LangGraph, OpenHands and n8n, including a duplicate-detection agent for ticket creation.
- OAuth 2.0 across multiple MCP servers; cut token usage by moving tool payloads from JSON to the TOON format; prompt-injection-prevention best practices.

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
&nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Weights & Biases](https://img.shields.io/badge/W%26B-FFBE00?style=flat&logo=weightsandbiases&logoColor=black)
&nbsp;
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat&logo=qdrant&logoColor=white)

**LLMs & agents:** Fine-tuning (SFT / RL), RAG, embeddings, knowledge graphs, tool/function
calling, MCP, prompt engineering · **MLOps:** Docker, CI/CD, Git, data pipelines (n8n, Windmill)

## Currently exploring

RAG evaluation (RAGAS) · Azure AI · MLOps

## Links

[LinkedIn](https://www.linkedin.com/in/ahmadomar-652933244) ·
[Hugging Face](https://huggingface.co/ahmad21omar) ·
[Email](mailto:ahmad2017omar@gmail.com)

---

<sub>

![GitHub stats](https://github-readme-stats.vercel.app/api?username=Ahmad21Omar&show_icons=true&hide=stars&hide_title=true&hide_border=true&count_private=true&theme=graywhite)

</sub>
