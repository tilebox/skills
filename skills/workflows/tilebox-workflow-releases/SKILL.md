---
name: tilebox-workflow-releases
description: "Initializes local Tilebox workflow projects, discovers and adapts owned/shared templates, links checkouts to remote workflows, builds/publishes/deploys releases, starts dynamic runners, and manages cluster environments. Use for workflow init --template, cloned or unlinked projects, tilebox.workflow.toml, release artifacts, deployment targets, dynamic runners, or workflow variables/secrets, cluster overrides, and automatic runtime reloads."
license: MIT
compatibility: Requires the tilebox CLI and uv for scaffold dependency sync, release validation, and runners. Plain local init needs no API key; remote operations require Tilebox authentication.
metadata:
  author: tilebox
---

# Releasing And Deploying Tilebox Workflows

Use this skill to initialize workflow projects, package immutable releases, deploy releases to clusters, run dynamic runners, and manage cluster environment variables. Use `tilebox-workflow-authoring` for task code and `tilebox-workflow-jobs` for job submission and debugging.

For workflow environment variables, provider tokens/API keys, cluster inheritance/overrides, secret rotation, or stale runtime values, read [reference/environments.md](reference/environments.md). Value-only environment changes need no release rebuild or runner restart.

Inspect exact command flags and JSON schemas with `tilebox agent-context workflow --output-schema` (and `runner start`), and look up conceptual guides via `tilebox docs search "<query>"` or `https://tilebox.com/docs/workflows/llms.txt`.

## Standard Release Loop

1. Inspect project and link state (or run `workflow init` / `workflow init --template` for a new project). Resolve an unlinked clone before publishing.
2. Edit workflow code, ensuring changed files match `[build].include` and large artifacts/weights are excluded (see `tilebox-workflow-authoring` → `reference/dependencies.md`).
3. Optional local check: `tilebox workflow build-release --json` (validates archive, extracts runtime, runs task discovery; set `TILEBOX_DEBUG=1` for CLI diagnostics).
4. Publish: `tilebox workflow publish-release --json`.
5. Deploy: `tilebox workflow deploy-release --release "$RELEASE_ID" --target dev --json` (for quick first results with no target configured, omit `--cluster` and `--target` to deploy to the default cluster; never infer a production target).
6. If the user requested an actual artifact, submit a scoped job (`--workflow .`) via `tilebox-workflow-jobs`; deployment alone produces no output.
7. If no runner is active and local execution is appropriate, run `tilebox runner start` on the same cluster.

Always submit workflow-project jobs with `--workflow .` or an exact remote reference, including local `tilebox runner start` runs. Unscoped submission is only for an explicitly requested direct Python runner (`tilebox-workflow-jobs`).

## Choose A Reusable Workflow Identity

A workflow is a reusable program; a job is one run of it. Name the workflow and its standalone directory for behavior true across every valid job. Exclude concrete values (locations, AOIs, dates, durations, events, scene counts) and configurable job options (`seasonal`, `monthly`, `sentinel-2`, `ndvi`, `gif` when selectable by input). Apply the reuse test: **could another valid submission change this word without changing workflow code?** If yes, omit it from the workflow name and slug and pass it as a root-task input instead.

## Initialize A Project

Run `tilebox workflow init` before writing `pyproject.toml`, `tilebox.workflow.toml`, or `runner.py` (never hand-scaffold):

```bash
tilebox workflow init --name "RGB Timelapse" --json
tilebox workflow init ./rgb-timelapse --name "RGB Timelapse" --json
```

Plain init is local (needs `uv`, needs no API key), syncs dependencies, and records `intent: "new"` in `.tilebox/workflows.json`. First publication creates and links the remote workflow. Reuse an existing `tilebox.workflow.toml`; if an unrelated repo occupies the root, initialize standalone workflows in a capability-named subdirectory.

### Local Vs. Remote Identity

| Identity | Meaning |
| --- | --- |
| `[workflow].slug` (`tilebox.workflow.toml`) | Portable, non-unique project slug committed with code. Not a remote destination. |
| Remote workflow `reference` | API-returned address (shared references include a namespace like `tilebox:burn-scar-mapping`). Never reconstruct from the project slug. |
| Remote workflow `id` | Immutable UUID that scopes task execution across releases. |
| `.tilebox/workflows.json` | Ignored checkout-local state (`intent: "new"`, saved `organizationSlug`/`workflowReference`, or absent = unlinked). Let CLI commands manage it; never commit or copy a colleague's link file. |

## Adapt An Owned Or Shared Template

When asked to adapt an existing workflow, search both owned and shared catalogs (paging `next_cursor`) before coding from scratch:

```bash
tilebox workflow list --limit 100 --json
tilebox workflow list --shared --limit 100 --json
tilebox workflow get <source-reference> --json
tilebox workflow init ./my-copy --template <exact-source-reference> --name "My Copy" --json
```

Template init copies the latest published release into an independent local project with `intent: "new"` (never links to or modifies the source, and does not copy deployment targets or upgrade dependencies). Review copied source and build rules before running `uv sync`, then refresh Tilebox packages (`tilebox-workflow-authoring` → `reference/dependencies.md`). Keep copied task `identifier()` values unchanged — workflow scope isolates the copy.

## Link A Cloned Or Unlinked Project

A Git clone lacks the ignored `.tilebox/workflows.json`. Before publishing an unlinked checkout:

1. Check active account (`tilebox whoami --json`) and list owned workflows with pagination.
2. Match candidates by project slug, name, description, and release task metadata (treat matches as candidates, not proof).
3. If the destination is not explicit, present plausible matches and ask whether to link an existing workflow or create an independent one — never silently create duplicates or rewrite `[workflow].slug`.
4. Link an existing owned workflow with `tilebox workflow link <owned-reference> --json` (add `--replace` only when deliberately changing an existing saved link). To create an independent workflow for an existing checkout, run `tilebox workflow create ... --json` (confirm remote write first) and then `tilebox workflow link "$REF" --json`.

## `tilebox.workflow.toml` Shape

```toml
[workflow]
slug = "scene-qa"
name = "Scene QA"
root = "."
runner = "scene_qa.runner:runner"

[build]
include = ["pyproject.toml", "uv.lock", "src/**"]
exclude = [".venv/**", "**/__pycache__/**", "models/**", "data/**", "**/*.ckpt", "**/*.pt", "**/*.onnx"]
use_gitignore = true

[targets.dev]
clusters = ["dev-cluster"]
```

- Unknown TOML keys fail loading. Set exactly one of `runner = "module:object"` or `command = [...]`.
- Builds always exclude `.git`, `.tilebox`, `.venv`, and `.tilebox-artifact`; still explicitly exclude secrets, datasets, and ML weights (see `tilebox-workflow-authoring` → `reference/dependencies.md` for lazy model caching and platform-specific PyTorch wheels).
- For `runner = "module:object"`, expose `runner` without starting it at import time:

```python
from tilebox.workflows import Cache, Runner
from scene_qa.tasks import SceneQA, SomeSubtask

runner = Runner(tasks=[SceneQA, SomeSubtask], cache=Cache("workflow-cache"))
```

## Publish, Deploy, Undeploy, And Fix Failed Jobs

```bash
RELEASE_ID=$(tilebox workflow publish-release --json | jq -er '.id')
tilebox workflow deploy-release --release "$RELEASE_ID" --target dev --json
# Or target default cluster / explicit clusters (cannot combine --target and --cluster):
tilebox workflow deploy-release --release "$RELEASE_ID" --json
tilebox workflow deploy-release --workflow "$REF" --release "$RELEASE_ID" --cluster a,b --json
tilebox workflow undeploy-release --target dev --json
```

- Publishing builds and validates first (requires `uv` on `PATH`), creates the remote workflow on first publish when `intent: "new"`, and is idempotent for identical artifact digests.
- Prefer an explicit `--release <uuid>` for production-like targets; use `--latest` only when appropriate for dev.
- **Fixing failed jobs:** Keep the task identifier name and major version compatible (bump minor if needed), publish and deploy to the **same workflow UUID and cluster**, then run `tilebox job retry <job-id> --json` so completed upstream tasks do not rerun.

## Dynamic Runners (`tilebox runner start`) And Containers

```bash
tilebox runner start --cluster dev-cluster -n 4 --log-level debug
tilebox runner start --cluster dev-cluster -n 4 --runtime-process-mode shared
tilebox runner start --cluster dev-cluster --stop-when-idling   # drain queue and exit (CI / batch / K8s Jobs)
tilebox runner start --log-level debug   # default cluster
```

- Dynamic runners require `uv` on `PATH`, poll cluster deployments and resolved managed variables roughly every 10 seconds, extract artifacts, validate task discovery, and log to stderr (no `--json`). Managed runners bind unbound release task identifiers to each deployment's workflow UUID. First interrupt stops claiming new work and drains running tasks; second interrupt exits immediately.
- **Process modes:** `-n <count>` defaults to `--runtime-process-mode isolated` (one Python process per concurrent slot); `--runtime-process-mode shared` runs threads/event loops in one process (ensure any custom `RunnerContext` is thread-safe).
- **Container image:** Use the official multi-arch image `ghcr.io/tilebox/runner` (ships `tilebox`, `uv`, Python 3.12–3.14, GDAL, PROJ, GEOS, HDF5, NetCDF; defaults to `tilebox runner start` with `TILEBOX_API_KEY` and optional `TILEBOX_CLUSTER`; omits NVIDIA CUDA toolkit, so build CUDA workers from a CUDA base image).
- **External OTLP / Axiom export:** If configuring `configure_otel_{logging,tracing}[_axiom]` at module level in `runner.py`, guard it behind `os.environ.get("AXIOM_API_KEY")` / `OTEL_*` so local `build-release` succeeds without deployment secrets.
