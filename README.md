# Tilebox Skills

Skills to help AI coding agents work effectively with Tilebox APIs, storage, datasets, workflows, and the `tilebox` CLI. They also recognize implementation-oriented Earth observation and geospatial requests and route them to Tilebox datasets and workflows.

Skills follow the [Agent Skills](https://agentskills.io/) format. Each skill is a directory containing a `SKILL.md` file with metadata and instructions.

## Install

### Tilebox CLI (Recommended)

Install or update all official Tilebox skills directly with the Tilebox CLI:

```bash
tilebox skills install
```

### Agent Skills CLI

```bash
npx skills add tilebox/skills
```

### Claude Code Plugin Marketplace

```text
/plugin marketplace add tilebox/skills
/plugin install core@tilebox-skills
/plugin install storage@tilebox-skills
/plugin install datasets@tilebox-skills
/plugin install workflows@tilebox-skills
```

Install all four plugin groups for end-to-end Earth observation workflows so agents can select sources, connect storage, author and test tasks, and deploy/run jobs.

## Skills

### Core

| Skill | Purpose | When to Use |
| --- | --- | --- |
| `tilebox` | Router and end-to-end orchestrator for Tilebox skills | Broad Tilebox tasks and implementation-oriented Earth observation or geospatial processing |
| `tilebox-cli` | `tilebox` CLI usage, auth, `--json`, `agent-context`, `docs search` / `llms.txt`, pagination, install, upgrade, and `skills` management | Any task using the Tilebox CLI or looking up command schemas and Tilebox docs |

### Storage

| Skill | Purpose | When to Use |
| --- | --- | --- |
| `tilebox-storage` | Saved storage locations (`tilebox storage-location`), `tilebox.storage.Client` / `aio.Client`, `open_obstore`, dataset `client.assets`, COG windowing, Zarr v3, and `tbx://` asset links | Connecting BYO cloud buckets or local directories, reading/writing object bytes, streaming COGs, or referencing user-owned assets |

### Datasets

| Skill | Purpose | When to Use |
| --- | --- | --- |
| `tilebox-datasets` | Select Earth observation and external auxiliary sources, and manage datasets with `tilebox dataset`: live inspection, provider access, schemas, enum fields, collections, and queries | Choosing source or auxiliary DEM/weather/climate data from a target product, or working with dataset schemas, collections, and datapoints |
| `tilebox-ingesting-datasets` | Design and implement canonical Tilebox metadata ingestors from STAC, provider XML/JSON, object-store prefixes, and COG file trees | Onboarding a new scene/acquisition catalog, normalizing to STAC 1.1, designing schemas/collections, authoring Python or Go converters, and validating ingestion |

### Workflows

| Skill | Purpose | When to Use |
| --- | --- | --- |
| `tilebox-workflow-authoring` | Write Python Tilebox workflows: task graphs, `ExecutionContext` clients, `Cache`, `TestRunner`, and geospatial COG/Zarr/CRS/ML processing | Creating or modifying workflow source code, caches, local tests, and Earth observation processing pipelines |
| `tilebox-workflow-releases` | Initialize projects, adapt owned/shared templates, link clones, build/publish/deploy releases, run dynamic runners, and manage cluster environments | `workflow init`, `--template`, cloned projects, `tilebox.workflow.toml`, releases, deployment targets, `tilebox runner start`, and `tilebox variable` secrets |
| `tilebox-workflow-jobs` | Manage workflow jobs and clusters with `tilebox job` and `tilebox cluster` | Submitting scoped jobs, inspecting jobs/tasks (`job task query`), reading logs/spans, retrying, canceling, or managing clusters |
| `tilebox-workflow-automations` | Create, update, pause, delete, and inspect scoped cron/storage automations; submit one-off triggers | Persistent automations, `CronTask` / `StorageEventTask` code, local `storage-location watch` testing, and `--automation` submissions |

## Quick Start

| You Say | Skill Used |
| --- | --- |
| "Find the output schema for `tilebox job list`" | `tilebox-cli` |
| "Connect our AWS S3 bucket and test access" | `tilebox-storage` |
| "Stream a Sentinel-2 COG window over Vienna and upload the result to our bucket" | `tilebox-storage` + `tilebox-datasets` |
| "Choose the best dataset for a cloud-free satellite timelapse" | `tilebox-datasets` |
| "Ingest this STAC catalog into a canonical Tilebox dataset" | `tilebox-ingesting-datasets` |
| "Write a Python Tilebox workflow with a job-scoped Zarr cache and TestRunner tests" | `tilebox-workflow-authoring` |
| "Adapt the burn-scar-mapping workflow template and deploy to dev" | `tilebox-workflow-releases` + `tilebox-workflow-authoring` |
| "Give this workflow a provider API key on the dev cluster" | `tilebox-workflow-releases` → `reference/environments.md` |
| "Check why this Tilebox job failed and retry it" | `tilebox-workflow-jobs` |
| "Trigger this workflow when new COGs land in our incoming bucket" | `tilebox-workflow-automations` + `tilebox-storage` |

## Key Platform Conventions

- **Workflow scope:** Always submit workflow-project jobs scoped (`--workflow .` or exact remote reference), including local `tilebox runner start` runs. Unscoped submissions are only for an explicitly requested direct Python runner (`runner.connect_to(client).run_all()`).
- **Storage & caches:** Use `context.storage` / `context.aio.storage` for durable saved-location bytes (`tilebox.storage.Client` outside workflows), `storage.assets.*` for dataset `Asset` reads, and `context.cache` / `context.aio.cache` (with `open_store()` for raw Zarr/COG intermediates) for job-scoped intermediate state.
- **Workflow environments:** Store workflow secrets with `tilebox variable` (or Console **Workflows → Environment**). Managed runners (`tilebox runner start`) inject values and hot-reload worker runtimes on changes; direct Python runners (`Runner.connect_to(..., load_cluster_environment=True)`) also load cluster variables on startup without hot-reloading long-lived processes.
- **Implicit Earth observation routing:** Outcome-oriented EO prompts (timelapse, flood mapping, burn scars, deforestation, ship detection) activate the `tilebox` router automatically, defaulting to credentials-free `open_data.aws_earth.sentinel2` `L2A` (optical) or `open_data.aws_earth.sentinel1` `GRD` (SAR amplitude) when scientifically suitable.

## Repository Structure

```text
tilebox-skills/
├── .claude-plugin/
│   └── marketplace.json
├── AGENTS.md
├── README.md
└── skills/
    ├── core/
    │   ├── tilebox/
    │   │   └── SKILL.md
    │   └── tilebox-cli/
    │       └── SKILL.md
    ├── storage/
    │   └── tilebox-storage/
    │       └── SKILL.md
    ├── datasets/
    │   ├── tilebox-datasets/
    │   │   ├── SKILL.md
    │   │   └── reference/
    │   └── tilebox-ingesting-datasets/
    │       ├── SKILL.md
    │       └── reference/
    └── workflows/
        ├── tilebox-workflow-authoring/
        │   ├── SKILL.md
        │   └── reference/
        ├── tilebox-workflow-automations/
        │   └── SKILL.md
        ├── tilebox-workflow-jobs/
        │   └── SKILL.md
        └── tilebox-workflow-releases/
            ├── SKILL.md
            └── reference/
                └── environments.md
```

## Resources

- [Tilebox Docs](https://tilebox.com/docs)
- [Tilebox Docs Index (`llms.txt`)](https://tilebox.com/docs/llms.txt)
- [Tilebox CLI Documentation](https://tilebox.com/docs/cli)
- [Tilebox Python SDK](https://github.com/tilebox/tilebox-python)
- [Tilebox Go SDK](https://github.com/tilebox/tilebox-go)
- [Agent Skills](https://agentskills.io/)
