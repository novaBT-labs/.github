<img src="./assets/hero.svg" width="100%" alt="novaBT labs: Agent Skills, BHGraph, JevDocs and Sedge feed an AI agent, and Tracewise records every step" />

An AI agent is only as good as what it can see. novaBT labs builds the open-source layer around it: five tools that run on your own machine or server and work with the agents you already use.

| If you want to | Use |
| :-- | :-- |
| See what your agent did, and why it failed | [**Tracewise**](#tracewise) |
| Let a coding agent understand your whole repo | [**BHGraph**](#bhgraph) |
| Turn messy PDFs into clean input for RAG | [**JevDocs**](#jevdocs) |
| Give an agent your notes without giving them away | [**Sedge**](#sedge) |
| Teach an agent how to do design, 3D and game work | [**Agent Skills**](#agent-skills) |

---

## Tracewise

**Observability for AI agents.** Replay a run as a tree of spans, search inside every prompt and response, and catch regressions with evals in CI.

<img src="./assets/tracewise-flow.svg" width="100%" alt="Tracewise pipeline: OpenTelemetry spans over gRPC to a Rust server, then RabbitMQ, then ClickHouse and Quickwit, queried from the UI, SQL or MCP" />

- Automatically traces LangChain, the Vercel AI SDK, OpenAI, Anthropic, Gemini and more
- Describe a behaviour in plain English, such as "agent is stuck in a loop", and get told when it happens
- Query traces, metrics and events with SQL

```sh
git clone https://github.com/novaBT-labs/Tracewise.git
cd Tracewise && docker compose up -d
```

<code>Rust</code> <code>Actix Web</code> <code>Tokio</code> <code>gRPC</code> <code>OpenTelemetry</code> <code>ClickHouse</code> <code>Quickwit</code> <code>RabbitMQ</code> <code>Next.js</code> · **[Open the repo →](https://github.com/novaBT-labs/Tracewise)**

---

## BHGraph

**A map of your codebase for coding agents.** Tree-sitter parses every file into a local SQLite graph of symbols, calls and imports. One MCP call returns a whole call path, so the agent stops grepping file by file.

<img src="./assets/bhgraph-calls.svg" width="100%" alt="Tool calls with and without BHGraph: VS Code 4 vs 21, Excalidraw 9 vs 15, Django 3 vs 13, Tokio 6 vs 14, OkHttp 5 vs 10, Gin 5 vs 9, Alamofire 5 vs 12" />

<sub>Median of 4 runs per codebase with Claude Opus 4.8. <a href="https://github.com/novaBT-labs/BHgraph#benchmark-results">Full method and results</a>.</sub>

- Follows links that plain call graphs miss: routes, React state and event emitters
- Updates itself as files change
- Works with Claude Code, Cursor, Codex, Gemini and others, and your code never leaves your machine

```sh
npm i -g bhgraph
bhgraph install                  # connect it to your agents
cd your-project && bhgraph init  # build the graph
```

<code>TypeScript</code> <code>Tree-sitter</code> <code>WebAssembly</code> <code>SQLite</code> <code>MCP</code> · **[Read the docs →](https://novabt-labs.github.io/BHgraph/)** · **[Open the repo →](https://github.com/novaBT-labs/BHgraph)**

---

## JevDocs

**One messy PDF in, clean separate documents out.** It finds where each document starts and ends, labels it, and keeps tables whole, so your RAG pipeline indexes documents instead of random chunks.

<a href="https://github.com/novaBT-labs/Jev-Docs"><img src="https://raw.githubusercontent.com/novaBT-labs/Jev-Docs/main/results_linked/01_jev_docs_live_product_splitting.png" width="100%" alt="The JevDocs studio splitting a PDF packet into four documents" /></a>

<img src="./assets/jevdocs-flow.svg" width="100%" alt="JevDocs pipeline: local OCR, boundary decisions, deterministic split, verified export" />

- **6.4× faster** splitting than the LLM baseline: 210 ms against 1,352 ms, median
- All 10 test tables kept intact
- Uncertain cuts are flagged for review instead of guessed

<sub>Measured on 40 public documents from the IRS, Treasury, BEA and SEC. <a href="https://github.com/novaBT-labs/Jev-Docs#readme">See the benchmark</a>.</sub>

<code>Python</code> <code>LiteParse</code> <code>Pydantic</code> <code>FastAPI</code> <code>PDFium</code> · **[Open the repo →](https://github.com/novaBT-labs/Jev-Docs)**

---

## Sedge

**A second brain that stays on your computer.** Write, link and search your notes offline, then let your AI use them over MCP. No account, no subscription, no telemetry.

- Your files are the source of truth. The search index can be deleted and rebuilt at any time
- Sync through your own S3 or WebDAV storage, or don't sync at all
- Apps for macOS, Windows and Linux

<code>Go</code> <code>TypeScript</code> <code>Electron</code> <code>SQLite FTS5</code> <code>MCP</code> · **[Download →](https://novabt-labs.github.io/Sedge-/)** · **[Open the repo →](https://github.com/novaBT-labs/Sedge-)**

---

## Agent Skills

**Playbooks your agent can follow.** Each skill is a folder with a `SKILL.md`, so good workflows for interface design, Three.js scenes, illustration and playable games are written down once and reused in Claude, Codex or Cursor.

**[Browse the demos →](https://github.com/novaBT-labs/Agent-Skills/blob/main/DEMOS.md)** · **[Open the repo →](https://github.com/novaBT-labs/Agent-Skills)**

---

## Standing on open source

Tracewise builds on [Laminar](https://github.com/lmnr-ai/lmnr). Sedge is a fork of [SiYuan](https://github.com/siyuan-note/siyuan). BHGraph is based on CodeGraph by Colby Mchenry. Agent Skills comes from [Meng To's Skills](https://github.com/MengTo/Skills). Thank you to everyone behind them. Each repository has its own license.

<p align="center">Made by <a href="https://github.com/BharanitharanKR">Bharanitharan K R</a></p>
