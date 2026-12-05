# agent-replay

Offline regression tests for AI agent tool calls.

![CI](https://img.shields.io/badge/CI-configured-blue) ![Python](https://img.shields.io/badge/python-3.11%2B-blue) ![License](https://img.shields.io/badge/license-MIT-green)

<!-- GIF placeholder: add a terminal demo after recording one. -->

## Quick start

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/). From this directory:

```sh
uv sync --all-groups --no-editable
uv run --no-editable pytest --cov=agent_replay --cov-report=term-missing
uv run --no-editable python examples/mock_agent.py
uv run --no-editable python examples/observed_agent.py
uv run --no-editable agent-replay validate examples/traces/booking.json
uv run --no-editable agent-replay compare examples/traces/booking.json examples/traces/booking-broken.json --json-report report.json
```

The last command intentionally exits 1. An editable local installation is `python -m pip install -e .`. If this package is published under its proposed name, `pip install agent-replay` will be the install command; it is not published by this project yet. The name returned 404 on PyPI on 2026-11-10 and is not reserved. Similar projects already exist, including [Reflight](https://github.com/pauti04/reflight), which instruments and replays agent runs, and [AgentReplay](https://github.com/agentreplay/agentreplay), which covers tracing, observability, and evaluations. This project is not affiliated with them.

## Installation on macOS

The commands above use uv's `--no-editable` mode. This installs the package into the environment instead of relying on an editable-install `.pth` file, which Python skips if a macOS utility marks it hidden. After changing source code, run `uv sync --all-groups --no-editable --reinstall-package agent-replay` to refresh the installed package before running checks. Avoid marking environment files hidden recursively.

## What it checks

Compare a baseline against a **newly observed** trace to identify changed tool names, arguments, order, results, errors, and timestamps. Comparing two stored traces checks only their contents; it does not run an agent. `MockTools` lets an agent under test make calls against recorded outcomes while validating JSON Schemas, call order, arguments and completion. Assert the agent's own response to recorded failures to test error handling; the mock cannot infer whether the agent handled an exception correctly. No network call, tool, shell command, or executable code is invoked from a trace. The agent itself is caller-controlled code.

Each JSON trace has `schema_version: 1` and a `steps` array. Each step has `tool`, `arguments`, `result`, `error`, and `timestamp` (ISO 8601 or null); result and error cannot both be non-null. Input validation supplies null defaults for omitted outcomes and timestamps. JSON arguments and results may include nested JSON values. Protect private data: traces can contain secrets; all included examples are synthetic.

Strict compares values and object key order, including nested arguments, and treats booleans and numbers as different. Loose ignores object key order and keys named by repeatable `--ignore` at any nesting level, including trace fields. Extra keys in arguments only are allowed if their key names are passed with repeatable `--optional`; these names apply at every argument nesting level. Missing expected keys remain failures. List order and all other values remain exact. These options are ignored in strict mode. Be careful: broad key names may hide meaningful differences.

`--json-report report.json` writes a machine-readable object containing an integer `report_version` (currently `1`), a `passed` boolean, and a `differences` array. The version increases only when fields are removed, renamed, or change meaning; new fields may be added within a version, so consumers should check `report_version` and ignore unknown fields. Report paths must not refer to either input trace; existing unrelated report files are overwritten. Exit status is 0 for match, 1 for regression, 2 for bad input. Terminal differences are colored when supported. Use `uv run --no-editable agent-replay compare BASELINE ACTUAL --loose --ignore timestamp --optional request_id`.

## Validate a trace

Run `uv run --no-editable agent-replay validate path/to/trace.json` to check a trace against the supported versioned format before comparing or replaying it. Pass multiple paths (or a shell glob such as `examples/traces/*.json`) to check each file in one run. The command exits 0 when all files are valid; unreadable, malformed, or unsupported traces print a validation error and cause exit 2 after all paths have been checked. Add `--json` to emit a JSON object to stdout with an overall `valid` boolean and an ordered `results` array. Each result has `path` and `valid`; valid entries include `schema_version` and `step_count`, while invalid entries include an `error` string. Exit codes stay the same. This validates the file format, not whether the recorded calls are correct or safe to execute. Trace values may appear in validation errors, so protect CI logs containing sensitive data.

## Export the trace schema

Run `uv run --no-editable agent-replay schema > trace-schema.json` to export the version 1 JSON Schema (Draft 2020-12) for editors and other tools. It describes the standard JSON representation and rejects a step with both a non-null result and error. Enable a date-time format checker in your JSON Schema validator to check timestamps; some validators need an optional format-checking dependency. Pydantic may accept additional coercible inputs, so use `agent-replay validate` for the authoritative runtime check. The generated schema is tied to the installed package version; pin the package version for a stable schema.

## Agent and pytest integration

`tests/test_example.py` demonstrates `@agent_replay.trace("examples/traces/booking.json")`: the decorated test **returns the actual Trace**, supplied independently by the test. Replace the example's constructed Trace with one produced by your agent's tool-call hook; the decorator compares it to the baseline. Pytest fixtures may be parameters of the decorated test. `examples/observed_agent.py` runs a small agent through an instrumented dispatcher, constructs the actual trace from observed calls, and demonstrates a detected regression. `examples/mock_agent.py` shows a separate executable mock-based test and explicitly asserts handling of a tool error. MockTools checks names against the supplied schema registry; every schema is a JSON Schema Draft 2020-12 object, and strict call matching always applies. Call `finish()` to detect missing calls. It does not automatically intercept an SDK or observe arbitrary Python code.

## Import formats

`uv run --no-editable agent-replay import openai messages.json trace.json` or replace `openai` with `anthropic`. The output path must not refer to the input message file; existing unrelated output files are overwritten. Input is a **JSON array of complete conversation messages**, not a provider API response envelope, streaming deltas, or Responses API items. Calls require corresponding results, matched by ID, and retain call order. Timestamps are null. Duplicate pending IDs, malformed calls, and missing/unmatched results fail.

* OpenAI Chat Completions subset: assistant messages with `tool_calls` containing `id`, `type: "function"`, and `function` with `name` and JSON-object string `arguments`; subsequent `role: "tool"` messages contain matching `tool_call_id` and string `content`. Tool content is stored as a string, not parsed as JSON. OpenAI tool messages do not carry a standardized error marker in this subset; they import as results. Plain user/system/developer/assistant messages are ignored.
* Anthropic Messages subset: assistant `content` blocks with `type: "tool_use"`, `id`, `name`, object `input`; user blocks with `type: "tool_result"`, `tool_use_id`, `content` as a string or array of text blocks, and optional `is_error`. Nested text blocks are concatenated in order without separators (an empty array becomes an empty string), losing block boundaries and metadata. Ordinary conversation text blocks and string content are ignored. Image, document, search-result, and other nested block types are unsupported, as are omitted tool-result contents.

Provider formats are described in [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling) and [Anthropic tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview). This custom format is not an OpenTelemetry format; [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) describe telemetry rather than guaranteeing compatibility with this project's traces.

```mermaid
flowchart LR
  A[Provider messages] --> B[Import adapter]
  B --> C[Versioned baseline]
  D[Agent under test] -->|calls| E[Mock tools]
  C --> E
  D -->|independent actual trace| F[Comparator]
  C --> F
  F --> G[Terminal and JSON report]
```

## Development and release

See [CONTRIBUTING.md](CONTRIBUTING.md). CI checks lint, types, tests and build. A tag triggers the release workflow only after a repository and PyPI trusted publisher have been configured; use PyPI's trusted publishing configuration for the repository owner, repository name, workflow `release.yml`, and `pypi` environment. Configure that GitHub environment and protect releases as appropriate. Check distribution-name availability again immediately before release. Nothing has been published.

## Limitations and roadmap

No live recording, SDK interception, streaming, real tool execution, semantic equivalence, nondeterministic matching, or OpenTelemetry export. Schema checks apply to mock calls, not arbitrary trace comparisons. Stored error fields do not establish that an agent recovered; test its behavior. Adapters intentionally support only the subsets above. See [BACKLOG.md](BACKLOG.md) for deferred recording, integrations, viewer, and cost tracking.
