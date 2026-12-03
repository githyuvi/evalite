# evalite

[![PyPI version](https://img.shields.io/pypi/v/evalite.svg)](https://pypi.org/project/evalite/)
[![Python versions](https://img.shields.io/pypi/pyversions/evalite.svg)](https://pypi.org/project/evalite/)
[![License: MIT](https://img.shields.io/pypi/l/evalite.svg)](https://github.com/githyuvi/evalite/blob/main/LICENSE)

A lightweight evaluation framework for LLM systems.

`evalite` helps you test agents, pipelines, and multi-turn conversations as real black-box systems. You plug in an agent with a plain async `send(messages)` method, define a test case, and score the result with built-in or custom scorers — without forcing you to subclass anything or rewrite your app around the framework.

## Why evalite?

- Evaluate any LLM system end-to-end, from a single model call to a tool-using agent or RAG pipeline.
- Run single-turn and multi-turn tests with the same workflow.
- Use built-in scorers for exact match, substring checks, regex, JSON paths, tool calls, semantic similarity, and LLM-judged grading.
- Keep your evaluator code plain and minimal: each extension point is just a protocol with the required method.
- Add persistence, a REST/WebSocket API, and extra model support only when you need them.

Required dependencies are intentionally small: `pydantic`, `pyyaml`, `typer`, and `httpx`. Storage, semantic similarity, LLM judge integrations, and the API server are optional extras.

## Install

```bash
pip install evalite
```

Optional extras:

```bash
pip install "evalite[storage]"   # SQLite/PostgreSQL persistence
pip install "evalite[server]"    # REST + WebSocket API server
pip install "evalite[semantic]"  # embedding-based similarity scorer
pip install "evalite[litellm]"   # LLM judge through LiteLLM-supported models
```

## Quickstart

### 1) Write an agent adapter

```python
# agent.py
from dataclasses import dataclass, field

@dataclass
class AgentResponse:
    content: str
    metadata: dict = field(default_factory=dict)

class Agent:
    async def send(self, messages: list[dict]) -> AgentResponse:
        last = messages[-1]["content"] if messages else ""
        return AgentResponse(content=last)
```

### 2) Define a test set

Single-turn cases can be written in YAML:

```yaml
# test-set.yaml
name: echo_agent_smoke_test
cases:
  - id: smoke_001
    input: "the answer is 42"
    expected:
      contains: "42"
    tags: [smoke]
    iterations: 1
```

Multi-turn conversation tests are defined in Python; see the features and docs below.

### 3) Run the evaluation

```bash
evalite run test-set.yaml --agent agent.py
```

`evalite` exits with a pass/fail status, so it works cleanly in CI and local automation.

## Features

- Persistent storage: SQLite or PostgreSQL via the `storage` extra. Use `--db` with `evalite run`, inspect results with `evalite results`, and initialize a database with `evalite db migrate`.
- Built-in scorers: exact/substring match, JSON path, regex, tool-call verification, semantic similarity, and a multi-step LLM-judge pipeline for extraction, classification, and weighted scoring.
- Multi-turn testing: `ConversationRunner` evaluates scripted or dynamically generated follow-up turns through a plain `ConversationDriver` implementation.
- API access: `evalite serve` exposes a REST + WebSocket server for programmatic run access and live progress tracking.
- Enterprise-friendly networking: proxy support, mutual TLS, custom CA bundles, and automatic secret redaction in logs.

A scorer is just an async protocol with a `score(input, expected, actual)` method, so custom scoring logic plugs in without subclassing or framework-specific wrappers.

## Examples

See [evalite-demos](https://github.com/githyuvi/evalite-demos) for full example applications built with `evalite`, including an agent under test, an evaluation suite, and a results viewer.

## Documentation

- [Protocols](https://github.com/githyuvi/evalite/blob/main/docs/protocols.md): the `AgentAdapter`, `Scorer`, and `ConversationDriver` extension points.
- [CLI reference](https://github.com/githyuvi/evalite/blob/main/docs/cli.md): `run`, `serve`, `db migrate`, and `results`.
- [Docs index](https://github.com/githyuvi/evalite/tree/main/docs): more project documentation and usage details.

## Contributing

See [CONTRIBUTING.md](https://github.com/githyuvi/evalite/blob/main/CONTRIBUTING.md).

## License

MIT — see [LICENSE](https://github.com/githyuvi/evalite/blob/main/LICENSE).
