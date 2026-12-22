# cairn

[![CI](https://github.com/jason-te-sde/cairn/actions/workflows/ci.yml/badge.svg)](https://github.com/jason-te-sde/cairn/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Javadoc](https://img.shields.io/badge/docs-javadoc-blue)](https://jason-te-sde.github.io/cairn/)

cairn is a model registry for Java. It stores immutable model versions with content-addressed
artifacts, lineage and deployment stages, and delivers its side effects, such as deleting an
artifact or announcing a new production version, exactly once.

Every registry rule lives in one pure function from a state and a command to a new state and a list
of effects, with no threads, clock, I/O or dependencies. One thread applies commands from a
checksummed log, so the served state can always be rebuilt from the log and compared by digest. A
seeded simulator checks twelve invariants after every step. The kernel is built to sit behind a
consensus protocol, but cairn does not include one.

## Features

- Immutable versions: republishing identical content is a retry, anything else is refused
- Content-addressed, reference-counted artifacts, hashed from the uploaded bytes
- Lineage: parents must exist and be live, and a version with live descendants cannot be deleted
- Stages (staging, production, archived, deprecated); promoting a version archives the incumbent in the same step
- Exactly-once effects through an ordered outbox, a retrying dispatcher and a deduplicating consumer
- Crash-recoverable log and snapshots, history queries (`state --at=N`) and a `verify` audit
- HTTP API and `cairnctl`, bearer tokens with a separate admin token, Prometheus metrics

## Quick start

With Docker:

```bash
docker compose up -d --wait
docker compose run --rm cairnctl status
```

Or with JDK 21+ and Maven 3.9+, run the demo script, which starts a server and drives it:

```bash
mvn package -DskipTests
./scripts/demo.sh
```

Part of its output:

```console
$ cairnctl ls fraud
VERSION          STAGE        ARTIFACT         LABELS
1.0.0            archived     sha256:cbe5a9d9c626 {auc=0.9131, owner=risk}
2.0.0            production   sha256:c985a2f040e9 {auc=0.9402}

$ cairnctl publish fraud@2.0.0 $V1          # same version, different bytes
cairnctl: immutable_version: fraud@2.0.0 already exists with artifact c985a2f040e9;
          a published version cannot be changed
exit 1

$ cairnctl verify
ok  served index 16 digest 030d4e28d7a4
    re-derived from the log: index 16 digest 030d4e28d7a4

$ kill -9 <the server>; start it again

$ cairnctl verify
ok  served index 16 digest 030d4e28d7a4
    re-derived from the log: index 16 digest 030d4e28d7a4
```

[`docs/tour.md`](docs/tour.md) has the full transcript. A server refuses to bind a non-loopback
address without a token, unless `--insecure` is passed; [`docs/operations.md`](docs/operations.md)
covers deployment.

To use the modules as a library, run `mvn install` and add the one you need. They are not on Maven
Central yet.

```xml
<dependency>
  <groupId>io.github.jason-te-sde</groupId>
  <artifactId>cairn-core</artifactId>
  <version>0.1.0</version>
</dependency>
```

```
cairn-core      the rules, as one pure function, no dependencies
cairn-codec     canonical encoding: one state, one byte string, no dependencies
cairn-store     crash-recoverable log, snapshots, content-addressed artifacts
cairn-effects   at-least-once delivery, at-most-once application
cairn-testkit   simulator, twelve invariants, a second implementation, the known flaws
cairn-server    HTTP server, metrics and cairnctl
```

## Performance

On an Apple M-series laptop, APFS, JDK 25:

| | |
| --- | --- |
| Kernel | 2,400,678 commands/s |
| Log append, fsync per command | 364 entries/s |
| Log append, fsync per batch | 279,863 entries/s |
| Soak, 1,000 seeds | 3,166,609 invariant checks in 12.7 s, zero violations |

Publishing into one model costs O(N²) in its version count: 9,169 publishes/s with 10,000 versions
in one model, against 43,040/s spread over 200 models. [`docs/benchmarks.md`](docs/benchmarks.md)
has the commands and the full table.

## Documentation

- [Architecture](docs/architecture.md): the pure kernel, the owning thread, the durability boundary
- [Testing](docs/testing.md): six test layers, the twelve invariants, defects the suite must catch
- [Operations](docs/operations.md): flags, alerts, disk sizing, backup and restore, upgrades
- [Benchmarks](docs/benchmarks.md) and a [tour of cairnctl](docs/tour.md)
- [Design notes](docs/design/), including what was kept and dropped from the registry cairn is derived from
- [API reference](https://jason-te-sde.github.io/cairn/), [changelog](CHANGELOG.md), [security](SECURITY.md)

## Limitations

- One process. There is no replication or consensus.
- Publishing into a single model slows as O(N²) in its version count.
- No TLS, encryption at rest, rate limiting or multi-tenancy ([scope](docs/design/0005-scope.md)).
- The HTTP layer is the JDK's thread-per-request server and has not been load tested.

## License

MIT
