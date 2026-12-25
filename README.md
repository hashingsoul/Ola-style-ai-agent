# Ola-style-ai-agent

AI agent project built with Python 3.11+, LangChain, and LangGraph.

## Project Structure

```text
Ola-style-ai-agent/
├── agents/                          # Agent modules (e.g., sql_analyst.py)
├── data/                            # Local data files
├── src/ola_style_ai_agent/          # Package source
├── utils/                           # Shared utilities
├── main.py                          # Application entry point
├── pyproject.toml                   # Project metadata & dependencies (uv)
├── uv.lock                          # Locked dependencies
├── .python-version                  # Python version (3.11)
├── .env.example                     # Example environment variables
└── SQL Analyst Agent Workflow.png   # SQL Analyst Agent workflow diagram
```

## Setup

1. Copy `.env.example` to `.env` and set your `api_key`.
2. Install dependencies with `uv`:

```bash
uv sync
```
