# Actions Reference

Use cocli to create, update, run, and monitor project actions. Container and HTTP steps run with the standard action runtime. Ray actions run Python steps from a worker image and can process multiple records concurrently.

---

## Container Image Guidance

For custom container actions, prefer the image registry coScene provides for the
organization. It gives better pull locality and performance than ad hoc public
images, and keeps production action images under the org's control.

```bash
# Discover/authenticate the active org registry
cocli registry create-credential -o json
cocli registry login
```

Use the registry returned by cocli, or a fully qualified org image such as:

```text
cr.coscene.io/<org>/<image>:<tag>
```

Image checklist before configuring an action:

- Build for `linux/amd64` and run a small local smoke test.
- Keep the runtime image small with `.dockerignore`, multi-stage builds, and a
  slim runtime base.
- Do not copy raw datasets, build caches, notebooks, or unused toolchains into
  the runtime image.
- Split unrelated heavy workflows into separate images or steps instead of one
  catch-all image.
- Prefer immutable tags or digests for validated actions; avoid `latest` for
  repeatable workflows.

---

## Create an Action

`cocli action create` registers a new action in a project. Two authoring modes:

- **Inline flags** — minimal single-container action straight from the command
  line (`--name`, `--image`, `--command`, ...). Good for quick agent-spawned
  actions.
- **Spec file** (`-f`) — a full YAML/JSON `ActionSpec` for Ray, multi-job, HTTP,
  parameterized, or storage/mount/quota-configured actions. Use `--example` to
  get a skeleton, edit it, then `-f` it back in.

Use flags **or** a file, not both: `-f` is the full, authoritative spec, so the
spec-content flags (`--name`, `--description`, `--image`, `--command`, `--env`,
`--param`/`-P`, `--quota`) cannot be combined with `-f` — doing so is a clean
error. Only operational flags (`-p`/`--project`, `--dry-run`, `-o`/`--output`)
work alongside `-f`.

### Flag Reference

| Flag | Long | Description |
|---|---|---|
| `-p` | `--project` | Project slug (falls back to the profile default) |
| `-f` | `--file` | Action spec YAML/JSON file (`-` for stdin) — the full spec; cannot be combined with the inline spec flags below |
| | `--name` | Action name (inline mode; not with `-f`) |
| | `--description` | Action description (inline mode; not with `-f`) |
| | `--image` | Container image (inline mode; not with `-f`) |
| | `--command` | Container command line — shell-split, quote-aware (inline mode; not with `-f`; see below) |
| | `--env` | Container env `key=value` (repeatable; inline mode; not with `-f`) |
| `-P` | `--param` | Action parameter default `key=value` (repeatable; inline mode; not with `-f`) |
| | `--quota` | Resource preset `small`\|`medium`\|`large`\|`xlarge` (convenience for `quota.cpu`/`quota.memory`; inline mode; not with `-f`) |
| | `--dry-run` | Validate and print the lowered + server-defaulted spec; makes no API call |
| | `--example` | Print a skeleton action spec (no create) |
| `-o` | `--output` | Output format (`table` \| `json` \| `yaml`) |

There is **no** `--args`, `--job-name`, `--label`, `--cpu-quota`, or
`--memory-quota`. The CLI built-in single container job defaults to name
**`main`**. A YAML `-f` spec still accepts full `command`/`args` arrays,
`labels`, and `quota` directly — those CLI convenience flags were removed.

Container action quota can be set two ways:

- **`--quota` preset** (convenience, inline mode only) — `small` | `medium` |
  `large` | `xlarge` maps a t-shirt size to the proto CPU/memory enum pair and
  sets the spec's quota. Cannot be combined with `-f`; a `-f` spec sets quota
  via `quota.cpu` / `quota.memory` instead.
  (`small`→1C/2G, `medium`→2C/4G, `large`→4C/8G, `xlarge`→8C/16G.)
- **Spec-file `quota.cpu` / `quota.memory`** — the proto-native enum strings
  (same form `get -o yaml`/`update` use):

```yaml
quota:
  cpu: CPU_QUOTA_1C     # CPU_QUOTA_1C | CPU_QUOTA_2C | CPU_QUOTA_4C | CPU_QUOTA_8C
  memory: MEMORY_QUOTA_2G # MEMORY_QUOTA_1G | _2G | _4G | _8G | _16G | _32G | _64G
```

### `--command` is a single shell-split flag

`--command` takes one full command line and splits it quote-aware into the
job's command tokens. Quotes are preserved; all tokens map to the container
`command` (k8s-style "just give me a command line") and `args` is left empty.

```bash
--command 'python train.py --epochs 10'   # → ["python","train.py","--epochs","10"]
--command 'sh -c "echo hi"'               # → ["sh","-c","echo hi"]
```

### Examples

```bash
# (a) Minimal inline create — job auto-named "main"
cocli action create -p my-proj --name train-yolo \
  --image cr.coscene.io/myorg/train:latest \
  --command "python train.py --epochs 50" \
  --env COS_KEY=secret \
  -P dataset=images \
  -o json

# (b) Spec file — from disk, and from stdin (agent-generated spec)
cocli action create -p my-proj -f action.yaml
echo "$SPEC" | cocli action create -p my-proj -f -

# (c) Example skeleton + dry-run validate workflow (no API calls)
cocli action create --example > action.yaml      # skeleton, edit REPLACE-ME/image:tag
cocli action create -p my-proj -f action.yaml --dry-run   # validate the lowered spec
```

The `--example` skeleton ships a `REPLACE-ME/image:tag` sentinel; if an
unedited sentinel survives into a real create, cocli warns to stderr (non-fatal
— server-side validation is authoritative, but it almost always means a junk
action).

Container action quota is set either with the `--quota small|medium|large|xlarge` preset (inline
mode) or the spec-file `quota.cpu` / `quota.memory` proto enum strings — see
[Resource Options](#resource-options) below. The two authoring modes are
mutually exclusive: use inline flags **or** a `-f` spec file, not both.

### CRITICAL: RESOURCE_EXHAUSTED means do-not-retry

If `action create` fails with `RESOURCE_EXHAUSTED` / `NO_SUBSCRIPTION`, cocli
prints *"likely a missing permission grant, not a quota limit — do not retry"*
and exits non-zero. This is a **permanent config error** (missing subscription
or permission grant), **not** a transient quota limit — retrying will never
succeed. Surface the error to the user and stop; fix it in the coScene web UI
(grants/subscriptions), not by retrying the create.

---

## Ray actions

Check `cocli action create --help` for `ray.concurrency` if the installed CLI version is uncertain. Use a build containing [coCLI #197](https://github.com/coscene-io/coCLI/pull/197) for Ray file support and local DAG validation.

Save this as `ray-action.yaml`. Replace the image with the published worker image that provides both Python targets. Functions run as Tasks. For an Actor, specify the class as the target and implement its `run` method. See the [worker image and Python examples](https://docs.coscene.cn/docs/automation/create-action/ray-action).

```yaml
name: camera-detection
ray:
  image: registry.example.com/my-org/mcap-object-detection:v1
  concurrency: 2
jobs:
  - name: sample
    python:
      target: camera.sample_frames
      resources:
        cpu: CPU_QUOTA_1C
        memory: MEMORY_QUOTA_2G
  - name: detect
    depends: [sample]
    python:
      target: camera.ObjectDetector
      bindings:
        manifest_path: sample
```

- `ray.concurrency` is the maximum number of records in the pipeline at once. Use a positive integer. Set per-step CPU and memory under `jobs[].python.resources`.
- `depends` declares execution order. Each named dependency must exist, job names must be unique, and the graph must be acyclic. Jobs can appear in any list order.
- In `python.bindings`, the key is the Python parameter and the value is the name of an upstream step. Here the Actor receives the path returned by `sample` as `run(manifest_path=...)`. An explicit binding may also select an indirect ancestor. With empty or omitted bindings, matching parameter names receive direct dependencies’ return values.
- Both file commands reject `resources` or `bindings` placed directly on a Ray job and report the correct path. A local dry-run checks the spec; a trial run on a record checks that the worker can load the targets and execute them.

```bash
cocli action create -p "$PROJECT" -f ray-action.yaml --dry-run -o json
cocli action create -p "$PROJECT" -f ray-action.yaml -o json

# Set ACTION to the returned action ID or resource name. Edit the exported spec to update it.
cocli action get "$ACTION" -p "$PROJECT" -o yaml > current.yaml
cocli action update "$ACTION" -p "$PROJECT" -f current.yaml --dry-run -o json
cocli action update "$ACTION" -p "$PROJECT" -f current.yaml

# Set RECORD to a test record ID. This submits one asynchronous run using default parameters.
cocli action run "$ACTION" "$RECORD" -p "$PROJECT" --skip-params -f
cocli action list-run -r "$RECORD" -p "$PROJECT" -o json
# Set RUN to the submitted ActionRun ID. Node names match jobs[].name.
cocli action logs "$RUN" -p "$PROJECT" --node sample
cocli action logs "$RUN" -p "$PROJECT" --node detect
```

---

## Get a Single Action

`cocli action get <action> -p <proj> -o table|json|yaml` fetches one action by
resource name or id.

```bash
cocli action get my-action -p my-proj -o yaml
```

The **`-o yaml` / `-o json` output is the full-fidelity `Action`** (name,
author, timestamps, and the complete `spec`) — and it is the *exact* format
`action update -f` consumes. This is the get → edit → update loop:

```bash
cocli action get my-action -p my-proj -o yaml > spec.yaml
# ...edit spec.yaml...
cocli action update my-action -p my-proj -f spec.yaml
```

**Secrets show as `********` placeholders** (the backend desensitizes them in
the dump). Leave those placeholders unchanged when you edit — the backend
restores the real values on update (see Update below).

**Flags:**

| Flag | Long | Description |
|---|---|---|
| `-p` | `--project` | Project slug |
| `-o` | `--output` | Output format (`table` \| `json` \| `yaml`) — default `table` |

A resolve-first client-side check gives a clean `failed to find action`
message when the id doesn't exist.

---

## Update an Action

`cocli action update <action> -p <proj> -f <file|-> [--dry-run] [-o ...]`
replaces an action's spec **wholesale from a file** (or `-` for stdin).

Update is **spec-only, loaded from a file — NOT from flags.** The file is the
full-fidelity `Action` format that `action get -o yaml/json` emits, so the
get → edit → update loop round-trips. There is no inline `--name` /
`--description` / `--label` on update; edit the dump and feed it back.

```bash
# Full round-trip
cocli action get my-action -p my-proj -o yaml > spec.yaml
# ...edit spec.yaml...
cocli action update my-action -p my-proj -f spec.yaml

# From stdin
cat spec.yaml | cocli action update my-action -p my-proj -f -

# Preview the exact spec that would be sent — makes NO wire call
cocli action update my-action -p my-proj -f spec.yaml --dry-run
```

Update is a **full spec replace** (the update mask is fixed to `spec`; cocli
never crafts it). Only the spec is written — name, author, and timestamps are
untouched, and the positional id selects which action to write.

**Flags:**

| Flag | Long | Description |
|---|---|---|
| `-p` | `--project` | Project slug |
| `-f` | `--file` | Action spec file (`-` for stdin) — the format `get -o yaml/json` emits |
| | `--dry-run` | Print the spec that would be sent; makes no API call |
| `-o` | `--output` | Output format (`table` \| `json` \| `yaml`) |

### CRITICAL: update replaces `spec.labels` too

The submitted spec replaces the **entire** spec, **including `spec.labels`**. A
spec that **omits** `labels` **detaches every label** on the action. The `get`
dump carries the labels, so an unedited round-trip preserves them — but a
hand-written spec that drops the `labels` block wipes them. cocli warns to
stderr when the submitted spec has no labels but the current action does.

### Masked secrets — leave `********` unchanged

Secrets appear as `********` placeholders in a `get` dump. **Do not edit a
placeholder you aren't changing** — submit it verbatim and the backend restores
the real stored secret. Only replace a placeholder when you genuinely want to
set a new value.

### After-update re-get

After a successful update cocli **re-fetches** the action. If that re-get
returns not-found, cocli prints a loud warning — *"update reported success but
the action is no longer retrievable; it may have been deleted."* This surfaces a
backend footgun where an update can silently write to an action that was deleted
between your `get` and `update`. Treat the warning as a real failure.

Like `create`, a `RESOURCE_EXHAUSTED` / `NO_SUBSCRIPTION` failure means a
missing permission grant, **not** a quota limit — do not retry (see the
do-not-retry note under Create).

---

## Delete an Action

`cocli action delete <action> -p <proj> [-f/--force]` deletes an action by
resource name or id.

```bash
# Prompts for confirmation (states the trigger side effect):
cocli action delete my-action -p my-proj

# Skip the confirmation prompt (automation):
cocli action delete my-action -p my-proj -f
```

**Delete is a soft delete** — the action stops appearing in `action list`, but
historical runs are unaffected (they are snapshotted at run time).

### CRITICAL: delete also disables the action's triggers

Deleting an action **also soft-deletes every trigger bound to it**, in the same
operation. This is silent — the command returns success without a count. The
confirmation prompt and help text both state it: *"This also disables any
triggers bound to it."* Do not delete an action whose triggers you still need.

**Flags:**

| Flag | Long | Description |
|---|---|---|
| `-p` | `--project` | Project slug |
| `-f` | `--force` | Skip the confirmation prompt |

A resolve-first client-side check yields a clean `failed to find action`
message for an unknown id. Note the backend delete is **idempotent** — a repeat
delete of an already-gone action still reports success.

---

## Discover Actions

List action resource names and titles in the current project:

```bash
cocli action list -o json | jq -c '.actions[]? | {name, title: .spec.name}'
```

Pass `.name` to `action run`. Inspect `.spec.parameters` for parameter definitions and defaults.

**Flags:**

| Flag | Long | Description |
|---|---|---|
| `-p` | `--project` | Project slug |
| `-v` | `--verbose` | Verbose output |
| `-o` | `--output` | Output format (`json`) |

---

## Run an Action

Submit an action for execution against a record.

```bash
cocli action run <action-name> <record-name> -P key=val -f
```

### CRITICAL: action run is ASYNC

`action run` exits immediately on submission. **Exit 0 means the run was submitted, NOT that it completed.** There is no wait/poll built into the command. You must use `action list-run` to monitor status.

### Full Flag Reference

| Flag | Long | Description |
|---|---|---|
| `-p` | `--project` | Project slug |
| `-P` | `--param` | Parameter key=value pair (repeatable) |
| | `--skip-params` | Skip interactive prompts for missing parameters |
| `-f` | `--force` | Skip confirmation prompt |
| `-s` | `--search` | JSON Logic record query — one run over every matching record (**requires cocli ≥ v1.7.7**; mutex with the `<record>` argument) |

### Non-Interactive Pattern (required for automation)

Two valid patterns — `-P` and `--skip-params` are **mutually exclusive**:

```bash
# Pattern 1: Explicit params (overrides defaults)
cocli action run actions/yolo-inference records/abc-123 \
  -P model=yolov8n \
  -P threshold=0.5 \
  -f

# Pattern 2: All defaults (skip param prompts)
cocli action run actions/decompress records/abc-123 -f --skip-params

# WRONG — will hang waiting for input
cocli action run actions/yolo-inference records/abc-123

# WRONG — -P and --skip-params are mutually exclusive
cocli action run actions/yolo-inference records/abc-123 -P model=yolov8n -f --skip-params
```

Without `-f`: the command prompts for confirmation.
Without `-P` or `--skip-params`: the command prompts for each parameter interactively.

### Multiple Parameters

Use multiple `-P` flags, one per parameter:

```bash
cocli action run actions/my-action records/abc-123 \
  -P model=yolo \
  -P threshold=0.5 \
  -P output_format=json \
  -f
```

### Skipping All Parameters

If the action has parameters but you want all defaults, pass `--skip-params` alone:

```bash
cocli action run actions/decompress records/abc-123 -f --skip-params
```

---

## Run One Action Over Many Records

**Default for any multi-record request.** When the user asks to run an action on
a set of records — "run it on these 10", "backfill the whole project" — create
**one run covering all of them** with `-s/--search`. Do not loop `action run`
per record.

```bash
# 1. ALWAYS dry-run the query first — record list -s takes the same JSON Logic
Q='{"and":[{"==":[{"var":"isArchived"},"false"]}]}'
cocli record list -p <slug> -s "$Q" -o json

# 2. Same query, one run
cocli action run <action> -p <slug> -s "$Q" -P key=val -f
```

The platform always supported this — `TriggerMatch.records` is a repeated field
alongside `record_filter`, and `-s` routes to `CreateActionRunWithRecordQuery`.
Only the CLI entry point was missing before v1.7.7.

Why this is the default: a 1190-record loop produces 1190 runs, one console row
each, with no aggregate status — undebuggable for the user who has to review it.
One run reports `progress: {succeeded: N}` and has a single log stream.

### Version gate — check before using

`-s` does not exist before **v1.7.7**. On an older binary the command fails with
an unknown-flag error, so check first and degrade deliberately:

```bash
cocli -v   # "cocli version v1.7.7" or newer
```

If older: tell the user to run `cocli update`. Only if they decline, fall back to
a per-record loop — and say explicitly that it creates N runs instead of one.

### Query rules

JSON Logic, the same dialect the web console's advanced search emits.

| `var` | Example |
|---|---|
| `isArchived` | `{"==":[{"var":"isArchived"},"false"]}` |
| `customFields.<field-uuid>` | `{"==":[{"var":"customFields.b6a3d78e-…"},"<option-uuid>"]}` |

`customFields` takes **field and enum-option UUIDs, not display names**. Read them
off any record that already has the field set:

```bash
cocli record describe <record> -p <slug> -o json \
  | jq '.custom_field_values[] | {name: .property.name, id: .property.id, enums}'
```

### CRITICAL: unsupported query vars are silently ignored

`title` is **accepted and then ignored** — no error, no filtering. A query built
on it selects *every* record in the project, and the action runs against all of
them. This is why step 1 above is mandatory: `record list -s` shows exactly what
the run will touch. Filter by title with `record list --keywords` instead.

### The record argument and `-s` are mutually exclusive

Pass one or the other, never both. With `-s`, omit the `<record>` positional
entirely.

---

## Monitor Runs

`action list-run` lists **parent ActionRuns**, not their jobs. Set `PROJECT` to the
project slug. For a URL ending in `/action-runs/<uuid>`, use the UUID as `RUN`.
Otherwise match the action, record and submission time; do not assume the
first result is the intended run.

```bash
set -o pipefail
cocli action list-run -p "$PROJECT" -o json |
  jq -c '.actionRuns[]? | {name, action: .action.name, createTime, state, progress}'

# Optional: restrict parent runs to a known record.
cocli action list-run -p "$PROJECT" -r "$RECORD" -o json
```

### Polling Pattern

Set `RUN` to the confirmed UUID or full `projects/<project>/actionRuns/<uuid>`
resource name. Stop on a CLI error or a missing run.

```bash
set -o pipefail
while true; do
  STATE=$(cocli action list-run -p "$PROJECT" -o json |
    jq -er --arg run "$RUN" '.actionRuns[]? |
      select(.name == $run or (.name | endswith("/" + $run))) | .state') || exit 1
  echo "$STATE"
  case "$STATE" in
    SUCCEEDED|FAILED|ABORTED) break ;;
    *) sleep 15 ;;
  esac
done
```

## Inspect Job Runs

Use **coCLI v1.8.1+**. Check `cocli action list-job-runs --help` if the version
is unclear. Older clients can read logs but may scan every page for one job;
see [Update](./setup.md#update) if the list command is missing.

```bash
set -o pipefail
# First 1,000 jobs, regardless of state.
cocli action list-job-runs "$RUN" -p "$PROJECT" --limit 1000 -o json

# All failed jobs, including those beyond the first 1,000.
cocli action list-job-runs "$RUN" -p "$PROJECT" --state FAILED -o json |
  jq -c '.jobRuns[]? | {number, name, record, state}'

# Read the 1,000th job, optionally restricting logs to a DAG node.
cocli action logs "$RUN" -p "$PROJECT" -j 1000
cocli action logs "$RUN" -p "$PROJECT" -j 1000 --node "$NODE"
```

- The CLI follows server tokens in pages of up to 100. No manual page flags are needed.
  `--state` filters locally **before** `--limit`: `--state FAILED --limit 10` returns
  the first ten failures, not failures among the first ten jobs. Zero or omitted
  limit means all matches, which may require reading every page.
- Output formats: `table` (default), `json`, `yaml`, `csv`. In JSON, `number` and
  `totalSize` are strings. `totalSize` counts returned matches, not all jobs in
  the parent. Use `(.jobRuns // []) | length` for a count, including empty results.
- `logs -j` selects a 1-based position in the original list and stops fetching
  pages once it reaches that job. Never renumber filtered rows. To confirm a
  position by job resource name, set `JOB_NAME` to the job's full `.name` and
  look it up in the unfiltered list:

  ```bash
  cocli action list-job-runs "$RUN" -p "$PROJECT" -o json |
    jq -er --arg job "$JOB_NAME" '(.jobRuns // []) | to_entries[] |
      select(.value.name == $job) | .key + 1'
  ```

- If the CLI reports a missing or repeated page token, stop and report the
  incomplete query. The server must support continuation tokens. For a live
  run, report the observation time; jobs can change state during a scan.

---

## Cancel a Run

`cocli action cancel-run <action-run> [-p <proj>] [-f/--force]` requests
cancellation of an action run.

`<action-run>` may be either:

- A full resource name: `projects/<project-uuid>/actionRuns/<run-uuid>`.
- A bare run UUID, resolved in the current project or the project selected by
  `-p/--project`.

```bash
# Prompts because cancellation cannot be undone
cocli action cancel-run 22222222-2222-2222-2222-222222222222 -p my-proj

# Non-interactive, after the user has explicitly confirmed the exact target
cocli action cancel-run \
  projects/11111111-1111-1111-1111-111111111111/actionRuns/22222222-2222-2222-2222-222222222222 \
  -f
```

**Flags:**

| Flag | Long | Description |
|---|---|---|
| `-p` | `--project` | Project slug used to resolve a bare run UUID |
| `-f` | `--force` | Skip the irreversible-action confirmation |

### CRITICAL: cancellation is asynchronous

A successful request prints:

```text
Action run cancellation requested successfully.
```

This means the server accepted the request, **not** that the run is already
aborted. Poll `action list-run` until the target state is `ABORTED`. Do not
automatically retry cancellation or assume submission success is terminal
success.

### Finished runs are a successful no-op

Before requesting cancellation, cocli checks the run's current state. For
`SUCCEEDED`, `FAILED`, or `ABORTED`, it prints:

```text
Action run has already finished with state <STATE>. No cancellation request was sent.
```

The command exits 0 and does not send a cancellation request. `PENDING`,
`RUNNING`, and unspecified states proceed to the cancellation request.

Unknown runs, permission failures, state-query failures, and server rejection
return a non-zero exit. There is no batch cancellation or automatic wait for
the final state.

### Agent safety rule

Cancellation cannot be undone. Before using `-f` in an agent or automation
flow:

1. Read back and show the exact ActionRun resource name.
2. Explain that cancellation is irreversible and asynchronous.
3. Obtain explicit user confirmation.
4. Run `cancel-run -f`, then verify the final state with `list-run`.

---

## Container Action Runtime Environment

When an action executes, the platform injects environment variables and mounts record data automatically.

### Injected Environment Variables

| Variable | Value | Description |
|---|---|---|
| `COS_TOKEN` | Bearer token | API auth — inherits trigger initiator's permissions |
| `COS_ENDPOINT` | API URL | coScene API endpoint |
| `COS_PROJECT` | Project slug | Current project |
| `COS_PROJECTID` | UUID | Project ID |
| `COS_RECORDID` | UUID | Record ID the action operates on |
| `COS_ORGID` | UUID | Organization ID |
| `COS_USERID` | UUID | User who triggered the action |
| `COS_WAREHOUSEID` | ID | Warehouse identifier |

### Mount Points

| Variable | Path | Description |
|---|---|---|
| `COS_FILE_VOLUME` | `/cos/files` | Record files (input — read or read-write) |
| `COS_OUTPUT_VOLUME` | `/cos/outputs` | Action output (auto-saved to record) |
| `COS_CODE_VOLUME` | `/cos/codes` | Code mount |
| `COS_BIN_VOLUME` | `/cos/bins` | Binary files |
| `COS_BUNDLE_VOLUME` | `/cos/bundles` | Batch test programs |
| `COS_ARTIFACT_VOLUME` | `/cos/artifacts` | Batch test artifacts |

### Resource Options

Quota can be set two ways on `action create`: the `--quota small|medium|large|xlarge`
convenience preset (inline mode), or the spec-file `quota.cpu` / `quota.memory`
proto-native enum strings (the same form `get -o yaml` / `update` use). The two
are mutually exclusive — `--quota` cannot be combined with `-f` (the file is
authoritative). Empty cpu and memory leaves quota unset (server-defaulted).
The presets map to: `small`→`CPU_QUOTA_1C`/`MEMORY_QUOTA_2G`,
`medium`→`CPU_QUOTA_2C`/`MEMORY_QUOTA_4G`, `large`→`CPU_QUOTA_4C`/`MEMORY_QUOTA_8G`,
`xlarge`→`CPU_QUOTA_8C`/`MEMORY_QUOTA_16G`.

| `quota.cpu` | CPU | | `quota.memory` | Memory |
|---|---|---|---|---|
| `CPU_QUOTA_1C` | 1 core | | `MEMORY_QUOTA_1G` | 1 GB |
| `CPU_QUOTA_2C` | 2 cores | | `MEMORY_QUOTA_2G` | 2 GB |
| `CPU_QUOTA_4C` | 4 cores | | `MEMORY_QUOTA_4G` | 4 GB |
| `CPU_QUOTA_8C` | 8 cores | | `MEMORY_QUOTA_8G` | 8 GB |
| | | | `MEMORY_QUOTA_16G` | 16 GB |
| | | | `MEMORY_QUOTA_32G` | 32 GB |
| | | | `MEMORY_QUOTA_64G` | 64 GB |

Contact support for custom resource quotas above 8C/64G.

### COS_TOKEN Permission Model

`COS_TOKEN` inherits the full permissions of the user or trigger that initiated the action. This has critical implications:

- If a human user triggers the action via UI, `COS_TOKEN` carries that user's permissions.
- If a trigger fires the action, the token inherits the trigger creator's permissions.
- For cross-project API calls within an action, the initiating user must have access to BOTH projects.
- If permissions are revoked for the initiating user after the run starts, in-flight API calls may fail.

---

## Trigger Types

Triggers are configured in the coScene web UI, not via CLI. Listed here for context when debugging action runs.

| Trigger Type | Fires When | Configuration |
|---|---|---|
| File Upload | File uploaded matching glob pattern | Glob pattern, uploader filter (member/device), record label match |
| Device Collection Status | Manual or rule collection completes | Status filter (manual_complete, rule_complete) |
| Record Change | Label or custom field modified on a record | Label/field change conditions |
| Task Status Change | Task status field changes | Status value filter |
| Cron Schedule | Time-based schedule | 5-field cron syntax (minute hour dom month dow) |

**Key behavior:** Label changes alone do not retroactively trigger file-upload triggers. To re-trigger processing after a label change, upload a new file to the record.

---

## record.patch.json Convention

Actions can create or update records by writing structured output to `COS_OUTPUT_VOLUME`.

### Directory Structure

```
/cos/outputs/
└── records/
    ├── new-record-name/
    │   ├── output-file.jpg
    │   └── .cos/
    │       └── record.patch.json
    └── another-record/
        ├── result.csv
        └── .cos/
            └── record.patch.json
```

### record.patch.json Schema

```json
{
  "projectSlug": "target-project",
  "id": "uuid-for-update",
  "title": "Record Title",
  "description": "Optional description",
  "labels": ["label-1", "label-2"],
  "patch": [
    {"op": "replace", "path": "/title", "value": "New Title"},
    {"op": "add", "path": "/labels/-", "value": "new-label"},
    {"op": "remove", "path": "/labels/0"},
    {"op": "add", "path": "/files/path/to/file", "value": "../relative/path.jpg"}
  ]
}
```

**Operations:**
- **Create a new record:** Omit `id`, include `title`. Files in the same directory are uploaded to the new record.
- **Update an existing record:** Include `id`, use `patch` array with RFC 6902 JSON Patch operations.
- **Cross-project output:** Set `projectSlug` to direct the record to a different project.
- **File references:** Use relative paths from the record directory to files in `/cos/outputs`.

The platform automatically scans `/cos/outputs/records/` after action completion and processes each `record.patch.json` found.
