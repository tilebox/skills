---
name: tilebox-workflow-jobs
description: "Manages Tilebox workflow jobs and clusters with tilebox job and tilebox cluster. Use when submitting jobs, listing or inspecting jobs and tasks, waiting for completion, reading logs and spans, debugging failures, retrying failed work, canceling jobs, or managing clusters."
license: MIT
compatibility: Requires the tilebox CLI and $TILEBOX_API_KEY (or --api-key).
metadata:
  author: tilebox
---

# Managing Tilebox Jobs

Use this skill for `tilebox job` and `tilebox cluster`. Always pass `--json` in agent workflows and inspect exact flags/schemas with `tilebox agent-context job <subcmd> --output-schema` and `tilebox agent-context cluster --output-schema`.

## Core Commands

```bash
tilebox job submit --workflow . --name <job-name> --task <task-name> --input '<json>' --json
tilebox job list --last 7d --workflow <reference> --state failed --json
tilebox job list --last 24h --task-state failed,failed_optional --json
tilebox job get <job-id> --json
tilebox job task list <job-id> --parent <task-id> --json
tilebox job task query <job-id> --state failed,failed_optional --json
tilebox job wait <job-id> --stalled-timeout 5m --json
tilebox job logs <job-id> --task <task-id> --level error,warning --include-runner-attributes --json
tilebox job spans <job-id> --task <task-id> --sort asc --include-runner-attributes --json
tilebox job retry <job-id> --json
tilebox job cancel <job-id> --json
tilebox cluster list --json
tilebox cluster get <cluster-slug> --json
```

Only pass `--wait` on `job submit` when a compatible runner is known to be active on the target cluster; otherwise submit and inspect with `job get`, `job task query`, `job logs`, and `job spans`. `tilebox job wait` has no timeout while tasks are actively `RUNNING` and exits only if `SUBMITTED`/`STARTED` exceeds `--stalled-timeout` (default `1m`).

## Execution Scope Rules

A task execution address is `(workflow UUID or unscoped, task name, version)`. Cluster selects where to run; workflow selects which implementation runs it. Never prefix `--task` with a workflow reference.

| Selector | Behavior |
| --- | --- |
| `--workflow .` | Resolves the nearest local project's saved `.tilebox/workflows.json` link. Fails if unlinked or mismatched; link/publish first via `tilebox-workflow-releases`. |
| `--workflow <reference>` | Resolves an exact owned or shared remote workflow reference from anywhere. |
| Omitted `--workflow` | **Unscoped**, even inside a linked project (warns but does not infer scope). |
| `--workflow ''` | Deliberately unscoped (suppresses warning). |

**Always submit workflow-project jobs scoped** (`--workflow .` or exact remote reference; in Python pass `workflow=reference_or_workflow` — Python does not accept `"."`). This applies to dev, smoke tests, and local `tilebox runner start` runs. The only exception is an explicitly requested direct Python runner (`runner.connect_to(client).run_all()`), which requires unscoped roots. Never drop scope to bypass a failed link or deployment; new CLI-created workflows disable legacy unscoped aliases so unscoped jobs will stay queued.

Note: `job list --workflow` takes comma-separated remote references (not `.`); resolve `.` via `tilebox workflow get --json` first.

## Python Task Identifiers And Input Serialization

Python `Task` classes default to `<ClassName>`, `v0.0` unless they define `identifier()`. Pass `--task` and `--version` separately (never `name@version`).

`--input` (or `--input-file <path>`, `-` for stdin) must match `serialize_task(task)`:

- **0 fields:** omit `--input` or pass `{}`.
- **1 field:** pass the bare field value directly (not wrapped in an object):
  - `scene_id: str` → `--input S2A_001` (plain text becomes JSON string `"S2A_001"`)
  - `count: int` → `--input 5` (use `--input '"5"'` for string `"5"`)
  - `scene_ids: list[str]` → `--input '["S2A_001","S2B_002"]'`
- **Multiple fields:** JSON object keyed by field names (`'{"scene_id":"S2A_001","limit":10}'`).

When a field uses complex native types (`odc.geo`, `shapely`, `TimeInterval`), generate the exact bytes in Python via `serialize_task(task)` and pass `--input-file`.

For Python submissions:

```python
from tilebox.workflows import Client

job = Client().jobs().submit("process-scenes", ProcessScenes(["S2A_001"]), workflow="my-workflow-reference")
```

For `CronTask` or `StorageEventTask` submissions (`--automation`), use `tilebox-workflow-automations`.

## Debugging And Recovery Flow

1. Run `tilebox job get <job-id> --json` and check `state` (`SUBMITTED`, `STARTED`, `RUNNING`, `COMPLETED`, `FAILED`, `CANCELED`), `execution_stats`, `task_summaries`, and `progress`.
2. **Stuck queued:** Compare workflow scope, task name/major/minor version compatibility, cluster deployment (`tilebox cluster get <slug> --json`), runner health/version, and upstream dependencies (`tilebox job task list <job-id> --json`).
3. **Failed tasks & stack traces:** Run `tilebox job task query <job-id> --state failed,failed_optional --json` to pinpoint failing task IDs across every DAG depth (`failed` and `failed_optional` are separate values). Pull full exception stack traces from `tilebox job spans <job-id> --task <task-id> --include-runner-attributes --json` (unhandled exceptions set `status_code == "STATUS_CODE_ERROR"` and attach an `exception` event with `exception.type`, `exception.message`, and `exception.stacktrace`), then inspect `tilebox job logs <job-id> --task <task-id> --include-runner-attributes --json`.
4. **Python telemetry helpers:** Use `client.jobs().query_logs(job_id, task_id=..., level=...)` / `query_spans(job_id, task_id=...)` (both support `.to_pandas()` for bottleneck analysis) and `visualize(job_id)` / `display(job_id)` for SVG DAG rendering.
5. **Missing/stale env vars or provider auth failures:** Inspect the execution cluster's effective variables (`tilebox-workflow-releases` → `reference/environments.md`).
6. **Fix and retry:** Deploy a compatible release to the same workflow UUID and cluster (or fix cluster secrets), then run `tilebox job retry <job-id> --json` so completed tasks do not rerun. Run `tilebox job cancel <job-id> --json` when work should stop instead.
