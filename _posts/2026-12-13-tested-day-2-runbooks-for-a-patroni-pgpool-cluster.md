---
layout: post
title: "Tested Day-2 Runbooks for a Patroni + pgpool-II Cluster: Six Things the Lab Taught Us"
date: 2026-12-13
category: PostgreSQL
tags: [postgresql, patroni, etcd, pgpool-ii, operations, runbooks, maintenance]
excerpt: "A rolling restart under write load, an etcd member replacement, password and certificate rotation, a rebuilt replica. Each was run on a real three-node cluster with a number attached, and each one had a surprise."
read_time: 8
---

# Tested Day-2 Runbooks for a Patroni + pgpool-II Cluster: Six Things the Lab Taught Us

Operations guides are usually written from knowledge. These were written from a lab: a three-node cluster (PostgreSQL 18, Patroni 4.1.5, etcd 3.5, pgpool-II 4.7.3, pgBackRest, TLS on, 4 vCPU / 4 GB nodes, a 215 MB database) where each procedure was run and timed. Where a procedure did not behave as the documentation implied, the runbook changed.

## What was run and what it measured

| Procedure | Result |
|-----------|--------|
| Replica rebuild with `patronictl reinit` | 12 s |
| Replica rebuild by wiping the data directory and restarting Patroni | 6 s |
| Replace an etcd member | etcd healthy after 11 s; Patroni back about 15 s later |
| Rolling restart of all three nodes (parameter change), 5 writes/s | 308 acknowledged, 27 failed attempts, longest gap 6.9 s |
| Rolling restart of the three pgpool nodes, VIP holder last | 3 failed of 109 probes |
| Planned switchover | about 3.5 s (16 of 230 attempts failed) |
| Full-cluster point-in-time restore | under 2 minutes |
| Restore test (scratch restore of the latest backup) | 15 s on a replica, 10 s on the backup node |
| Replication-password, `postgres`-password and application-role rotation | worked; see thing 6 |
| Leaf TLS certificate rotation | worked; see thing 5 |

## Six things to know before the first maintenance window

**1. A bootstrap playbook is not a change tool.** The playbook that writes Patroni's configuration refuses to run on a node that already has Patroni. Cluster-wide settings are changed with `patronictl edit-config`, node-local ones in `/etc/patroni/patroni.yml` followed by `patronictl reload`. Re-running the playbook would not apply anything.

**2. The self-heal timer restarts a Patroni you stopped by hand.** A stopped member stays in etcd as `stopped` for up to the 20 s TTL, and the self-heal timer restarts the local Patroni when it sees that. Stop `patroni-self-heal.timer` and `cluster-health.timer` before maintenance that stops Patroni, and start them after.

**3. Stopping etcd stops the local Patroni and PostgreSQL.** The unit has `Requires=etcd.service`. Do etcd work on a replica first, never on the leader. The replacement of an etcd member was done by hand (remove, wipe, add with `--initial-cluster-state existing`): the etcd playbook renders `new` whenever the data directory is missing, so it cannot join a replacement to a running cluster.

**4. Patroni erases `recovery_target_*`.** A point-in-time restore that goes straight to Patroni replays to the end of the WAL and ignores the target. Recover under plain `pg_ctl` first. The whole procedure is in [its own post](/blog/2026/12/pitr-on-a-patroni-cluster-patroni-erases-your-recovery-target/).

**5. pgpool does not re-read its TLS certificate on reload.** After rotating leaf certificates, `patronictl reload` is enough for Patroni and PostgreSQL, but pgpool serves the new certificate only after a restart. Restart the three pgpool nodes one at a time, the VIP holder last (3 failed of 109 probes in the lab).

**6. A client password lives in two places.** PostgreSQL holds the verifier; every pgpool node holds a copy in `pool_passwd`. Rotating the `postgres` role or an application role means changing both, then `pcp_reload_config`. In the lab a login as `postgres` through the VIP failed until `pool_passwd` was updated. Role passwords set at bootstrap are not changed by editing the configuration later; use `ALTER ROLE` and update the Patroni configuration of the replication user on every node.

## The rolling restart, in one paragraph

Change the setting with `patronictl edit-config`, then restart the replicas one at a time (`patronictl restart --pending`), waiting for each to stream before the next, then switch over and restart the old leader. Under 5 writes per second this cost 27 failed attempts over 308 acknowledged writes and a longest gap of 6.9 s (the switchover plus pgpool searching for the primary again). The client must retry; there is no setting that makes it zero.

## What was not run

A package (minor version) update with `dnf upgrade`, `patronictl pause`, replacing a node from a fresh OS image, restoring etcd after losing quorum, and rotating the CA or the etcd certificates were written from tested pieces but **not run as written**. The numbers come from one lab on one workstation; treat them as the order of magnitude, not a promise.

More detail, including the failure analysis, in [the complete guide](/blog/2026/08/postgresql-ha-patroni-pgpool-complete-guide/) (§10, §14, §15).
