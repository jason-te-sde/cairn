# A tour of cairnctl

Every line below is copied from a run of [`scripts/demo.sh`](../scripts/demo.sh), not written by
hand; the nightly workflow runs the script so that a change that breaks it fails there. Some
commands' output is cut short, and the publishing user's name is replaced with `<user>`.

```bash
mvn package -DskipTests
./scripts/demo.sh
```

```console
$ cairnctl put embeddings.bin
sha256:59315d59c38e4ec253e5d2810b6fff7dcd532165d7a0ebae7fe669c9f4f2f081

$ cairnctl publish fraud@1.0.0 $V1 --parent=embeddings@1.0.0 --label=auc=0.9131
fraud@1.0.0
  artifact    sha256:cbe5a9d9c626a5cc7789c0e6e60ec4727037ce10970034cd2502d95c8d9816fc
  stage       staging                      # publishing never puts a version into production
  published   <user> at 1789120581022
  parents     embeddings@1.0.0
  auc         0.9131
  owner       risk

$ cairnctl stage fraud@2.0.0 production     # the incumbent is archived in the same command
fraud@2.0.0
  stage       production

$ cairnctl ls fraud
VERSION          STAGE        ARTIFACT         LABELS
1.0.0            archived     sha256:cbe5a9d9c626 {auc=0.9131, owner=risk}
2.0.0            production   sha256:c985a2f040e9 {auc=0.9402}

$ cairnctl lineage fraud@2.0.0
fraud@2.0.0
  ├─ embeddings@1.0.0  sha256:59315d59c38e  staging
  └─ fraud@1.0.0       sha256:cbe5a9d9c626  archived

$ cairnctl publish fraud@2.0.0 $V1          # same version, different bytes
cairnctl: immutable_version: fraud@2.0.0 already exists with artifact c985a2f040e9;
          a published version cannot be changed
exit 1

$ cairnctl rm fraud@2.0.0                   # it is in production
cairnctl: production_version: fraud@2.0.0 is in production; archive or deprecate it first
exit 1

$ cairnctl rm embeddings@1.0.0              # two live versions descend from it
cairnctl: has_descendants: embeddings@1.0.0 is declared as a parent by fraud@1.0.0;
          deleting it would leave that lineage dangling
exit 1

$ cairnctl verify
ok  served index 16 digest 030d4e28d7a4
    re-derived from the log: index 16 digest 030d4e28d7a4

$ kill -9 <the server>; start it again

$ cairnctl verify
ok  served index 16 digest 030d4e28d7a4
    re-derived from the log: index 16 digest 030d4e28d7a4
```

That last pair is the point of the whole design. `verify` re-derives the entire registry from the
log and compares it to what is being served, by canonical digest. After a `kill -9`, with no clean
shutdown, it is the same twelve hex characters.

Run the script yourself and you will get a different digest, because a publish records the wall
clock it was given and that is part of the state. What reproduces is not the number: it is that the
two numbers are equal, before and after the crash.

```console
$ cairnctl state --at=6                     # the registry as it was six commands ago
at log index 6, state e8c70bdb4aec
  embeddings               1 live, production -
  fraud                    1 live, production -

$ tail -3 effects.jsonl
{"sequence":6,"type":"stage_changed","ref":"fraud@1.0.0","from":"production","to":"archived",...}
{"sequence":7,"type":"stage_changed","ref":"fraud@2.0.0","from":"staging","to":"production",...}
{"sequence":8,"type":"production_changed","model":"fraud","production":"2.0.0"}
```

The demotion arrives before the promotion. That ordering is guaranteed rather than incidental, which
is why a serving tier replaying this stream never holds two production versions, not even for one
message.
