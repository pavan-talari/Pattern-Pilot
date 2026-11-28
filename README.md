# Pattern Pilot

**An independent AI reviewer for AI-written code.**

When an AI coding agent writes code, something still has to decide whether that code is acceptable. Asking the same model to grade its own work tends to produce approval, and a linter only catches syntax. Pattern Pilot puts a second, independent model in the loop and has it review each change against the target project's own rules, decisions and task context.

It runs as an [MCP](https://modelcontextprotocol.io) server, so the coding agent submits its own work for review, reads the findings, fixes them and resubmits until the change passes or a human is asked to step in.

## How it works

```mermaid
flowchart TD
    A[Coding agent finishes a change] --> B[submit_for_review]
    B --> C{Deterministic checks<br/>ruff, mypy, pytest}
    C -- fail --> A
    C -- pass --> D[Build context bundle<br/>diff, imports, governance, task and decision docs]
    D --> E[Independent reviewer model<br/>structured JSON findings]
    E --> F{Verdict}
    F -- blocking --> A
    F -- pass / pass with advisories --> G[Done, logged]
    F -- rounds exhausted --> H[Escalate to a human]
```

1. **Deterministic checks run first.** Lint, type check and tests must pass before any model is called. A failure here is returned immediately and does not count as a review round.
2. **Context is scoped to the change.** The bundle contains the changed files and their diff, definitions pulled from first-level Python imports, the project's governance files, and the task and decision documents for the work.
3. **A different model reviews it.** The reviewer returns findings against an enforced JSON schema, each with a tier, severity, category, file and line. The verdict is derived from those findings in code; the model's own stated verdict is treated as a hint.
4. **The coding agent fixes and resubmits.** Pattern Pilot never edits the target project. It returns findings; the agent applies them.
5. **The loop is bounded.** After a configurable number of rounds (default 3) with blocking findings still open, the run escalates to a human. From round 3, a medium or low severity finding that repeats an earlier one is downgraded to non-blocking, so the reviewer cannot hold a change on the same minor point indefinitely. High severity findings are never downgraded.

### Finding tiers

| Tier | Meaning | Effect on the loop |
|---|---|---|
| `blocking` | Must be fixed | Blocks until resolved |
| `recommended_autofix` | Low-risk, local fix | Blocks until the agent applies it |
| `recommended_review` | Needs a human decision | Surfaced, does not block |
| `advisory` | Long-term note | Logged only |

### Verdicts

`pass` · `pass_with_advisories` · `blocking` · `requires_human_review`

## Design principles

- **The reviewer is independent of the writer.** A different model, with its own prompt and no stake in the code.
- **Governance belongs to the project.** Each project declares which files hold its rules. Pattern Pilot reads them, hashes them and records the snapshot with every run.
- **Read-only on the target.** Pattern Pilot owns review state (runs, rounds, findings, metrics). The target project owns its code, tasks and rules.
- **Cheap checks before expensive ones.** No model call is spent on code that does not lint or type-check.
- **Every run is reproducible.** Governance hashes, prompt version and a content hash of the reviewed files are stored with each run, alongside an append-only event log.

## Architecture

| Component | Runs on | Role |
|---|---|---|
| MCP server (`pattern_pilot/mcp_server.py`) | Host | Entry point for the coding agent; runs checks and reviews |
| Control plane API (FastAPI, port 8100) | Docker | Project onboarding, review history, metrics, advisories |
| PostgreSQL 16 (port 5437) | Docker | Runs, rounds, findings, advisories, event log |
| Dashboard (`/dashboard`) | Served by the API | Review history and metrics |

Reviews run in the background: `submit_for_review` returns a run ID within a few seconds and the agent polls `get_review_status`. This avoids MCP transport timeouts on large changes.

### MCP tools

| Tool | Purpose |
|---|---|
| `submit_for_review` | Submit changed files (or a git diff) for review; returns a run ID |
| `get_review_status` | Poll a run; returns the verdict and findings when complete |
| `list_runs` | Run history for a task, useful for recovering context |
| `cancel_review` | Force-cancel a stuck run |
| `list_projects` | List onboarded projects |
| `get_advisories` | Recent advisories for a project |

### Review profiles

| Profile | Context sent to the reviewer |
|---|---|
| `quick` | Diff hunks and nearby code only |
| `standard` | Diff, selected snippets, governance and import context (default) |
| `deep` | Full changed files, diff, governance and import context |

## Quick start

Requires Docker, Python 3.11+ and an API key for the reviewer model.

```bash
git clone https://github.com/pavan-talari/Pattern-Pilot.git
cd Pattern-Pilot
cp .env.example .env        # then set OPENAI_API_KEY and PP_PROJECTS_ROOT
```

`PP_PROJECTS_ROOT` is the host directory that holds the projects you want reviewed. Docker mounts it read-only at `/projects` so the API can scan your repositories. Start the stack:

```bash
docker compose up -d
```

The API container applies database migrations on start. Check it is up:

```bash
curl http://localhost:8100/health
```

Install the package on the host, where the MCP server runs:

```bash
pip install -e ".[dev]"
```

### Onboard a project

```bash
curl -X POST http://localhost:8100/projects \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-project",
    "repo_path": "/projects/my-project",
    "governance_paths": ["CLAUDE.md", "docs/architecture.md"]
  }'
```

`governance_paths` are the files in the target repository that define its rules. Onboarding also scans the repository for languages, frameworks and tooling.

### Connect the MCP server

Add Pattern Pilot to your MCP client configuration (Claude Desktop shown):

```json
{
  "mcpServers": {
    "pattern-pilot": {
      "command": "python",
      "args": ["-m", "pattern_pilot.mcp_server"],
      "env": {
        "PP_PATH_MAPPINGS": "/projects=/absolute/path/to/your/projects"
      }
    }
  }
}
```

`PP_PATH_MAPPINGS` translates the container path stored at onboarding into the host path, because the MCP server runs on the host. Use the Python interpreter where you installed the package.

Then ask the coding agent to submit its work:

> Submit the files you changed to Pattern Pilot for review on `my-project`, task `TASK-101`, and fix any blocking findings.

### Task and decision context

If the target project keeps task and decision notes as markdown, Pattern Pilot resolves them from stable IDs so the reviewer knows what the change is meant to do:

```
docs/tasks/TASK-101.md        objective, acceptance criteria, waived findings
docs/decisions/DEC-12.md      decision summary, known exceptions
```

The same fields can be passed directly to `submit_for_review` instead.

## Configuration

Set in `.env` (see `.env.example` for the full list).

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | none | Key for the default reviewer |
| `OPENAI_MODEL` | `gpt-5.4` | Reviewer model |
| `OPENAI_REASONING_EFFORT` | `medium` | Reviewer reasoning effort |
| `ANTHROPIC_API_KEY` | none | Enables an Anthropic reviewer |
| `PP_MAX_ROUNDS` | `3` | Review rounds before escalation |
| `PP_DEFAULT_REVIEW_PROFILE` | `standard` | `quick`, `standard` or `deep` |
| `PP_PROJECTS_ROOT` | none (required) | Host directory mounted at `/projects` in the API container |
| `PP_PATH_MAPPINGS` | empty | `container_path=host_path` pairs |
| `PP_TIMEZONE` | system local | IANA timezone for timestamps |
| `DATABASE_URL` | local Postgres on 5437 | Pattern Pilot's own database |

The reviewer provider and model can also be set per project with `PATCH /projects/{id}/model`. OpenAI (Responses API) and Anthropic (Messages API) reviewers are implemented.

Interactive API documentation is served at `http://localhost:8100/docs`.

## Development

```bash
pip install -e ".[dev]"
pytest
ruff check .
mypy .
```

## Status and limitations

Pattern Pilot is a working v1 built for single-developer, local use.

- Deterministic checks and import-following cover Python. Changes in other languages skip those steps and go straight to model review.
- The only connector reads a local filesystem. There is no CI integration yet.
- The API has no authentication and is intended to run on localhost.
- It does not plan work, pick tasks or edit code. It reviews.

## How it was built

Pattern Pilot was built with AI coding agents under human direction, and its own changes were reviewed through the loop it implements.

## License

[MIT](./LICENSE)
