---
name: tilebox-cli
description: "Uses the Tilebox CLI for datasets, storage locations, workflows, environment variables, automations, jobs, runners, skills, and documentation lookup. Use when running tilebox commands, authenticating, discovering command schemas with agent-context, paginating JSON output, searching Tilebox docs, or installing and upgrading the CLI."
license: MIT
metadata:
  author: tilebox
---

# Using Tilebox CLI

Use this skill whenever invoking the `tilebox` CLI or looking up current Tilebox documentation and command schemas.

## Core Rules For Agents

- Always pass `--json` on commands that support it; never pass `--interactive` (it may start a pager or emit ANSI styling).
- Discover exact flags, arguments, and JSON shapes with `tilebox agent-context <command path> --output-schema` instead of guessing from memory. `agent-context` always returns JSON; do not pass `--json` to it.
- Authenticate with `TILEBOX_API_KEY` unless the user explicitly requests `--api-key`. Never print or log API keys.
- Use `--api-url` only when targeting a non-default endpoint (default is `https://api.tilebox.com`).
- For paginated commands, keep filters and sort order identical and pass `next_cursor` back via `--cursor` until it is empty.
- Always submit workflow-project jobs with `--workflow .` or an exact remote reference, including local `tilebox runner start` runs. Only use unscoped jobs for an explicitly requested direct Python runner (see `tilebox-workflow-jobs`).
- Confirm intent before destructive commands such as `cluster delete`, `storage-location delete`, `variable delete`, or `automation delete` unless the user explicitly requested them.

## Authentication And Health Check

Verify the active user, organization, and API endpoint with:

```bash
export TILEBOX_API_KEY=...
tilebox whoami --json
tilebox account get --json
```

Target a staging or local API when requested:

```bash
tilebox --api-url https://api.tilebox.dev whoami --json
```

Workflow provider credentials and runtime secrets belong in Tilebox's managed environment (`tilebox variable` via `tilebox-workflow-releases` → `reference/environments.md`), separate from the CLI's own `TILEBOX_API_KEY`.

## Discover Commands And Schemas

List all top-level command families (`account`, `whoami`, `variable`, `automation`, `storage-location`, `cluster`, `dataset`, `job`, `workflow`, `runner`, `docs`, `skills`, `parallel`, `upgrade`, `agent-context`):

```bash
tilebox agent-context
```

Inspect one command's flags and JSON output schema before scripting against it:

```bash
tilebox agent-context job list --output-schema
tilebox agent-context storage-location create aws-s3 --output-schema
```

Use `jq -e` in shell pipelines when a missing field should fail immediately, and read command error output first when a call fails (validation errors name the exact flag or argument).

## Retrieve Current Tilebox Docs

Tilebox documentation lives at `https://tilebox.com/docs` (the older `docs.tilebox.com` host redirects there). Prefer machine-readable retrieval over scraping HTML:

1. **CLI search:** Run focused queries with product area and exact API or concept terms (optional `--section all|documentation|guides|sdks|api|changelog`):
   ```bash
   tilebox docs search "workflow cache open_store" --json
   tilebox docs search "storage-location aws-s3 delegation" --section guides --json
   ```
2. **Docs indexes (`llms.txt`):** Fetch `https://tilebox.com/docs/llms.txt` (complete page index), `/docs/llms-full.txt` (full corpus), or scoped pillar/API indexes such as `/docs/datasets/llms.txt`, `/docs/storage/llms.txt`, `/docs/workflows/llms.txt`, `/docs/cookbook/llms.txt`, and `/docs/api-reference/{python,go,cli}/llms.txt`.
3. **Raw Markdown pages:** Append `.md` to any `/docs/...` URL or send `Accept: text/markdown` to read the clean generated Markdown directly.

Use `tilebox agent-context` for CLI flags and JSON output shapes; use docs search and `.md` pages for SDK behavior, concepts, provider IAM guides, and cookbook examples.

## Pagination

```bash
tilebox job list --last 7d --limit 100 --json
tilebox job list --last 7d --limit 100 --cursor "<next_cursor>" --json
```

Repeat with the same filters and sort order until `next_cursor` is empty.

## Install, Upgrade, And Skills Management

Install CLI, Tilebox skills, and optionally `uv` via the setup wizard:

```bash
curl -fsSL https://install.tilebox.com/wizard.sh | sh
```

Install only the CLI (custom directory optional via `TILEBOX_INSTALL_DIR`, pinned version via `TILEBOX_VERSION`):

```bash
curl -fsSL https://install.tilebox.com/cli.sh | sh
```

Check version and upgrade an existing released binary, then refresh `agent-context`:

```bash
tilebox --version
tilebox upgrade --json
tilebox --version
```

Upgrade notes:
- `tilebox upgrade` accepts `--version <version>`, `--force`, and `--skip-skills`, supports macOS, Linux, and Windows, and rejects dev builds.
- By default, `tilebox upgrade` also refreshes globally installed Tilebox skills (even when the binary is already on the latest release) unless `--skip-skills` is set.
- Respect intentionally pinned installations and managed environments before upgrading.
- Remember to upgrade runner machines as well as the submitting machine; updating the local CLI does not update running managed runners.

Manage installed Tilebox agent skills directly from the CLI (supports `--project`, `--agent <id>`, `--dry-run`, and `uninstall`):

```bash
tilebox skills list-agents
tilebox skills install
tilebox skills update
```

Run multiple concurrent instances of a direct SDK runner or local command with `tilebox parallel -n 3 -- uv run direct_runner.py` (for release runners, use `tilebox runner start -n <count>` directly). Inspect billing plans and usage with `tilebox account subscription --json` and `tilebox account usage --json`.
