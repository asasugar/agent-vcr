# agent-vcr

> Local AI Agent record/replay proxy & diff cassette (Rust).

## Idea

A lightweight local HTTP/MCP recording and replay proxy built in Rust for AI Agent developers.
Instead of paying for LLM calls and re-running slow multi-step browser/tool trajectories on every edit, it captures sessions locally and supports deterministic replay, forking, and terminal diffs.

## Core Use Cases

- **Local debugging without re-burning tokens**: Replay recorded traces after tweaking prompts, tool schemas, or sampling params.
- **Multi-step / MCP failure isolation**: Pinpoint which turn caused context bloat, bad arguments, or timeouts.
- **Low-cost CI regression**: Commit or attach sanitized `.trace.db` fixtures to catch behavioral drift.
- **Reproducible bug reports**: Share redacted single-file traces in Issues/PRs.
- **Model & cost comparison**: Shadow-replay historical requests to compare tool-call accuracy and token deltas.

## Target Workflow

1. **Record**: Point `OPENAI_BASE_URL` (or MCP proxy port) to `agent-vcr` and run the agent.
2. **Replay / Fork**: Run `instant` for unit tests, `paced` for streaming checks, or `fork` to replay steps `1..N` and switch to live calls at `N+1`.
3. **Diff**: Compare `run_a` vs `run_b` for first divergence turn, tool-call changes, and cost deltas.
4. **Export**: Export a redacted single-file trace for sharing or fixtures.

## MVP Scope

- OpenAI-compatible Chat/Responses streaming (SSE) tee-record & replay
- Local SQLite storage (`session`, `turn`, `chunk_timing`, redacted headers)
- CLI: `record`, `replay`, `list`, `diff`, `export --redact`

## Non-Goals (Early Stage)

- Full-blown hosted SaaS observability platform
- General-purpose network MITM replacement for `mitmproxy`
