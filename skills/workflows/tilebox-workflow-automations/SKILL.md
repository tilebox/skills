---
name: tilebox-workflow-automations
description: "Manages scoped Tilebox workflow automations with the CLI and Python SDK. Use when creating, updating, pausing, deleting, listing, or inspecting cron or storage-event automations, selecting task scope, testing local storage watches, or submitting one-off CronTask or StorageEventTask triggers."
license: MIT
compatibility: Requires the tilebox CLI and $TILEBOX_API_KEY (or --api-key).
metadata:
  author: tilebox
---

# Working With Tilebox Automations

Use this skill for `tilebox automation`, one-off `tilebox job submit --automation` triggers, and Python `CronTask` / `StorageEventTask` registration. Always pass `--json` in agent workflows and inspect exact flags/schemas with `tilebox agent-context automation --output-schema` and `tilebox agent-context job submit --output-schema`.

## Inspect Automations And Storage Locations

```bash
tilebox automation list --json
tilebox automation get <automation-id> --json
tilebox storage-location list --json
```

Inspect `id`, `name`, `disabled`, `prototype.identifier`, `prototype.workflow_id` (absent = unscoped), `prototype.cluster_slug`, `prototype.input`, `cron_triggers`, and `storage_event_triggers`. Discover valid storage location **slugs** with `tilebox storage-location list --json`.

## Scope Rules

Always scope workflow-project automation jobs and new persistent prototypes (`--workflow .` or `--workflow <reference>` in CLI; `workflow="my-ref"` in Python — Python does not accept `"."`). Unscoped execution is only for an explicitly requested direct Python runner (`tilebox-workflow-jobs`). Copying a template or linking a checkout never migrates existing automations; copied workflows need their own scoped prototypes.

## Submit One-Off Automation Triggers

One-off submissions create a single job with a synthetic trigger event (they do not create persistent automations). `--input` / `--input-file` carry normal `serialize_task` task arguments (0 fields `{}`, 1 field bare value, N fields object); the CLI adds the trigger wrapper.

```bash
# CronTask (omit --trigger for current UTC time, or pass RFC3339 timestamp)
tilebox job submit --workflow . --name cron-once --task ProcessCron \
  --automation cron --trigger 2026-12-15T12:00:00Z --input '{"limit":10}' --json

# StorageEventTask (--trigger is required: <storage-location-slug>:<object-key>)
tilebox job submit --workflow . --name storage-once --task ProcessArrival \
  --automation storage --trigger incoming-bucket:scenes/S2A_001.tif --json
```

For local storage-event development, run `tilebox storage-location watch <local-slug>` (`tilebox-storage`) to emit real creation events from a local directory.

## Manage Persistent Automations With The CLI

`automation create` is **enabled by default** and matching triggers fire immediately. Pass `--disabled` while preparing or testing unless immediate activation was requested, then enable with `--disabled=false`. Confirm destructive updates/deletions before running.

```bash
tilebox automation create "Daily scene processing" \
  --workflow . --task ProcessCron --version v1.0 \
  --cron-trigger 'CRON_TZ=Europe/Vienna 0 7 * * *' \
  --input-file args.json --disabled --json

tilebox automation create "Process arrivals" \
  --workflow . --task ProcessArrival --version v1.0 \
  --storage-trigger 'incoming-bucket:incoming/**.tif' \
  --input-file args.json --disabled --json

tilebox automation update <automation-id> --disabled=false --json
tilebox automation delete <automation-id> --json
```

CLI rules:
- Supply 1 to 32 triggers of one type (repeat `--cron-trigger` or `--storage-trigger`; never mix types). Cron defaults to UTC unless `CRON_TZ=` is prefixed. Storage notifications must already be configured (`tilebox-storage` / `tilebox docs search "storage set up notifications"`).
- **Storage glob rules (`gobwas/glob`, `/` separator, case-sensitive):** `*` and `?` do not cross `/`. `**/*.tif` requires at least one `/` and does **not** match root-level `scene.tif` — use `**.tif` (or `**.{tif,tiff}`) to match both root and nested paths. Keep `StorageEventTask` handlers **idempotent** because cloud push delivery is at-least-once and may arrive out-of-order.
- `update` preserves omitted fields including workflow scope; `--workflow ''` deliberately clears scope to unscoped (never clear scope to work around a failed lookup).
- Passing any trigger flag on `update` replaces the **entire** trigger list. Pausing stops future triggers, not already-submitted jobs. Pass `--cancel-jobs` on `automation delete` (`cancel_jobs=True` in Python) only when active jobs from that automation should also be canceled.

## Python `CronTask` And `StorageEventTask`

`StorageEventTask` exposes `self.trigger.storage_location_id` (`UUID`), `self.trigger.object_key` (`str`), and `self.trigger.type` (`StorageEventType`). Read bytes through `context.storage` (or `context.aio.storage`). Register storage triggers with `(storage_location_slug, glob_pattern)` tuples:

```python
from tilebox.workflows import Client, ExecutionContext
from tilebox.workflows.automations import CronTask, StorageEventTask, StorageEventType


class SendHeartbeat(CronTask):
    message: str

    def execute(self, context: ExecutionContext) -> None:
        context.logger.info("Cron fired", message=self.message, trigger_time=self.trigger.time)


class ProcessArrival(StorageEventTask):
    head_bytes: int

    def execute(self, context: ExecutionContext) -> None:
        if self.trigger.type == StorageEventType.CREATED:
            data = context.storage.read_bytes(
                self.trigger.storage_location_id,
                self.trigger.object_key,
                max_bytes=self.head_bytes,
            )
            context.logger.info("Object arrived", key=self.trigger.object_key, size=len(data))


automations = Client().automations()

# Only execute when activating remote automations is intended:
automations.create_cron_automation(
    "send-heartbeat",
    SendHeartbeat(message="hello"),
    cron_schedules=["15 * * * *"],
    workflow="my-workflow-reference",
)
automations.create_storage_event_automation(
    "process-arrivals",
    ProcessArrival(head_bytes=64),
    triggers=[("incoming-bucket", "incoming/**.tif")],
    workflow="my-workflow-reference",
)
```

For one-off Python submission, call `task.once(trigger_time)` on a `CronTask`, or `task.once("incoming-bucket", "incoming/scene.tif")` on a `StorageEventTask` (accepts a storage location slug, `StorageLocation`, or `UUID`; `JobClient.submit()` resolves slugs automatically, while offline `TestRunner` requires a `StorageLocation` or `UUID`). After creating an automation, verify `prototype.workflow_id`, task identifier, triggers, disabled state, and cluster via `tilebox automation get <id> --json`.
