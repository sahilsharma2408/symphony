# Symphony

Symphony turns project work into isolated, autonomous implementation runs, allowing teams to manage
work instead of supervising coding agents.

[![Symphony demo video preview](.github/media/symphony-demo-poster.jpg)](.github/media/symphony-demo.mp4)

_In this [demo video](.github/media/symphony-demo.mp4), Symphony monitors a Linear board for work and spawns agents to handle the tasks. The agents complete the tasks and provide proof of work: CI status, PR review feedback, complexity analysis, and walkthrough videos. When accepted, the agents land the PR safely. Engineers do not need to supervise Codex; they can manage the work at a higher level._

> [!WARNING]
> Symphony is a low-key engineering preview for testing in trusted environments.

## How it works

Symphony is a long-running service that bridges an issue tracker and a coding agent:

1. **Poll** — Symphony polls Linear for issues in active states (e.g. `In Progress`).
2. **Isolate** — Each issue gets its own workspace directory, cloned fresh from your repository.
3. **Dispatch** — Symphony launches a coding agent (Codex in app-server mode) inside that workspace with a workflow prompt constructed from the issue details.
4. **Monitor** — The agent works on the issue autonomously, updating Linear and opening PRs as directed by the workflow prompt.
5. **Reconcile** — When an issue moves to a terminal state (`Done`, `Cancelled`, etc.), Symphony stops the active agent and cleans up the workspace.

The workflow prompt and runtime settings live in a `WORKFLOW.md` file that you version alongside your code, giving teams full control over agent behavior.

## Getting started

### Requirements

Symphony works best in codebases that have adopted
[harness engineering](https://openai.com/index/harness-engineering/). Symphony is the next step —
moving from managing coding agents to managing work that needs to get done.

You will need:

- A Linear workspace with a project and the API key for it.
- A coding agent that supports Codex app-server mode (e.g. [Codex CLI](https://github.com/openai/codex)).
- A `WORKFLOW.md` file in your repository (see [Configuration](#configuration)).

### Option 1: Make your own

Build Symphony in any language using the language-agnostic spec:

```
Implement Symphony according to the following spec:
https://github.com/openai/symphony/blob/main/SPEC.md
```

### Option 2: Use the Elixir reference implementation

The `elixir/` directory contains a working Elixir/OTP implementation. See
[elixir/README.md](elixir/README.md) for full setup instructions.

**Quick start:**

```bash
git clone https://github.com/openai/symphony
cd symphony/elixir
mise trust && mise install
mix setup && mix build
./bin/symphony ./WORKFLOW.md
```

Or ask your coding agent to set it up for you:

```
Set up Symphony for my repository based on
https://github.com/openai/symphony/blob/main/elixir/README.md
```

## Configuration

Symphony's behavior is controlled by a `WORKFLOW.md` file in your repository. It uses YAML front
matter for runtime configuration and a Markdown body as the agent prompt template.

**Minimal `WORKFLOW.md`:**

```markdown
---
tracker:
  kind: linear
  project_slug: "your-project-slug"
workspace:
  root: ~/code/workspaces
hooks:
  after_create: |
    git clone git@github.com:your-org/your-repo.git .
agent:
  max_concurrent_agents: 10
  max_turns: 20
codex:
  command: codex app-server
---

You are working on a Linear issue {{ issue.identifier }}.

Title: {{ issue.title }}

{{ issue.description }}
```

**Key configuration fields:**

| Field | Description | Default |
|---|---|---|
| `tracker.kind` | Issue tracker type (`linear`) | — |
| `tracker.project_slug` | Linear project slug (from project URL) | — |
| `tracker.api_key` | Linear API key (`$LINEAR_API_KEY` reads from env) | `$LINEAR_API_KEY` |
| `workspace.root` | Directory where per-issue workspaces are created | — |
| `hooks.after_create` | Shell script run after workspace creation | — |
| `agent.max_concurrent_agents` | Maximum parallel agent sessions | `10` |
| `agent.max_turns` | Maximum agent turns per session | `20` |
| `codex.command` | Command to launch the coding agent | — |
| `codex.approval_policy` | Agent sandboxing/approval policy | `reject` (strict) |
| `server.port` | Enable web dashboard on this port | disabled |

See [elixir/README.md](elixir/README.md) for the full configuration reference.

## Architecture

Symphony is composed of six layers:

| Layer | Responsibility |
|---|---|
| **Policy** | `WORKFLOW.md` prompt body and team-specific ticket handling rules |
| **Configuration** | Parses front matter into typed runtime settings with defaults |
| **Coordination** | Polling loop, concurrency limits, retries, reconciliation |
| **Execution** | Per-issue workspace lifecycle and coding-agent subprocess management |
| **Integration** | Linear API adapter and issue normalization |
| **Observability** | Structured logs and optional live dashboard |

The specification in [`SPEC.md`](SPEC.md) is language-agnostic and defines the required behavior
for each layer. The Elixir implementation in `elixir/` is the current reference.

## Contributing

Contributions are welcome. The best place to start is the specification:

- [`SPEC.md`](SPEC.md) — language-agnostic service specification (authoritative)
- [`elixir/README.md`](elixir/README.md) — Elixir implementation setup and testing

To run tests for the Elixir implementation:

```bash
cd elixir
make all
```

---

## License

This project is licensed under the [Apache License 2.0](LICENSE).
