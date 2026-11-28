# Run Directory Records, Permits, and Ledger Schemas

Type: data model; document types 1. Explicit versions include science disposition.json and ledger.v1 (version 1), development run.json, grant.json, candidate.json and disposition.json (version 2), launch.json (launch.v1), and job-stop.json (job-stop.v1).

The autonomy runtime records structured, append-only JSON and JSONL artifacts within dedicated state and cache directories for every run, capturing command lifecycles and closing checks defined in the [envelope protocol](envelope.md) alongside route configurations and proxy accounting defined in the [egress contract](egress.md). These records capture pre-launch environment provenance, real-time lifecycle transitions, egress accounting, released files, and closing research dispositions.

## XDG layout and run IDs

Run directories and transient scratch spaces follow the XDG Base Directory specification as resolved by `places(env)` in `python/src/autonomy/run.py` and `python/src/autonomy/analyst/launch.py`:

| Directory Type | Default Filesystem Location | Permissions | Purpose |
| --- | --- | --- | --- |
| **Config** | `$XDG_CONFIG_HOME/verifiably-autonomy` (`~/.config/verifiably-autonomy`) | `0755` | Route definitions under `routes/<name>.toml`. |
| **State (`runs`)** | `$XDG_STATE_HOME/verifiably-autonomy/runs/<run-id>/` | `0700` | Run artifacts for `autonomy run`. |
| **State (`analyst`)** | `$XDG_STATE_HOME/verifiably-autonomy/analyst/<run-id>/` | `0700` | Run artifacts for `autonomy analyst`. |
| **State (`command`)** | `$XDG_STATE_HOME/verifiably-autonomy/command/<run-id>/` | `0700` | Run artifacts for `autonomy command`. |
| **Cache (`scratch`)** | `$XDG_CACHE_HOME/verifiably-autonomy/scratch/<run-id>/` | `0700` | Actor scratch tmpfs for `autonomy run`. |
| **Cache (`analyst`)** | `$XDG_CACHE_HOME/verifiably-autonomy/analyst/<run-id>/scratch/` | `0700` | Subdirectories `agent`, `agent/bin`, `home`, `sessions`, `outputs`. |
| **Cache (`command`)** | `$XDG_CACHE_HOME/verifiably-autonomy/command/<run-id>/scratch/` | `0700` | Subdirectories `home` and `outputs`. |
| **Runtime** | `$XDG_RUNTIME_DIR/va/<run-id[:12]>/` | `0700` | Endpoint socket for `autonomy run`; uses first 12 hex digits of `run_id`. |

Every run is identified by `run_id`, a string of 32 lowercase hexadecimal characters generated via `secrets.token_hex(16)`. The runtime path uses `<run-id[:12]>` to guarantee socket paths remain well within the 107-byte `AF_UNIX` limit. `XDG_RUNTIME_DIR` must be an absolute path for `autonomy run` (`runtime-dir-unset`), but is unused by `analyst` and `command`.

A science allocation creates its application-owned state, cache and socket
parents as private directories. An existing runtime `va/` must be owned by the
caller and have mode `0700`. Admission serializes under `<state>/admission.lock`
through baseline capture. The private per-run `supervisor.lock` holds lifetime
ownership. Each state root defines one admission domain on the host.

For science, `run.json` records version, mode, run ID, canonical config path and
opening digest, executable, original operations root, deadline, lease and seal
timeout. A governed run also pins its allowance before registration. The
`allowance` object contains `campaign_id`, `member_id`, `grant_digest`, and
`storage` with the canonical directory path, device and inode. Recovery checks
that identity even if operator configuration has since changed.
The allocation event records the supervisor PID, boot ID and kernel
start ticks. `baseline.json` is an immutable version-1 snapshot containing tier,
permit, world identity and digests, written and mounted chain identities and
digests, actor arguments, sandbox settings, route metadata and lease. The
`written` and `mounts` objects key chain entries by ID. Each entry records role,
root, genesis and tip. Route metadata contains route name, file digest, upstream
and actor URL. Credential values and paths are excluded from route metadata.

The endpoint launch adapter writes a private `launch.json` naming the trusted
config, declared written chains and permit, socket paths, token path and lease
bounds. The 64-byte token is held in a separate mode-`0600` file. The launch
process waits at an exec barrier until `endpoint-starting` durably records its
PID, boot ID and start ticks. An accepted `session-open` event carries the
endpoint's session ID, original ledger path and opening basis.
The supervisor journals `proved` after the sandbox walk and probe, and
`actor-releasing` with the actor's PID, boot ID and start ticks before release.
`baseline-resolving` records the resolver's PID, boot ID and start ticks before
it can exec. `baseline-raced` records observed movement before the actor
could be released. Its `tips` map identifies written chains with measured
pre-claim movement. The closing check first verifies continuity, then exempts
only the prefixes through those tips while the actor was still held. An
unavailable opening heads read leaves the closing intervals eligible for
classification.
`close-start` records the first trigger. `seal-request` records dispatch,
and `sealed` carries a validated acknowledgement payload. A seal failure or
timeout is recorded as `seal-failed` or `seal-timeout`.

## Disposition record

The terminal verdict is written to `<run_dir>/disposition.json` by `run.write_disposition` in `python/src/autonomy/run.py`. It is a Version 1 record with schema:

```json
{
  "version": 1,
  "run": "0123456789abcdef0123456789abcdef",
  "disposition": "unwired",
  "findings": [
    {
      "code": "baseline-unavailable",
      "ref": "science",
      "message": "this build has no science reads or run endpoint yet"
    }
  ],
  "closed_at": "2026-11-05T12:00:00.000000Z",
  "members": {},
  "closing_heads": null
}
```

The disposition must be one of `"clean"`, `"unwired"`, or `"quarantined"`.
A science disposition groups verified member digests by written chain ID.
Its `closing_heads` holds the world tip and maps for written and mount tips
where available, or null when the original interval cannot be read.
Publication invariant: To ensure atomic publication without concurrent corruption or partial reads, the record is written to temporary path `<run_dir>/.disposition.json.<16-hex>.tmp` with mode `0600`, fsynced, hard-linked to `<run_dir>/disposition.json` via `os.link` (which fails if the target already exists), unlinked from the temporary path, and the directory is fsynced.
A science run uses the terminal exit after that directory sync, even if a
later report or diagnostic fails. A final sync failure leaves the linked
record available to `run close` and the original invocation exits 4 without
a closing report. Recovery recognizes the temporary name if it still links to
the same private inode at interruption. Admission and close use the same
terminal validation.

## Events log

The lifecycle event journal is maintained in `<run_dir>/events.jsonl` via `baseline.append_event` in `python/src/autonomy/baseline.py`. It is an append-only, line-delimited JSON log created with mode `0600` and fsynced after every entry. Every record carries `"event"` (string identifier) and `"at"` (RFC 3339 UTC timestamp):

| Event | Associated Fields | Command | Description |
| --- | --- | --- | --- |
| `allocated` | `run`, `scratch`, `release`, `inputs`, `denied`, toolchain details | `analyst`, `command` | Emitted immediately after run and scratch directories are created. |
| `unproven` | `code`, `path`, `message` | `analyst`, `command` | Emitted when pre-launch verification fails (`SandboxUnproven` or `EgressUnproven`). |
| `proved` | `walk_seconds` | `analyst`, `command` | Emitted when static checks, input walks, and sandbox probes succeed. |
| `egress-proxy` | `pid`, `start_time` | `analyst`, science `run` | Emitted when the egress proxy container starts. Science recovery also verifies the boot ID from the allocation before looking up a proxy PID. |
| `egress-ready` | none | `analyst` | Emitted when proxy acknowledges route configuration. |
| `proxy` | `pid` | `analyst` | Emitted recording proxy PID. |
| `egress-listening` | none | `analyst` | Emitted when proxy accepts listener socket in actor namespace. |
| `launched` | `child_pid`, `start_time`, `argv` | `analyst`, `command` | Emitted when sandbox gate releases child process execution. |
| `egress-closed` | `cause`, `last_seq` | `analyst` | Emitted on orderly proxy closure (`"close"`, `"lease"`, `"eof"`, `"term"`). |
| `egress-lost` | `cause` | `analyst` | Emitted when proxy crashes or closes unexpectedly. |
| `egress-close-timeout` | `timeout` | `analyst` | Emitted when proxy fails to shut down within timeout. |
| `report-unwritten` | `line` (`"run"` or `"closing"`) | all | Emitted when non-blocking `--report-fd` channel drops a line. |
| `closed` | exit codes, egress status, release counts, log hashes | `analyst`, `command` | Emitted when actor process exits and output release concludes. |

Science recovery preserves an incomplete final event and uses the complete
prefix to establish process identities. If those identities prove that the
writers have exited, the torn tail contributes a `read-unavailable` finding.
Recovery refuses an incomplete allocation identity when the possible writers
cannot be established.

## Epoch, walk, and release records

Toolchain provenance, filesystem walking reports, and output release digests are serialized as JSON:
- `<run_dir>/epoch.json`:
  - `autonomy analyst`: Captures toolchain environment versions:
    ```json
    {"model": "claude-3-5-sonnet-20241022", "thinking": "off", "pi": {"version": "1.1.0", "lock_sha256": "..."}, "node": "/usr/bin/node", "bwrap": "/usr/bin/bwrap", "rg": "/usr/bin/rg", "fd": "/usr/bin/fd"}
    ```
  - `autonomy command`: Records declared inputs, argument digests, executable path, and bwrap version:
    ```json
    {"inputs": [{"path": "/path/data", "kind": "directory", "sha256": "...", "files": 4, "bytes": 1024}], "argv": ["python3", "run.py"], "argv_sha256": "...", "executable": {"path": "/usr/bin/python3", "realpath": "/usr/bin/python3", "sha256": "..."}, "workdir": "/path/data", "bwrap": {"version": "0.11.0", "path": "/usr/bin/bwrap"}}
    ```
- `<run_dir>/walk.json` (`WalkReport.to_json`): Logs scanned trees, entry counts, skipped paths, scanning durations, and total denied inodes:
  ```json
  {"trees": [{"root": "/usr", "rules": ["submount", "alias"], "entries": 4200, "skipped": [], "seconds": 0.08}], "denied_inodes": 14, "seconds": 0.09}
  ```
- `<run_dir>/release.json` (`ReleaseReport.to_json`): Contains `released` list and `refused` list:
  ```json
  {"released": [{"path": "result.csv", "size": 1024, "sha256": "..."}], "refused": [{"path": "bad.sock", "reason": "socket"}]}
  ```

## Egress records and logs

Egress proxy transactions and execution logs are captured alongside run records:
- `<run_dir>/egress.jsonl`:
  - Per-request line:
    ```json
    {"at": "2026-11-05T12:00:00Z", "seq": 1, "method": "POST", "path": "/v1/messages", "query": "", "model": "claude-3-5-sonnet-20241022", "status": 200, "refused": null, "upstream_request_id": "req_123", "request_bytes": 512, "response_bytes": 1024, "forwarded": true, "ended": "complete"}
    ```
  - Closing line:
    ```json
    {"at": "2026-11-05T12:00:05Z", "closed": "close", "last_seq": 1}
    ```
- `<run_dir>/launcher.log`: Supervisor execution log, containing orchestration events and subprocess diagnostics.
- `<run_dir>/proxy.log`: Egress proxy standard error capture.
- `<run_dir>/stdout.log` and `<run_dir>/stderr.log`: Captured standard output and error for `autonomy command` (mode `0600`), whose byte sizes and SHA-256 digests are recorded on the `closed` event in `<run_dir>/events.jsonl`.

## Report-fd lines

When `--report-fd` is supplied, the supervisor writes newline-terminated JSON lines across `channel.LineChannel`:
- Opening line (emitted across all commands upon directory allocation):
  ```json
  {"run": "0123456789abcdef0123456789abcdef", "run_dir": "/path/to/state/runs/0123456789abcdef0123456789abcdef", "scratch": "/path/to/cache/scratch/0123456789abcdef0123456789abcdef"}
  ```
- Closing line:
  - `autonomy run`: `{"run": "<run-id>", "disposition": "clean" | "unwired" | "quarantined", "exit": 0 | 3 | 4}`
  - `autonomy analyst`: `{"run": "<run-id>", "exit": 0 | 3, "pi_exit": 0, "egress": "close", "released": 2, "refused": 0}`
  - `autonomy command`: `{"run": "<run-id>", "exit": 0 | 3, "command_exit": 0, "released": 1, "refused": 0}`

## Permits, tiers, and session ledger

Autonomy integrates with verifiable session ledgers via permissions and tier declarations:
- `Permit` (`python/src/autonomy/tiers.py`):
  Carries `kinds` (admitted record kinds), `act_families` (permitted write families), and `ungoverned` (boolean). `COMMAND_REACHABLE_FAMILIES = frozenset({"corpus-write", "run", "holdings"})`. `KIND_FAMILIES` maps 24 schema record kinds to write families:
  - Coordination and assertions: `project`, `question`, `hypothesis`, `topic`, `theme`, `task`, `decision`, `note`, `inclusion`, `proposition`, `source-assertion`, `assessment`, `analysis-spec`, `verification`, `dataset`, `source`, `retraction`, `instrument-certification`, `coreference-attestation`, `composite` (mapped to `corpus-write`).
  - Execution and holdings: `run` and `act-report` (mapped to `run` and `corpus-write`); `holdings-observation` (mapped to `holdings`).
  - Publication: `publication` and `publication-binding` (mapped to `publish`). The `"publish"` family is forbidden in unattended permits (`permit-unknown-family`).
- `Tier` (`python/src/autonomy/tiers.py`):
  - `REPORT_ONLY`: `name="report-only"`, empty routes and permit.
  - `COORDINATION`: `name="coordination"`, routes `ORDINARY_COORDINATION_KINDS = ("project", "question", "hypothesis", "topic", "theme", "task", "decision", "note", "inclusion")` to `"corpus-write"`; `inclusion` is a project's explicit placement of a shared view (coordination v4), written by `science include`.
  - `mints(routes)`: `name="mints"`, maps custom record kinds to reachable act families.
- `ledger.v1` JSONL lines (`python/src/autonomy/ledger.py`):
  - Each complete line must use canonical UTF-8 JSON with sorted keys, compact separators, literal Unicode and finite numbers. Duplicate keys or any other noncanonical encoding make the ledger unusable. An unterminated final line still marks the ledger incomplete.
  - `session-open`: `{"line": "session-open", "session": "<64-hex>", "actor": "session:<64-hex>", "permit": <Permit>, "world": {"store": "<64-hex>|none", "work": "<64-hex>|none"}, "at": "<timestamp>", "project": "<name>"}`
  - `invocation-open`: `{"line": "invocation-open", "invocation": "<32-hex>", "command": "<cmd>", "input_digest": "<64-hex>", "at": "<timestamp>"}`
  - `act`: `{"line": "act", "invocation": "<32-hex>", "intent": "<64-hex>", "entry": "<64-hex>", "corpus": "store"|"work", "records": ["<kind>"]}`
  - `select`: `{"line": "select", "invocation": "<32-hex>", "project": "<name>"}`
  - `invocation-close`: `{"line": "invocation-close", "invocation": "<32-hex>", "outcome": "committed"|"refused"|"failed"}`
  - `session-close`: `{"line": "session-close", "at": "<timestamp>"}`
- `RunEvidence` (`python/src/autonomy/evidence.py`):
  Evaluated at closing by `closing.close` (which delegates ledger and chain membership validation to `membership.classify`): `run_actor`, `tier_permit`, `baseline_available`, `ledger`, `chains`, `sealed`, `seal_timeout`, `orchestrator_lost`, `world_baseline`, `world_closing`, `mounts_baseline`, `mounts_closing`, `basis_open`, `basis_seal`, `later_ledgers`.

## Science command evidence

The operator reader in `autonomy.science_reads` captures `science heads` and
`science log` privately with one absolute executable and config path. Either
science handle variable makes these operator reads unavailable. Heads supplies
world and chain digests and pending transaction pairs. Each log page repeats
the chain selector, baseline tip and closing through-tip. The reader joins
the fragments before decoding and discards the interval if any page fails.
A structured refusal proving the baseline tip is off-chain yields
`chain-discontinuous`. A failed read or missing through-tip leaves the
interval unavailable.

The reader checks both ordered registration path/state surfaces before passing
their exact paths to the closing check. With an unusable ledger, an unambiguous
store transaction attributable to the act in progress yields `outcome-unknown`
for its intent, registration and any settlement without certifying membership.
Store ownership checks the decoded store identity as well as the location.
Independent foreign-entry and chain-discontinuity evidence still applies.

## Development run records

The development record helpers use the same run identifiers and durable
publication primitive as science. A development allocation uses only private
`<state>/runs/<id>` and `<cache>/scratch/<id>` directories. Its protected `supervisor.lock` spans
initialization and terminal publication. A separate `publication.lock` allows
stop and verdict publication to serialize independently of supervisor ownership.
Both are empty mode-`0600` files opened without following links. The supervisor
syncs the parent of each state and cache directory in the allocation path
before publishing the run identity.

`run.json`, `grant.json`, `candidate.json` and `disposition.json` are version 2
for both supervised and delegated runs; version 1 records are refused as
`development-run-invalid`. `run.json` records version, run ID, development mode,
timestamp, canonical repository and scratch paths, pinned base, task ref,
deadline, kernel `boot_id`, and `delegation` (`null` for supervised runs, or
`id`, `grant_digest` and `attempt`). Its exact SHA-256 binds the identity to
`grant.json`, which records `approval` (`"supervised-invocation"` or
`"delegation"`), `delegation` (`null`, or `id`, `grant_digest`, `storage`,
`attempt`, `start`, `repository`, `actor`, `ref`, `caller` and `bounds`), the
effective read-only and denied paths, stdio classes, resource limits, and
digests of the base bundle and the scratch walk. `limits.actor_storage_bytes`
and `limits.actor_storage_inodes` are the total for everything the actor can
write, scratch, `/tmp` and `/dev/shm` together. Route and allowance fields are
null for the model-free slice. The receiver memory limit counts virtual address
space per process. Preparation helpers use the same memory and temporary storage
limits.

The journal starts with an `allocated` event carrying run ID and mode.
The supervisor syncs `releasing` before opening the gate. It includes
`child_pid`, `start_time` in kernel ticks, `boot_id` and `grant_sha256`.
`launched` records the later observation of a gate write. `actor-ended`
carries `actor_exit`, `cause` (`exit`, `deadline` or `stop`),
`containment_proven`, and the `storage_bytes` and `storage_inodes` in use when
the actor ended. After an unclean verdict with containment proven,
`scratch-retained` carries the `files` and `bytes` copied to the recorded
scratch path and the `refused` count per reason, with the system's error where
there is one (`unopenable: No space left on device`). `scratch-unretained`
carries the `detail` when the copy could not start. An unclean run with
neither event has an incomplete copy or none. The host scratch directory is
empty from release until then, and stays empty after a clean run or a
supervisor lost before its verdict. The immutable, idempotent stop request in `stop.json`
contains version, run ID and `requested_at`. A stop or recovery command
returns the existing exit code for an already terminal run.

After confined validation, the supervisor can promote the exact staged
bytes to `candidate.bundle` and write `candidate.json`. The receipt records
version, run ID, mode, base, ref, tip, a zero actor exit, close time, and the
SHA-256 digests of `base.bundle`, `candidate.bundle` and `grant.json`.
Absent or failed transfer, invalid header, failed receiver checks and failed
artifact or receipt publication each produce a quarantine finding.
When the actor wrote a valid no-candidate declaration and no bundle, the
supervisor instead promotes the exact staged declaration bytes to
`no-candidate.json` in the run directory (`{"version": 1, "reason": ...}`).

A development `disposition.json` carries version, run ID, mode, disposition,
findings, close timestamp, grant digest, candidate receipt digest,
`no_candidate_sha256` and boolean `containment_proven`. A development
disposition is `clean`, `idle` (exit 5), `quarantined` or `unwired`; `idle`
never applies to science runs. `containment_proven` is `true` when no release was
recorded, when live supervision or same-boot recovery confirmed the namespace
ended, or when `run.json`'s `boot_id` differs from the live kernel boot ID;
otherwise it is `false`. `recover_run` compares `run.json`'s `boot_id` with the
current boot before reading `grant.json` or `events.jsonl`, so a power loss that
tore the journal still proves containment after reboot. A clean verdict requires
`containment_proven: true` and the matching version-2 run, grant, walk,
candidate receipt, base bundle, and candidate bundle bytes. An idle verdict
requires `containment_proven: true`, no findings, a null candidate digest, and the matching version-2 run, grant, walk, base bundle and
`no-candidate.json` bytes, whose SHA-256 is `no_candidate_sha256`. A clean,
quarantined or unwired record has a null `no_candidate_sha256`, and a
quarantined or unwired record has a null candidate digest. Only the verified
clean record makes the exact candidate eligible for acceptance.

The development opening report includes `mode`, `base`, `ref`,
`bundle_path` and `no_candidate_path` in addition to `run`, `run_dir`, and `scratch`. The closing
report adds `mode` to `run`, `disposition`, and `exit`. The durable verdict
is authoritative when reporting fails. If the supervisor left no disposition,
use `autonomy run close <id>` to recover the run and its evidence.

## Campaign allowance store

One owned 0600 SQLite database per campaign lives under the pinned private
allowance directory. Issue creates and syncs a complete database before
publishing its name exclusively and syncing its parent. Grant JSON has
`campaign_id`, `source`, `expires` (Unix seconds), `limits`, `tariff` and
`members`. Each member names its `caller`, `target`, `route_digest` and
`limits`. Limits count `attempts`, `input_tokens`, `output_tokens`,
`micro_usd` and `job_starts`. The tariff fields are `model`, `billing_mode`,
`context`, `output_cap`, `max_input_micro_usd_per_mtok` and
`output_micro_usd_per_mtok` and `rates_micro_usd_per_mtok` (actual input, output, cache_read, cache_write_5m and cache_write_1h prices).

Reservation, settlement, identity binding and revocation serialize under
SQLite immediate transactions with synchronous commits that also sync the
directory (`synchronous=EXTRA`). The effective
remaining units are the smaller of the campaign and member balances. Each
envelope's role and sequence or invocation/phase identify its reservation.
Repetition returns its recorded state. Settlement preserves the original
debit. An identical report or settlement can be redelivered after closure.

For an admitted model call, the transaction line in `egress.jsonl` records the
reserved micro-USD, provider message identifier, usage status and counts of
input, output, cache-read, five-minute cache-write and one-hour cache-write
tokens. Absent zero-cache fields in message_start count as zero. A complete
stream needs a message ID, known input and cumulative output, unambiguous cache
classes, and message_stop. Partial usage keeps known fields and leaves the
actual charge unknown. A lost settlement acknowledgement is recorded as
`settlement: "unacknowledged"`.

The host exports `member-history.v1` through `autonomy allowance reconcile
CAMPAIGN/MEMBER --conversation-id C --provider-session-id P`. For each sealed
envelope it reads the original ledger and includes the command, input digest,
ordered acts and close outcome. A mismatched member, incomplete ledger or
non-clean predecessor refuses the whole export.

An `allowance-exhausted` refusal includes the exhausted dimension. When the
host can read the balances it also returns remaining attempts, input tokens,
output tokens, micro-USD and job starts in both the HTTP refusal and request
receipt. A settled job's ledger reference must name the authenticated writer
session of its reservation. A foreign reference leaves the debit outstanding.

## Development delegation store

Model-free delegated development grants (`kind: "development-delegation.v1"`)
share the pinned private directory named in `<config>/allowance-storage.json`,
where `<config>` is always resolved from the account's password-database home
(`~/.config/verifiably-autonomy`), never from `HOME` or `XDG_CONFIG_HOME`.
Delegation IDs share one namespace with campaign IDs. Opening a campaign ID as
a delegation reports `delegation-missing`, and opening a delegation ID as a
campaign reports `allowance-missing`, without modifying the file.

An operator grant file at `<config>/delegations/NAME.json` (owned, mode `0600`)
contains `kind`, `delegation_id`, `source`, `expires` (Unix seconds),
`orchestrator` (`name` and systemd user service `unit`), `repositories`
(canonical absolute `path` and full canonical `refs/heads/…` `ref`), `actors`
(exact `argv` arrays), `limits` (`starts`, `deadline_seconds`, page-aligned
`writable_bytes`, `memory_bytes`, `tasks`) and `model` (`null`).

Under `<store>/.delegations.lock`, `issue` surveys existing `*.sqlite` files
(rolling back any interrupted rollback journal via `mode=rw`), refuses if the
unit already has a live grant or a held `<id>.lock`, refuses any existing
`<id>.sqlite`, publishes or reuses an empty mode-`0600` `<id>.lock`, and
publishes `<id>.sqlite` exclusively with `PRAGMA synchronous=EXTRA`. The grant
digest covers the canonical stored `grant_record.cfg` JSON.

Each start is serialized under `<id>.lock` and recorded in `delegation_start`
with its 1-based `ordinal`, unique `attempt`, unique `run`, `at`, `state`,
`cache`, `repository` name, `actor` name, `base`, `deadline`, caller `unit`,
`cgroup` and `invocation`, `allocated` flag, settled `outcome` (`clean`, `idle`,
`quarantined`, `unwired` or `not-allocated`) and `disposition_sha256`. Starts
are never returned. Closure in `grant_record.closed` is permanent (`expired`,
`revoked` or `containment`, first cause kept).

Settlement runs under `<id>.lock` (at start admission, and at `report` and
`revoke` when the lock is acquired within 1 s). For each unsettled start in
ordinal order, settlement kills and removes `<unit>/actor-<run>` (`wait=5.0`),
reads `disposition.json` from the recorded state and cache roots, settles a run
with a verdict to its disposition and digest (whether marked or unmarked),
settles an unmarked run with no verdict to `not-allocated`, and leaves a marked
run with no verdict (or missing/damaged roots) unsettled. Any actor cgroup that
will not empty or any verdict with `containment_proven: false` closes the grant
with `containment`. `report` emits `grant`, `grant_digest`, `storage`, `closed`,
`starts_left` and `starts` (reporting unsettled starts as `running` while
`<id>.lock` is held and `unfinished` when free, and listing any leftover run or
scratch directory for `not-allocated` starts). `revoke` commits `closed='revoked'`
before settling, then for an unfinished allocated start takes `publication.lock`,
records `stop.json` if no verdict exists, waits up to 16 s for the actor cgroup
to empty, and writes `cgroup.kill` when it does not.

## Observed independent child failure

During a research close, Science can publish a private `job-stop.json` before its durable seal. The record contains `version` (job-stop.v1), `session_id`, `invocation_id`, `phase`, `intent`, `seal_cause`, `observation` (independent-failure) and a nonzero integer `returncode`. The kernel observed the outer child exit and verified the immutable closure before the writer gate closed. The intent remains unfulfilled. The member report joins a private singly linked record to the authenticated writer, reserved job, unfulfilled intent and the cause in the durable authenticated seal. A missing seal or conflicting evidence leaves the result unknown.

## Member evidence report

`autonomy allowance report CAMPAIGN/MEMBER` reads private grant state, per-envelope Band projections and protected run evidence. Each envelope lists its disposition, first stop and seal causes, jobs and minted addresses, model receipts, and evidence file hashes. The top level gives original limits and expiry, remaining allowance, measured wall time, attempts, job starts, known cost and unknown reserved cost in integer micro-USD. Per-response Band claims must agree with the proxy and the stored settlement. A duplicated message ID, conflicting cache totals or partial stream prevents complete accounting. Original reservations continue to count against the grant.

After a verified replay, the host retains `readback.json` from the qualified Science fixture's detached operator read. The host selects its checked-out `tests/fixtures/analysis/demo.py` with `SCIENCE_READBACK_FIXTURE` and its SHA-256 with `SCIENCE_READBACK_SHA256`. The host uses the Science interpreter and executes the verified bytes. Both settings stay outside the actor environment. It binds the original run, assessment, verification, proposition and selected belief key to the prepared world and corpus. `scientific_outcome` carries this result independently of accounting completeness and envelope disposition. A verified inconclusive assessment can reproduce an analysis without establishing a directional effect. Missing readback keeps the scientific result open.

The report lists token usage by billing category, the campaign and member limits, and durable member reservations in their original units. It checks job-ledger and model billing evidence separately. Science records the bound proposition and queue class in a private `selection.json` at seal. A clean sealed selection with no eligible work or job reports `nothing needed`. Incomplete evidence retains a recovery decision. A paid-attempt refusal and a scientific refusal keep their own causes.

Science publishes a private `belief-read.json` before sealing a governed actor’s successful final read. Its session, proposition, assessment, verification and answer bind that actor observation to the detached readback. A verified scientific result remains visible when the actor omits the read or yields a question. A conflicting validated turn is retained beside the accepted projection and blocks complete accounting and resumption.
