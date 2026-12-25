# Enterprise AI Support Agent

[![CI](https://github.com/aadipatelll/enterprise-ai-support-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/aadipatelll/enterprise-ai-support-agent/actions/workflows/ci.yml)

A support chatbot that answers employee questions from company policy documents and cites its sources. If the documents don't cover a question, it says so and offers to open a support ticket through an MCP server.

It runs locally on [Ollama](https://ollama.com), so there's no API key to set up.

## Features

- Answers cite the policy sections they came from, and clicking a citation opens the document
- Declines questions the documents don't cover, then pre-fills a ticket
- MCP server with `create_ticket`, `update_ticket`, and `get_ticket_status` tools
- Evaluation script that compares chunk sizes, top-k values, and prompts on 30 test questions
- Keyboard and screen reader support in the chat UI

## Architecture

```mermaid
flowchart LR
    user([Employee]) --> ui["React UI"]
    ui --> api["FastAPI backend"]
    api -- "embed + generate" --> ollama["Ollama"]
    api -- "top-k search" --> pg[("PostgreSQL + pgvector")]
    api -- "MCP over HTTP" --> mcp["Ticket MCP server"]
    mcp -- "tickets table" --> pg
    docs[/"data/docs/*.md"/] --> ingest["Ingestion job"]
    ingest -- "embed" --> ollama
    ingest -- "chunks + metadata" --> pg
```

For each question, the backend fetches the closest chunks from pgvector and drops any below a similarity threshold. If none are left, it offers a ticket without calling the LLM. Otherwise the chunks go into the prompt as numbered sources, and the model either cites them or replies that they don't contain the answer.

## Tech stack

- **Backend:** Python 3.12, FastAPI, LangChain, Pydantic, SQLAlchemy
- **Database:** PostgreSQL with pgvector
- **Models:** `llama3.1:8b` and `nomic-embed-text` through Ollama
- **Tickets:** Python MCP SDK
- **Frontend:** React, TypeScript, Vite
- **Testing and tooling:** pytest, Vitest, React Testing Library, Docker Compose, GitHub Actions, ruff, ESLint

## Setup (Windows)

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and [Ollama](https://ollama.com/download/windows), then run:

```powershell
ollama pull llama3.1:8b
ollama pull nomic-embed-text
copy .env.example .env
docker compose up --build
```

The first start also embeds the documents in `data/docs`. Then open:

- Chat UI: http://localhost:5173
- API docs: http://localhost:8000/docs

Try "How many PTO days carry over into next year?", which is in the documents, and "Can I bring my dog to the office?", which isn't.

Model names, chunk size, top-k, and the similarity threshold are set in `.env`; see [`.env.example`](.env.example). After changing the documents or chunk size, run `docker compose run --rm ingest`.

## Tests

The tests use a fake LLM and fake embeddings, so they don't need Ollama or Docker. You'll need Python 3.12 and Node.js 24 or newer.

```powershell
# Backend and evaluation
cd backend
py -3.12 -m venv .venv; .venv\Scripts\activate
pip install -e ".[dev]"
pytest
cd ..\eval; pytest

# MCP server
cd ..\mcp_server
py -3.12 -m venv .venv; .venv\Scripts\activate
pip install -e ".[dev]"
pytest

# Frontend
cd ..\frontend
npm ci; npm test
```

CI runs these plus linting on every push and pull request, along with pgvector tests against a real Postgres.

## Evaluation

`eval/questions.json` has 30 questions: 26 with an expected answer and source, and 4 the documents don't cover, which the agent should decline. With Ollama running and the backend venv set up:

```powershell
cd backend; .venv\Scripts\activate; cd ..
python eval/run_eval.py --chunk-sizes 300 800 --top-ks 2 4 --prompts v1 v2
```

This makes up to 240 LLM calls, so add `--limit 5` for a quick run. It writes a comparison table to `eval/results/results.md` covering:

- **Retrieval hit rate:** an expected source was in the top-k chunks
- **Answer accuracy:** the answer contained the expected facts, or the agent correctly declined
- **Correct abstentions:** uncovered questions the agent declined
- **Citation accuracy:** the answer cited an expected source
- **Latency:** average seconds per question

## Design decisions

**Section-based chunking.** Policy documents are already organized by heading, so splitting there keeps each chunk on one topic and gives citations a section name to point to. Long sections are split again by size. This does depend on documents having decent headings.

**pgvector.** Tickets already needed Postgres, so this avoided running a second database. A dedicated vector store would make more sense at a much larger scale.

**MCP for tickets.** Any MCP client can use the ticket tools, not just this app, and the backend never touches the tickets table directly. The cost is one more service to run.

## What I'd improve next

- Combine keyword and vector search, which should help with exact terms like error messages
- Stream answers, since local models can be slow
- Add login, so tickets belong to a user and documents can have access rules
- Re-embed only the documents that changed
