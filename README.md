<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img alt="Shaktisinh Chavda. I build AI that listens, acts, and gets measured." src="./assets/header-light.svg" width="100%">
</picture>

```text
span.00  boot      AI Product Engineer @ SaarthiOS, Ahmedabad
span.01  act       building Right Hand, an AI chief of staff for executives
span.02  train     GRPO on a 0.5B model, one 4 GB GPU
span.03  ship      voice agents, agentic enterprise software, RAG with citations
span.04  measure   benchmark tasks for frontier models
```

### Now

**AI Product Engineer at SaarthiOS**, building **Right Hand**: an AI chief of staff that turns a company's mailboxes into a working desk. I built its agentic RAG with checked citations, the AI co-workers that form from each desk's own tasks, and its next-move writer.

Before that: multilingual sales voice agents at **SalesAgents AI** and benchmark tasks for frontier models at **Ambiguity Labs**. Final-year B.Tech in AI & ML at L.D. College of Engineering.

### Selected builds

| | What it is | The decision that made it work |
|---|---|---|
| **[browser-agent-rl](https://github.com/Shaktisinhchavda/browser-agent-rl)** | Qwen2.5-0.5B learns to operate a live web page with SFT, then GRPO, on a single 4 GB GPU | A reward ladder (format, valid action, winning click) gives GRPO signal before the policy has ever succeeded |
| **[webmorph](https://github.com/Shaktisinhchavda/webmorph)** | Click any element on any site, say what to change, watch it change | The model never rewrites HTML. It returns a small JSON patch, so nothing breaks and edits stay cheap |
| **[VizDataAI](https://github.com/Shaktisinhchavda/VizDataAI)** | A spreadsheet you talk to, on a local 7B model | Writes and reads are split across two agents, so asking a question can never change your data |
| **[Reverse-repo](https://github.com/Shaktisinhchavda/Reverse-repo)** | Paste a GitHub URL, get the spec you would hand an AI to rebuild it | Deterministic heuristics read the structure first, the LLM only sees a compact summary |
| **[memory-mcp](https://github.com/Shaktisinhchavda/memory-mcp)** | Local-first MCP server for your notes, files and code activity | Semantic search plus a knowledge graph, exposed to any agent over MCP |

### Tools

```text
models   PyTorch  TRL  LoRA/QLoRA  GRPO  SFT  Transformers  TensorFlow
agents   LangGraph  LangChain  CrewAI  Google ADK  MCP  RAG  evals
voice    STT  VAD  turn-taking  TTS  prompt nodes  post-call analysis
ship     Python  TypeScript  FastAPI  Next.js  Playwright  Docker  Postgres  Ollama
```

### Reach me

[shaktisinh.engineer](https://www.shaktisinh.engineer) &nbsp;/&nbsp; [LinkedIn](https://www.linkedin.com/in/connectshaktisinh/) &nbsp;/&nbsp; [connectshaktisinh@gmail.com](mailto:connectshaktisinh@gmail.com)
