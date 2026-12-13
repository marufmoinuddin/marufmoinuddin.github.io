---
layout: post
title: "Point-in-Time Recovery on a Patroni Cluster: Patroni Erases Your Recovery Target"
date: 2026-12-13
category: PostgreSQL
tags: [postgresql, patroni, pgbackrest, pitr, disaster-recovery, backup, restore]
excerpt: "pgBackRest writes recovery_target_time, you start Patroni, and the node replays everything to the end of the WAL. Two failed restores, the order that works, and a measured full-cluster PITR in under two minutes."
read_time: 7
---

# Point-in-Time Recovery on a Patroni Cluster: Patroni Erases Your Recovery Target

A point-in-time restore with pgBackRest is two commands on a plain PostgreSQL server: `pgbackrest restore --type=time --target=...` and start PostgreSQL. On a Patroni cluster the second command is where it goes wrong.

The lab: a three-node cluster (PostgreSQL 18, Patroni 4.1.5, 215 MB of data, `synchronous_mode: quorum`), a backup node with pgBackRest, and a test table: **10 rows** written before the target time, **5 rows** after it. A correct restore has the 10 and not the 5.

## Attempt 1: start Patroni on the restored directory

`pgbackrest restore` wrote `recovery_target_time` and `recovery_target_action` into the data directory. Patroni started on it, and **rewrote the recovery settings itself** — the target was gone. The node replayed all archived WAL to the end. All 15 rows were there. The restore had "worked" and had ignored the one thing it was for.

## Attempt 2: stop the cluster, but leave the helper timers running

Stopping Patroni on every node is not enough if `patroni-self-heal.timer` is running. A member that was stopped by hand stays in etcd as `stopped` for up to the TTL (20 s), and the timer restarts the local Patroni when it sees that. On one node it started Patroni on old data, which became Leader on a new timeline.

## The order that works

```bash
# 1. on every DB node: stop the helper timers, then Patroni (replicas first, leader last)
systemctl stop patroni-self-heal.timer cluster-health.timer
systemctl stop patroni

# 2. on one node (the "restore node"): drop the cluster's state from etcd
printf 'pgcluster\nYes I am aware\n' | patronictl -c /etc/patroni/patroni.yml remove pgcluster

# 3. on the restore node: replace the data directory with the restored copy
#    (pgbackrest restore runs on the node that receives the data, not on the backup node)
D=/var/lib/pgsql/18/data/pgcluster
rm -rf $D
sudo -u postgres pgbackrest --stanza=pgcluster --type=time \
  --target="2026-12-13 03:35:15-05" --target-action=promote restore

# 4. recover WITHOUT Patroni, so that the target is honoured
sudo -u postgres /usr/pgsql-18/bin/pg_ctl -D $D -o "-c archive_mode=off -c synchronous_standby_names=''" start
until [ "$(sudo -u postgres psql -X -Atc 'select pg_is_in_recovery()')" = f ]; do sleep 3; done
sudo -u postgres psql -Atc "select count(*) from pitr_marker"     # check: the rows you expect
sudo -u postgres /usr/pgsql-18/bin/pg_ctl -D $D -m fast stop

# 5. start Patroni on the restore node: data present, no cluster in etcd, so it becomes Leader (new timeline)
systemctl start patroni

# 6. on every other node: delete the old data directory and start Patroni (it clones from the new leader)
rm -rf $D && systemctl start patroni

# 7. helpers back on, fresh full backup, archive check
systemctl start patroni-self-heal.timer cluster-health.timer        # every DB node
sudo -iu postgres pgbackrest --stanza=pgcluster --type=full backup  # backup node
sudo -iu postgres pgbackrest --stanza=pgcluster check
```

Two details cost time in the lab:

- **Do not start the recovery with `pg_ctl -w`.** In the lab a restore script that used it hung for more than two minutes. Start without `-w` and poll `pg_is_in_recovery()` with psql.
- **The recovery start uses `archive_mode=off` and an empty `synchronous_standby_names`**, so the temporary instance neither archives into the live repository nor waits for standbys.

## What it measured

- `pgbackrest restore` of the 215 MB database: 6 s. A fresh full backup afterwards: 16 s.
- From stopping the last Patroni to three streaming nodes: **under 2 minutes**.
- After the restore the 10 rows before the target were present and the 5 after it were gone. pgpool needed nothing; its three backends returned to `up` by themselves.

## Look before you leap

If you only need to see the data as it was, restore into a scratch directory on a replica, start it on a private port and query it — the cluster is untouched. A restore of the whole cluster loses every row written after the target; decide the target first and stop the application. And if a node is merely broken or behind, none of this applies: `patronictl reinit` rebuilt a replica in 12 s.

## What this does not show

One lab, one database of 215 MB, one run of each variant. Restoring after losing etcd quorum, and package upgrades around a restore, were not run. The cluster-level context (timings, helpers, the other failure modes) is in [the complete Patroni + pgpool-II guide](/blog/2026/08/postgresql-ha-patroni-pgpool-complete-guide/) (§10, §14).
