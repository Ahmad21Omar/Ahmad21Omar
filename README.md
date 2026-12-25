# Ahmad Omar

**I build LLM agents, and I measure whether they actually work.**

AI Engineer (working student) at CHECK24, where I build evaluation pipelines for LLM agents.
Before that, a year at C24 Bank with MCP servers and multi-agent systems. I am finishing my
M.Sc. in Computer Science at TU Darmstadt and looking for a **full-time AI Engineer role from
April 2027**, in North Rhine-Westphalia or remote.

[LinkedIn](https://www.linkedin.com/in/ahmadomar-652933244) ·
[Hugging Face](https://huggingface.co/ahmad21omar) ·
[Email](mailto:ahmad2017omar@gmail.com)

## Projects

### [Airlock](https://github.com/Ahmad21Omar/airlock)

<a href="https://ahmad21omar.github.io/airlock/"><img src="https://raw.githubusercontent.com/Ahmad21Omar/airlock/main/docs/cockpit.jpg" width="720" alt="Airlock: a planted instruction makes an agent read the payroll, and a defense stops the mail to the attacker"></a>

Attack an MCP agent, switch on defenses, and see what each one stops and what it costs. I ran
all 64 combinations of six defenses. Two good ones stop as much as all six and break fewer
normal tasks. **[Try it in the browser](https://ahmad21omar.github.io/airlock/)**

`Python` `MCP` `LangGraph` `FastAPI` `React` `TypeScript`

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Ahmad21Omar/Vibe_Watch"><img src="https://raw.githubusercontent.com/Ahmad21Omar/Vibe_Watch/main/docs/screenshot.png" alt="Vibewatch: a request in plain language, the recommendation, and the titles it is based on"></a>

### [Vibewatch](https://github.com/Ahmad21Omar/Vibe_Watch)

Describe a mood, get films and series with reasons. Answers use only titles the search found.
I built hybrid search, measured it, and dropped it: recall@5 fell from 0.83 to 0.56.

`Python` `FastAPI` `Qdrant` `LangGraph` `Gemini`

</td>
<td width="50%" valign="top">

### [Polyglot Thoughts](https://github.com/Ahmad21Omar/Polyglot_Data_Filtering_and_Processing_Pipeline)

My master's thesis (grade 1.0): a pipeline that turns public data into training sets for
multilingual reasoning models. I fine-tuned NVIDIA Nemotron on the result and evaluated it in
five languages.

- [SFT collection](https://huggingface.co/datasets/ahmad21omar/Polyglot-Thoughts-SFT-Collection):
  23.9M reasoning traces, about 123B tokens
- [RL collection](https://huggingface.co/datasets/ahmad21omar/Polyglot-Thoughts-RL-Collection):
  1.07M prompts with answers that code can check

`Python` `PyArrow` `Hugging Face` `SFT` `RL`

### [ai-travel-planner](https://github.com/Ahmad21Omar/ai-travel-planner)

The model understands the request and writes the answer. Prices, dates and budget are
calculated in code, with 113 tests.

`TypeScript` `Node` `zod`

</td>
</tr>
</table>

**Research:** I contributed to [SLR-Bench](https://arxiv.org/abs/2506.15787), a benchmark for
logical reasoning in LLMs with more than 19,000 prompts
([code](https://github.com/ml-research/ScalableLogicalReasoning),
[data](https://huggingface.co/datasets/AIML-TUDA/SLR-Bench)).

## Work

**CHECK24, since August 2026.** Evaluation pipelines for LLM agents: automated regression
tests, checks of tool calls and agent steps, and tracing with Langfuse.

**C24 Bank, September 2025 to July 2026.** MCP servers that connect LLM agents to nine internal
systems, OAuth 2.0 across them, and multi-agent systems with LangGraph and OpenHands.

**AIML Lab, TU Darmstadt, 2025.** Fine-tuning and evaluation of LLMs for SLR-Bench.

**mbi, 2023 to 2025.** Full-stack development with Angular, ASP.NET and SQL Server.

## Tools I use

| | |
|---|---|
| **Agents** | LangGraph, MCP, tool calling, multi-agent systems |
| **Evaluation** | Langfuse, LLM-as-judge, gold sets, benchmark design |
| **Models** | Hugging Face Transformers, PyTorch, LoRA, SFT |
| **Software** | Python, TypeScript, C#, SQL, FastAPI, Docker, GitHub Actions |
