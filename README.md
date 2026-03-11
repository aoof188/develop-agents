# OpenClaw 4-Agent Multi-Agent Team V1

This repository is a minimal, runnable scaffold for a deterministic 4-agent software delivery workflow.
It is designed for requirement intake, bounded implementation planning, mock coding execution, test execution, review gating, and draft PR generation.

The system is intentionally opinionated:

- OpenClaw is only the ingress and approval entry point.
- LangGraph owns workflow orchestration.
- The runner is isolated and allowlist-based.
- SQLite is the default persistence backend, with Postgres supported by URL swap.
- GitHub delivery is mocked as a Draft PR payload builder, not a live API integration.

## Project Positioning

This is not a chat demo.
It is a deterministic engineering workflow skeleton that takes a feature request or bug report and produces structured artifacts plus a mock draft PR payload.

## Architecture

```text
                +---------------------+
                |     OpenClaw        |
                | ingress / approval  |
                +----------+----------+
                           |
                           v
                  +--------+--------+
                  |   FastAPI API   |
                  | /runs /webhook  |
                  +--------+--------+
                           |
                           v
                +----------+-----------+
                |   LangGraph Engine    |
                | deterministic graph   |
                +----+----+----+--------+
                     |    |    |
                     |    |    +------------------+
                     |    |                       |
                     v    v                       v
                Planner  Coder  --->  Tester  ---> Reviewer
                     |               runner         verdict
                     +-------------------------------+
                                     |
                                     v
                          +----------+-----------+
                          | PRPayloadBuilder     |
                          | Draft PR JSON + md   |
                          +----------+-----------+
                                     |
                    +----------------+----------------+
                    |                                 |
                    v                                 v
              SQLite / Postgres                 Artifact Store
              workflow state                    story / report / pr
```

## Workflow Types

### `feature-dev`

```text
input
-> planner
-> approval_gate
-> coder
-> tester
-> reviewer
-> generate_pr_payload
-> done
```

Behavior:

- approval is required by default
- if not approved yet, the run pauses and waits for `POST /runs/{run_id}/resume`
- reviewer `revise` loops through coder -> tester -> reviewer
- max retry count is configurable and defaults to `2`
- after retry limit, the run enters `human_escalation`

### `bug-fix`

```text
input
-> planner
-> coder
-> tester
-> reviewer
-> generate_pr_payload
-> done
```

Behavior:

- approval is configurable and disabled by default
- reviewer `revise` and `escalate` behave the same as in `feature-dev`

## Repository Layout

```text
repo/
  README.md
  Makefile
  pyproject.toml
  .env.example
  config/
    app.yaml
    agents.yaml
  prompts/
    planner.md
    coder.md
    tester.md
    reviewer.md
  src/
    app/
      main.py
      api/
      core/
      db/
      graph/
      services/
      integrations/
      examples/
  scripts/
  tests/
```

## Key Modules

- `src/app/main.py`: FastAPI app factory and dependency wiring.
- `src/app/graph/workflow.py`: LangGraph compilation and deterministic routing.
- `src/app/graph/nodes/*.py`: Planner, coder, tester, reviewer node logic.
- `src/app/services/runner.py`: allowlist-based runner abstraction.
- `src/app/services/pr_payload.py`: draft GitHub PR payload assembly.
- `src/app/integrations/openclaw.py`: webhook and approval adapters.
- `src/app/db/repositories.py`: persisted workflow state access.

## Configuration

### `config/app.yaml`

- `app_name`: service name shown in API responses
- `env`: environment label
- `database_url`: SQLite or Postgres URL
- `log_level`: root logger level
- `runner_timeout_seconds`: per-command timeout
- `artifact_dir`: directory for JSON artifacts and markdown outputs
- `max_retries`: maximum automated review retry cycles

### `config/agents.yaml`

- `planner.enabled`
- `coder.enabled`
- `tester.enabled`
- `reviewer.enabled`
- `workflow.feature_dev.approval_required`
- `workflow.bug_fix.approval_required`
- `runner.allowlist`

## Environment Variables

Values in `.env.example` can override config at runtime:

- `APP_CONFIG_PATH`
- `AGENTS_CONFIG_PATH`
- `APP_NAME`
- `ENV`
- `DATABASE_URL`
- `LOG_LEVEL`
- `RUNNER_TIMEOUT_SECONDS`
- `ARTIFACT_DIR`
- `MAX_RETRIES`

## Installation

Preferred path with `uv`:

```bash
uv sync --extra dev
```

Fallback with `pip`:

```bash
python3 -m pip install -e ".[dev]"
```

## Local Startup

```bash
export PYTHONPATH=src
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Or use the helper script:

```bash
bash scripts/run_dev.sh
```

## API Endpoints

### `POST /runs`

Creates and executes a workflow run.

Example:

```bash
curl -X POST http://127.0.0.1:8000/runs \
  -H "Content-Type: application/json" \
  --data @src/app/examples/feature_request.json
```

### `GET /runs/{run_id}`

Returns the persisted workflow state.

### `GET /runs/{run_id}/timeline`

Returns the ordered audit event timeline for a run.

Supported query params:

- `correlation_id`
- `chain_root_event_id`
- `offset`
- `limit`

Example:

```bash
curl "http://127.0.0.1:8000/runs/<run_id>/timeline?correlation_id=reviewer:attempt:1&offset=0&limit=20"
```

### `GET /runs/{run_id}/chains`

Returns the audit timeline grouped into event chains for easier visualization and replay.
Each chain now includes both a flat `events[]` list and a nested `tree` structure rooted at the chain root event.

Supported query params:

- `correlation_id`
- `chain_root_event_id`

Example:

```bash
curl "http://127.0.0.1:8000/runs/<run_id>/chains"
```

### `GET /runs/{run_id}/audit-export`

Returns a single export payload containing:

- full run snapshot
- full timeline
- grouped chains with nested tree structure

Example:

```bash
curl "http://127.0.0.1:8000/runs/<run_id>/audit-export"
```

### `GET /runs/{run_id}/reviews`

Returns persisted reviewer audit records for a run.

Supported query params:

- `source_event_id`
- `chain_root_event_id`

Example:

```bash
curl "http://127.0.0.1:8000/runs/<run_id>/reviews?chain_root_event_id=42"
```

### `GET /runs/{run_id}/approvals`

Returns persisted approval audit records for a run.

Supported query params:

- `source_event_id`
- `chain_root_event_id`

Example:

```bash
curl "http://127.0.0.1:8000/runs/<run_id>/approvals?chain_root_event_id=7"
```

### `POST /runs/{run_id}/resume`

Resumes a paused approval gate.

Example:

```bash
curl -X POST http://127.0.0.1:8000/runs/<run_id>/resume \
  -H "Content-Type: application/json" \
  -d '{"approved": true, "approver": "team-lead", "comment": "Approved"}'
```

### `POST /webhook/openclaw`

Accepts a mocked OpenClaw webhook payload and converts it into an internal run request.

### `GET /health`

Basic health endpoint for service and configuration visibility.

## Structured Artifacts

The workflow writes artifacts to `artifact_dir/<run_id>/`.

Generated files:

- `story.json`
- `acceptance_criteria.json`
- `patch_manifest.json`
- `test_report.json`
- `review_verdict.json`
- `pr_payload.json`
- `draft_pr.md`

In addition to artifacts, the API now returns structured audit data:

- `event_timeline[]`: append-only event log with parent/chain metadata
- `review_history[]`: persisted reviewer audit records with `source_event_id` and `chain_root_event_id`
- `approval_history[]`: persisted approval audit records with `source_event_id` and `chain_root_event_id`
- `/runs/{run_id}/chains`: grouped event chains with nested tree structure
- `/runs/{run_id}/audit-export`: unified export for snapshot + timeline + chain graph
- `/runs/{run_id}/reviews`: review audit query endpoint
- `/runs/{run_id}/approvals`: approval audit query endpoint

### Example `story.json`

```json
{
  "story_id": "feature-dev-1234abcd",
  "title": "Add draft PR payload generation endpoint",
  "scope": [
    "Implement a bounded change for: Add draft PR payload generation endpoint",
    "Address the request in repository: acme/platform-service",
    "Preserve deterministic workflow execution and structured artifacts"
  ],
  "out_of_scope": [
    "Production deployment",
    "Unbounded refactors outside the requested scope",
    "Manual post-merge release coordination"
  ],
  "assumptions": [
    "The repository can be changed through a future real code-generation adapter",
    "The runner remains restricted to allowlisted local commands",
    "External adapters stay mocked in V1"
  ],
  "risks": [
    "Mock code generation does not yet produce real repository diffs"
  ]
}
```

### Example `review_verdict.json`

```json
{
  "story_id": "feature-dev-1234abcd",
  "verdict": "pass",
  "blocking_issues": [],
  "suggestions": [],
  "summary": "Automated reviewer accepted the change package."
}
```

## Testing

Run all tests:

```bash
bash scripts/run_tests.sh
```

Or:

```bash
python3 -m pytest -q
```

Included coverage areas:

- schema validation
- feature-dev happy path
- bug-fix happy path
- reviewer revise retry logic
- reviewer escalate to human escalation
- runner allowlist restrictions
- API health, create, get, pause, and resume flows

## Runner Design

The V1 runner intentionally keeps a narrow execution model:

- allowlist-based executable filtering
- no shell interpolation
- timeout enforcement
- structured `RunnerResult`

This gives a clean seam for replacing local execution with a stronger isolated runner later.

## OpenClaw Integration Boundary

`src/app/integrations/openclaw.py` is explicit about boundaries:

- OpenClaw converts incoming messages to internal workflow input
- OpenClaw converts approval callbacks to resume requests
- OpenClaw does not own orchestration, retries, or persisted workflow state

## GitHub PR Integration Boundary

The project does not call the GitHub API in V1.
Instead, `PRPayloadBuilder` emits a structured draft payload containing:

- PR title
- markdown body
- risk level
- checklist
- reviewer summary
- test summary
- base and head branch

This keeps the delivery contract stable while deferring token management and live PR creation.

## Extension Points

Safe future expansion points already exist:

- replace mock coder logic with a real code generation adapter
- replace reviewer heuristics with a model-backed reviewer
- add checkpointer-backed pause/resume beyond approval-only resume
- add real GitHub client implementation behind the PR payload builder
- add dynamic sub-agents for security, architecture, or migration review
- switch `database_url` from SQLite to Postgres without changing repository code

## Known V1 Simplifications

- coder node emits a mock patch manifest instead of modifying a repository
- tester runs deterministic mock commands rather than project-specific CI jobs
- reviewer uses deterministic rules plus override hooks for tests
- approval resume is implemented through API persistence rather than a live message bus

These are deliberate simplifications to keep workflow, state, schemas, runner, and tests intact.
