# Managing Workflow Environments

Store workflow configuration and credentials as Tilebox environment variables (`tilebox variable` or Console **Workflows → Environment**), assigned to all clusters or selected clusters. Both managed `tilebox runner start` processes and direct Python runners (`Runner.connect_to(..., load_cluster_environment=True)`, the default) inject resolved values into `os.environ`.

Inspect exact flags and schemas with `tilebox agent-context variable --output-schema`, and confirm active org/clusters with `tilebox whoami --json` and `tilebox cluster list --json`. Before any create, rotation, scope change, or delete, inspect existing entries and their full scope (and apply remote-write approval rules).

## Inheritance And Shared Entries

Each entry has a UUID, uppercase name (`^[A-Z_][A-Z0-9_]*$`), literal UTF-8 value, `is_secret` flag, optional description, and cluster scope:

- **All clusters** provides an org-wide default for current and future clusters (at most one per name).
- **Selected clusters** overrides the default for an explicit set of clusters (same-name selected entries must have disjoint cluster selections).
- **Shared entries:** One entry assigned to multiple clusters shares a single value. Editing or deleting it affects **every** cluster in its scope, even when inspected from one cluster's view.
- **Cluster-scoped, not workflow-scoped:** Every workflow running on a cluster receives that cluster's resolved environment. Do not treat cluster assignment as an authorization boundary between workflows on the same runner credentials.

## Inspect Inventory Vs. Effective Values

Omit values/previews from agent output:

```bash
# Full inventory (omitting --cluster on list = inventory; omitting it on create = all clusters!)
tilebox variable list --json | jq '{variables: [.variables[] | {id, name, is_secret, scope}], next_cursor}'

# Effective winning entries for one cluster (use --cluster '' for the default cluster)
tilebox variable list --cluster dev --json | jq '{variables: [.variables[] | {id, name, is_secret, scope}], next_cursor}'
tilebox variable list --cluster '' --json | jq '{variables: [.variables[] | {id, name, is_secret, scope}], next_cursor}'
```

On `get`, `update`, and `delete`, prefer the inspected UUID when a name exists in multiple scopes (`--cluster` only matches an explicit entry containing those clusters, never an inherited default; `--all-clusters` selects the default).

## Create, Rotate, Retarget, And Delete

```bash
# Default and dev-only override
tilebox variable create LOG_FORMAT json --all-clusters --json
tilebox variable create LOG_FORMAT text --cluster dev --json

# Secret from protected file or secret-manager stream (never pass secrets as CLI args or paste in chat)
tilebox variable create PROVIDER_API_KEY --secret --cluster dev --value-file /secure/key.txt --json
tilebox variable update <variable-id> --value-file /secure/new-key.txt --json

# Replace complete cluster selection (repeat --cluster for every cluster to retain)
tilebox variable scope <variable-id> --cluster dev --cluster batch --json
tilebox variable delete <variable-id> --json
```

Key mutation traps:
- `create` defaults to non-secret (always pass `--secret` for credentials) and never overwrites conflicts.
- `update --cluster dev` and `delete --cluster dev` **select** the shared entry and mutate/delete it across **all** its assigned clusters — to remove only one cluster from a shared entry, use `tilebox variable scope <id>` listing the clusters to keep.
- File/stdin (`--value-file -`) reads one literal value (not dotenv; trailing newlines are preserved, so strip unintended newlines). Tilebox does not expand `$VAR`.
- For human secret entry, direct the user to **Workflows → Environment → Add variable** (or **Replace value** to rotate) in the Console (`/workflows/environment`). Never `--reveal` secrets for checks or log `os.environ`.

## Reading Values And Runtime Reload

Read injected names lazily inside task execution (`os.environ["PROVIDER_API_KEY"]`) rather than at import time so local `build-release` / task discovery needs no deployment-only secrets.

- **Precedence:** Inherited runner-host env → resolved managed values → runner-owned bootstrap vars (`TILEBOX_API_KEY`, API URL, transport/log settings cannot be overridden by `variable`). Removing the last managed entry exposes any inherited host env var rather than guaranteeing it is unset.
- **Managed runners (`tilebox runner start`):** Poll resolved variables roughly every 10–12 seconds. Effective name/value changes trigger graceful worker runtime replacement (active tasks finish with old values; new tasks get new values; no release republish or manual runner restart needed). Keep old provider credentials valid until in-flight tasks drain during rotation.
- **Direct Python runners (`Runner.connect_to` / `client.runner`):** Load the cluster's managed environment on startup (`load_cluster_environment=True` by default) and restore `os.environ` on exit, but long-lived direct processes do not hot-reload on variable changes (short-lived workers pick up rotated values on startup). Pass `load_cluster_environment=False` to opt out.
- **Verification:** Verify delivery via a scoped probe task (presence check or one bounded provider request — never dump `os.environ`). After a credential-only fix, retry eligible failed jobs (`tilebox job retry`); refresh does not automatically retry failed tasks.
