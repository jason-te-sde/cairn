# Benchmarks

Measured on an Apple M-series laptop, APFS, JDK 25. Every figure has the command that produced it.
The nightly workflow runs the same benchmarks on a hosted runner and keeps the output as an
artifact, without asserting on it.

| | |
| --- | --- |
| Tests | 537 (529 on every build; 8 benchmarks off by default) |
| Line / branch coverage | 86.8% / 80.0% |
| Hand-written Java | 11,186 lines main, 6,651 lines test, 112 files |
| Runtime dependencies | SLF4J. `cairn-core` and `cairn-codec` have none at all |
| Kernel throughput | 2,400,678 commands/s |
| Simulation | 14,402 steps/s, 113,685 invariant checks/s |
| Soak | 1,000 seeds, 3,166,609 invariant checks, 12,034 crashes, 2,495 crashes between a delivery and its acknowledgement, 12.7 s, zero violations |
| Log append, fsync per command | 364 entries/s |
| Log append, fsync per batch | 279,863 entries/s (15.1 MiB/s) |
| Log append, no fsync | 507,438 entries/s (27.3 MiB/s) |
| Recovery | 210,464 records/s |
| Snapshot | 9,466 round-trips/s; 4,851 bytes for 4 models, 24 versions, 7 artifacts |

```bash
mvn verify -Dcoverage                                         # tests and coverage

mvn install -DskipTests && mvn test -pl cairn-testkit -am \
    -Dtest=SoakTest -Dcairn.sim.seeds=1000 \
    -Dsurefire.failIfNoSpecifiedTests=false                   # soak

mvn test -Dcairn.bench=true \
    -Dtest='LogThroughputTest,ThroughputTest,KernelScalingTest' \
    -Dsurefire.failIfNoSpecifiedTests=false                   # every other number
```

## Durability modes

A durable write costs about 2.7 ms here, so `SYNC_EACH` is bounded by the disk and everything else
is bounded by the CPU, a factor of about 770. A registry sees a handful of publishes a day, so the
right setting is the slow one, and the other two exist for bulk imports and for benchmarks
measuring something else.

## The kernel's scaling limit

The kernel has a measured scaling limit, and it is not in the log. Every publish copies the version
map of the model it touches, so publishing N versions into one model is O(N²):

| Versions in one model | Publishes/s | Spread over 200 models |
| --- | --- | --- |
| 100 | 234,949 | |
| 1,000 | 65,074 | |
| 5,000 | 17,266 | |
| 10,000 | 9,169 | 43,040 |

A benchmark found this: a recovery measurement came back at three thousand records a second, the log
turned out to be fine, and the cost was here. The fix is a persistent sorted map with structural
sharing. It is not implemented, and [`design/0005-scope.md`](design/0005-scope.md) says why.
