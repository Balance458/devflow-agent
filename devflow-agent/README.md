# DevFlow Agent

Multi-agent collaborative software development workflow platform. Decomposes complex engineering tasks into specialized agent pipelines for automated end-to-end execution.

## Architecture

```
User Intent
    │
    ▼
┌─────────────────────────────────────────────────┐
│              Orchestrator (LangGraph)             │
│                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │Requirement│─▶│  Design  │─▶│  Coding  │       │
│  │  Agent   │  │  Agent   │  │  Agent   │       │
│  └──────────┘  └──────────┘  └────┬─────┘       │
│                                    │              │
│  ┌──────────┐  ┌──────────┐       │              │
│  │   Doc    │◀─│  Review  │◀──────┘              │
│  │  Agent   │  │  Agent   │                       │
│  └──────────┘  └──────────┘                       │
└─────────────────────────────────────────────────┘
```

## Agent Pipeline

| Agent | Role | Input | Output |
|-------|------|-------|--------|
| Requirement Agent | Parse user intent, clarify ambiguity | Natural language | Structured task spec |
| Design Agent | Propose architecture, file structure | Task spec | Design doc + file tree |
| Coding Agent | Generate implementation code | Design doc | Source code patches |
| Review Agent | Security audit, style check, logic review | Code patches | Review report |
| Doc Agent | Generate API docs, changelogs | Final codebase | Markdown docs |

## Key Features

- **Long-context reasoning**: Supports 100K+ token context windows for full-repo analysis
- **Tool-use orchestration**: Coordinated function calling across agents (file I/O, shell, web fetch, code execution)
- **Multi-model backend**: Pluggable LLM backends (Claude, GPT, DeepSeek, MiMo)
- **Structured inter-agent communication**: Type-safe message passing between agents via Pydantic schemas

## Tech Stack

- **Agent Framework**: LangChain + LangGraph
- **Frontend Console**: Dify (workflow visualization)
- **LLM Backends**: MiMo-V2.5-Pro, Claude 4.5 Opus, GPT-5, DeepSeek-V3
- **Vector Store**: ChromaDB (for codebase indexing)
- **Language**: Python 3.11+

## Quick Start

```bash
pip install -r requirements.txt
cp .env.example .env  # Add your API keys
python src/orchestrator.py --task "Add rate limiting to API gateway"
```

## Project Status

Early development. Core agent pipeline is functional, working on:
- [ ] Streaming inter-agent context
- [ ] Parallel agent execution
- [ ] MiMo-V2.5-Pro backend integration and benchmarking
- [ ] Dify workflow export templates

## License

MIT
