# Architecture

## The layering, and why the arrows only point one way

```
cairn-server    HTTP, metrics, cairnctl · owns one thread, publishes immutable states
   │
   ├── cairn-effects   at-least-once delivery + at-most-once application
   │
   ├── cairn-store     command log, snapshots, content-addressed blobs
   │        │
   │        └── cairn-codec   canonical encoding · zero dependencies
   │                 │
   └─────────────────┴── cairn-core   the rules, as one pure function · zero dependencies

cairn-testkit   simulator, invariants, a second implementation, the known flaws
                (depends on core, codec, store, effects — depended on by nothing)
```

`cairn-core` has an empty dependency list, and that is enforcement rather than aspiration: there is
nothing on its compile path to reach a disk or a clock with. `cairn-codec` likewise. Everything that
can fail, block, or vary between runs lives above them.

## The one function

```java
Transition apply(Registry state, long index, Command command)
```

Five commands, and the state is one immutable value. No threads, no clock, no I/O, no randomness.
The timestamp and the actor arrive as arguments, which is what makes a replay produce the state that
log produced the first time — on any machine, on any JDK. `design/0001-pure-kernel.md` has the
argument and the measured cost.

## One thread owns the kernel

```mermaid
flowchart TB
    subgraph client["client"]
        CTL["cairnctl"]
        CURL["HTTP / curl"]
    end

    subgraph server["cairn-server · one process"]
        HTTP["HTTP threads<br/><i>reads take one reference</i>"]
        OWNER["<b>cairn-kernel thread</b><br/>append · fsync · apply · drain"]
        STATE[("state<br/><i>volatile, immutable</i>")]
    end

    subgraph core["cairn-core · pure"]
        K["Kernel.apply<br/><i>no threads · no clock · no I/O · no deps</i>"]
    end

    LOG["cairn-store<br/><i>segmented · checksummed · append-only</i>"]
    BLOB["cairn-store<br/><i>content-addressed artifacts</i>"]
    OUT["outbox<br/><i>in the state, sequenced</i>"]
    WORLD["consumer<br/><i>collector · events · caches</i>"]

    CTL --> HTTP
    CURL --> HTTP
    HTTP -- "writes: submit" --> OWNER
    HTTP -- "reads: no lock" --> STATE
    HTTP -- "uploads: hash while writing" --> BLOB
    OWNER -- "persist, then apply" --> LOG
    OWNER -- "state, command" --> K
    K -- "new state + effects" --> STATE
    STATE --> OUT
    OWNER -- "deliver in order" --> WORLD
    WORLD -- "AckEffects, through the log" --> OWNER
```

The same, as threads:

```
       HTTP threads                 cairn-kernel (one)              cairn-dispatch (timer)
            │                              │                                │
  read ─────┼──► state (volatile) ◄────────┤                                │
            │                              │                                │
  write ────┼──► submit ───────────────────►│ append ─► fsync ─► apply       │
            │                              │      │                         │
            │                              │      └─► publish new state     │
            │                              │      └─► drain the outbox ◄────┘ every 2s
  upload ───┼──► blob store (hashing) ──► submit IngestBlob
```

Nothing in the kernel takes a lock, because nothing else touches it. Every command becomes a task on
one single-threaded executor, and each command publishes a new immutable `Registry` through a
`volatile` field.

**Reads do not go through that thread at all.** A reader takes one reference and holds a whole
consistent registry for as long as it likes. There is no such thing here as observing a half-applied
command, because there is no value that represents one. `EngineTest.readsAreLockFreeAndNeverSeeAHalfAppliedCommand`
drives writes and reads concurrently and asserts no reader ever sees two production versions.

**The dispatcher runs on the same thread**, after each command and on a timer. That is not a
performance choice — it is how the re-entrancy is avoided. A dispatcher on another thread would have
to propose its acknowledgement back through the queue, and a proposal made from inside a queued task
would deadlock on itself.

**Uploads happen off that thread.** An upload is I/O that can take minutes, so the bytes are
streamed to the blob store and hashed on the caller's thread, and only then is `IngestBlob`
proposed. The ordering is the contract: the registry never learns about an artifact that is not
already on disk and verified.

## The durability boundary

```
append ──► fsync ──► apply ──► answer the caller
```

Under `SYNC_EACH`, a command this sequence has answered for is a command that survives a power
loss. That ordering is stated in one place — `Engine.applyOnOwningThread` — rather than being a
thing to remember at each call site.

Recovery is the mirror image: load the newest snapshot that passes its checksum, then replay the
log above it. It is a fold over a pure function, twenty lines in `Recovery.open`, and it is the
*same* code that answers `cairnctl state --at=N`. There is no second implementation of "reconstruct
the state" to disagree with the first.

Two conditions abort rather than recover, and the distinction matters:

| | |
| --- | --- |
| A damaged record at the **tail** of the log | truncated. Nothing was acknowledged past it. |
| A gap between the snapshot and the log | **refuses to start.** Records that were acknowledged are gone, and serving a registry that skipped them silently is worse than an outage. |

`Recovery.checkpoint` is the only place the snapshot-then-discard ordering is written down. A crash
between the two leaves a durable snapshot and a log that still holds records below it, which is
harmless because applying an already-applied index is a no-op. A crash between them in the other
order is unrecoverable, which is why they are not two calls at each site that needs them.

## The path of a publish

```
client                server              log      kernel        outbox     dispatcher    world
  │  PUT /v1/artifacts   │                  │         │             │            │          │
  ├─────────────────────►│ stream + SHA-256 │         │             │            │          │
  │                      ├─ write, verify ──┤         │             │            │          │
  │                      ├─ IngestBlob ────►├─ fsync ─►             │            │          │
  │  ◄─── 201 digest ────┤                  │         │             │            │          │
  │  POST .../versions/v │                  │         │             │            │          │
  ├─────────────────────►├─ PublishVersion ─►├─ fsync ─►  apply      │            │          │
  │                      │                  │         ├─ effect #1 ─►            │          │
  │  ◄─── 201 version ───┤                  │         │             │            │          │
  │                      │                  │         │             ├─ deliver ──┼─────────►│
  │                      │                  │         │             │            ├─ Ack ───►│
  │                      │                  ├─ AckEffects ─► apply ─┤ (pruned)   │          │
```

The client's 201 arrives before delivery, on purpose: a publish is durable and answered as soon as
the log has it. Delivery is a separate activity that can fall behind without the write path
noticing, and the depth of that lag is the metric to watch.

## Where each guarantee lives

| Guarantee | Enforced by | Checked by |
| --- | --- | --- |
| A version's artifact never changes | `Kernel.publish` refuses a differing republish | I2, over the whole history of a run |
| At most one production version | promotion demotes the incumbent in one transition | I5, after every step |
| No dangling artifact | reference counting, and `Blob`'s constructor | I3, I4, recounted from scratch |
| No dangling provenance | `HAS_DESCENDANTS`, and tombstones are permanent | I9 |
| A rejection changes nothing | the kernel returns a state rather than mutating one | I10 |
| A duplicate log entry is a no-op | `Kernel.apply` is idempotent in the index | injected by the simulator |
| Exactly-once effects | dispatcher retries; consumer deduplicates on a watermark | I7, across injected crashes |
| Bytes match their digest | `BlobStore` hashes while writing | I11 |
| The outside world ends up agreeing | ordered delivery from a contiguous outbox | I12, once delivery catches up |
| The state is what the log says | canonical encoding | `cairnctl verify` |

## What it does

| | Notes |
| --- | --- |
| Immutable versions | the artifact, parents and labels never change. A republish with identical content is an accepted retry; anything different is refused |
| Content-addressed artifacts | the digest is computed from the bytes while writing, never taken from the caller |
| Reference counting | an artifact is stored once however many versions point at it, and collected when the last live reference goes |
| Lineage | every declared ancestor must exist and be live; a version with live descendants cannot be deleted, so provenance never dangles |
| Stages | `STAGING → PRODUCTION → ARCHIVED / DEPRECATED`, as a relation rather than conditionals. Promotion demotes the incumbent in the same transition |
| Exactly-once effects | ordered outbox, retrying dispatcher, deduplicating consumer |
| Idempotence in the log index | applying an entry twice is a no-op, so no driver has to be careful |
| Crash-recoverable log | checksummed, append-only, torn tails survivable, prefix released after a snapshot |
| Snapshots | written atomically; a damaged one is skipped in favour of an older one rather than refusing to start |
| Time travel | `state --at=N` reconstructs any point in history, through the same code path recovery uses |
| Integrity audit | `verify` re-derives everything from the log and compares by canonical digest |

The parts that are about being run rather than about correctness:

| | Notes |
| --- | --- |
| Bearer tokens | with a separate admin token, because ejecting what is in production is not the same privilege as publishing something nobody uses yet |
| Secure by default | a non-loopback bind without a token is refused unless `--insecure` |
| Prometheus metrics | including `cairn_outbox_depth`, the number that reveals a registry drifting away from the world while every other metric looks fine |
| `/healthz` and `/readyz` | which answer different questions |
| A container image | built by CI, then driven through a real publish, a promote, a read-back, a refused republish, and a `SIGKILL` restart that has to come back with the same state digest |
| An effect log | delivered effects as JSON lines with their sequence numbers: a queue any consumer can tail and deduplicate against |
| `fsck` | reports orphaned artifacts and deletes nothing, because a sweep that deleted whatever it could not find a reference for would race every upload in flight |

Not implemented, on purpose: consensus (this is the state machine, not the protocol; it is designed
to sit behind one), a persistent sorted map, outbox backpressure, semantic version ordering,
multi-tenancy, TLS, rate limiting, encryption at rest. [`design/0005-scope.md`](design/0005-scope.md)
gives the reasoning for each, and names what was deliberately not taken from the system this
project is derived from.

## Reading the code

Half an hour, in this order:

| File | Why |
| --- | --- |
| `core/Kernel.java` | the one function; every rule is in it |
| `core/Effect.java` | why side effects are values here rather than statements |
| `core/Blob.java` | reference counting, and the field a simulation forced into existence |
| `codec/Codec.java` | why one state has exactly one byte string |
| `effects/Dispatcher.java` | the half of exactly-once the registry owns |
| `effects/IdempotentSink.java` | the other half, in four lines |
| `store/Recovery.java` | startup, and the ordering that makes a checkpoint safe |
| `server/Engine.java` | one thread, and why the dispatcher runs on it |
| `testkit/Invariants.java` | the twelve properties, as executable checks |
| `testkit/Simulator.java` | what is injected, and what is deliberately not modelled |
| `testkit/ColonCodec.java` | the record format this project replaces, runnable |
