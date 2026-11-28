# AgentEval

A learning project for evaluating LLM agents. The thing under test is **BookBot**, a LangGraph RAG chatbot over three Project Gutenberg books (*Pride and Prejudice*, *The Adventures of Sherlock Holmes*, *Frankenstein*). It uses Claude via `langchain-anthropic`.

## Layout

| Folder | Role |
|---|---|
| `src/bookbot/` | The system under test: ingestion, retriever, tools, LangGraph agent, CLI |
| `evals/` | The harness: golden dataset, evaluators, calibration labels, runner. Plain Python. |
| `tests/unit/` | Fast, free, deterministic tests of the harness and bot plumbing |
| `tests/evals/` | pytest entry points that call the real bot (smoke for CI, full nightly) |

## Setup

```bash
uv sync
cp .env.example .env   # then add your keys
uv run pytest -m unit
```

## Roadmap

0. Setup
1. Ingestion (download, chunk, embed, Chroma)
2. Agent (LangGraph graph, tools, checkpointer, CLI)
3. Golden dataset (25 to 30 cases)
4. Deterministic and retrieval evaluators (hit@k, recall@k)
5. Trajectory evaluators
6. LLM-as-judge and judge calibration
7. Runner, reports and score gates
8. CI and reliability (repeat runs, flakiness)
9. Stretch experiments, including "hard mode": add *Sense and Sensibility* and measure same-author confusion
