# RFC-0011 — Authenticated remote execution and distributed task dispatch

- **Status:** draft
- **Author:** SystemDesignInstall (draft prepared for Architecture Review)
- **Date:** 2026-12-06
- **Supersedes:** none; extends the remote-worker deferral in RFC-0003
- **Protected surfaces touched:** Engine Execution (engine/**), Capability API and cross-language schemas (schemas/**), Artifact Format (core/artifacts/** only if a reviewed ingestion/recovery change is required)

## Summary

Extend the existing Processing Engine with authenticated remote WorkerExecutor implementations. Preserve Scene, canonical observations, task DAG semantics, immutable artifacts, capability-based dispatch and one authoritative project database. Independent tasks may run on different enrolled computers. No pooled GPU memory, distributed bundle adjustment, or arbitrary shell execution is implied. This is a draft, not permission to change protected paths or to deploy network services.

## Motivation

Local reconstruction workers cannot exploit a second workstation. A disconnected remote worker may continue computing after reassignment, so accepting its late result could corrupt the task lineage. Existing RFC-0003 explicitly defers remote workers; ADR-011/012 establish local isolation and IPC, not network trust. Experimental implementation PR SystemDesignInstall/3ddotcloude#35 has attempt fencing, decoded-event admission and a framing prototype. Its Windows/Linux build matrix passed, but the Constitution gate correctly rejected the unratified protected changes. Do not waive that gate or cite unrelated ratified RFCs.

## Design

### Authority and task lifecycle

Scheduler remains sole allocator and retry/cancellation authority (RFC-0003, ADR-020, ADR-038). RemoteExecutor implements WorkerExecutor; a worker never writes project.db and cannot independently allocate or requeue work. The initial integration supports one task per remote executor. Subsequent multi-executor dispatch requires explicit co-running resource reservation and dependency tests; a heterogeneous fleet must not advertise a fictional combined resource profile. Existing six task states and recoverable-only retry policy remain. A controller restart resumes persisted task state through existing reconciliation; it must not resume a stale live lease.

### Identity, leases, replay

Each attempt carries controller epoch (fresh globally unique UUID per controller incarnation/identity namespace), task UUID, enrolled worker UUID, and nonzero monotonically increasing generation. All remote events and transfers are scoped to that identity. Admission and publication are serialized under controller ownership; old generations, expired leases, revoked tasks, wrong peer identities, duplicate events and mismatched versions are rejected. Deadlines use controller steady clock, not a worker timestamp. Heartbeats renew only the current authenticated lease, bounded by configured TTL. An explicit overall attempt duration/resource policy prevents indefinite renewal. Expiration yields existing recoverable worker failure; retry is decided by Scheduler. Cancellation revokes admission even if remote computation cannot be stopped immediately.

### Transport and typed payloads

First implementation proposal: mutually authenticated TLS 1.3 using a maintained dependency, with explicit controller/agent enrollment, certificate identity binding, rotation and revocation. No unauthenticated listener, automatic trust, or arbitrary remote command execution. LAN deployment is opt-in. Credentials never enter project metadata or logs. Review TLS library and licensing before dependency registration.

Keep local WorkerMessage protobuf and stdio framing unchanged behind each agent. Separate versioned remote envelope contains attempt identity, event sequence and typed body. Prototype SPRE uses little-endian u32 body length, magic SPRE, version, kind, u64 generation and sequence, three bounded ASCII IDs and opaque body (1 MiB maximum body); final wire format remains subject to review. Parse lengths before allocation, impose absolute read/write deadlines, bound queues and message rates. Prefer a typed Protobuf body using existing worker messages where semantics match. Reject envelope/body kind mismatch, wrong task or worker identity, invalid progress, unsupported directions, and malformed terminal metadata before state transitions. Do not trust remote path strings or verification flags. Define explicit remote task submission, acceptance, heartbeat, cancel acknowledgement, completion, failure and transport-loss semantics before transport release. No remote artifact publication through unvalidated progress events.

### Artifact transfer and publication

Only content hashes and typed metadata cross the task boundary (ADR-008/009/010, RFC-0008). Controller authorizes reads of declared inputs and writes of attempt-scoped staging only. Inputs materialized by digest on agents; large files transferred independently of control frames in bounded chunks with quotas, size checks and complete SHA-256 verification. Agent has no access to controller filesystem paths, SQLite or CAS write credentials. Map opaque transfer IDs to controller-owned staging paths; never follow agent-supplied absolute paths or symlinks. Validate size, hash, canonical manifest, output contract and attempt identity before publication. Bind verification to exact staged bytes and completion identity, not a boolean from the peer. Stage all outputs, then recheck lease and commit under single-owner coordination; only then emit verified artifact events and terminal completion. CAS objects are immutable; task completion requires durable reconciliation of CAS refs and task/run state. A crash between admission, CAS insertion and database commit must yield a recoverable, auditable state with no false succeeded task. Exactly-once computation is not promised; at-most-once accepted terminal outcome and safe idempotent CAS reuse are required.

### Capabilities and reproducibility

Agents announce protocol version, stable identity, adapter versions, capabilities and measured CPU/RAM/GPU/VRAM/disk limits. Validate all values, reserve only per-host capacity, and dispatch allowlisted typed tasks with immutable configuration. Preserve producer and execution provenance, including actual worker hardware and backend build identity. Existing deterministic cache rules remain; do not share cache entries across incompatible producer/environment identities. AMD OpenCL/HIP, CUDA and CPU are independent capabilities verified by probes, not assumed from GPU brand. Parallelize independent DAG tasks (e.g. distinct reconstruction sessions or supported per-image stages); global geometry fusion and validation remain controller-coordinated. A single COLMAP solve is not automatically distributed.

## Compatibility

No changes to local WorkerMessage, existing project format, Scene or algorithm-native geometry ownership in the first increment. Existing local workers remain the default. Network feature is opt-in and version-negotiated; unknown versions fail closed. Any required schema migration, dependency change, cache-key version or persisted recovery record needs explicit reviewed design before implementation. Existing protected PR #35 stays draft until this RFC is reviewed and ratified; its prototype is subject to revision, not a normative contract.

## Alternatives

- Shared writable project directory / SQLite over SMB: rejected; violates single-writer and artifact ownership boundaries.
- New standalone scheduler: rejected; duplicates state/retry/cache semantics.
- Plain TCP on trusted LAN: rejected; LAN presence is not authentication.
- Arbitrary command dispatch: rejected; typed allowlisted adapter operations only.
- Existing stdio workers over an authenticated agent bridge: preferred initial direction; preserves adapter isolation. Evaluate a standard typed RPC transport versus the SPRE prototype before freezing the wire.

## Open Questions

1. Final TLS transport, credential lifecycle and dependency approval.
2. Final envelope schema, strict parser behavior, reconnect/sequence policy and maximum frame/file/chunk budgets.
3. Atomic terminal publication/recovery protocol using existing CAS and project database; interaction with RFC-0010 draft.
4. Scheduler multi-executor reservation and per-worker cache/environment compatibility.
5. Versioned resource probes on AMD/Windows, Linux and heterogeneous hosts; cancellation of native subprocess trees.
6. Which deterministic reconstruction stages can be partitioned without compromising accuracy and reproducibility?

## Impact

Implementation gates (all required before claiming a usable LAN cluster):
1. Architecture Review and ratification; no change-control bypass. Review PR #35 prototype.
2. Typed payload validation and authenticated transport tests: malformed length/body, version mismatch, wrong peer, replay, stale epoch, certificate rejection, bounded queues and absolute deadlines.
3. Two local mock agents: controller-issued attempts, heartbeat expiry, reassignment, cancel, late results, no duplicate terminal state.
4. Artifact integration: corrupted/truncated bytes, wrong digest, wrong manifest/type, path traversal, quota/disk failure, crash at every publication boundary, restart and retry.
5. Real two-host Windows LAN smoke test with independent allowlisted tasks; disconnect/reconnect, cancellation, controller restart, actual artifact hashes and hardware provenance.
6. Real photogrammetry benchmark with identical dataset/configuration, one vs two hosts, elapsed time, registered images, quality/residual checks, peak RAM/VRAM and network traffic. No speedup claim before evidence.

Affected modules: engine/workers, scheduler/resource selection, CAS boundary, schemas, CLI, eventual cluster GUI; tests and documentation. No production networking or distributed reconstruction has been validated yet. Architecture Board approval and ratification are explicitly pending.
