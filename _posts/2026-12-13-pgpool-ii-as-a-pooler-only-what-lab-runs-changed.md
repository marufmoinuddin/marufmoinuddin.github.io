---
layout: post
title: "pgpool-II as a Pooler Only: What Real Lab Runs Changed in a Patroni Cluster"
date: 2026-12-13
category: PostgreSQL
tags: [postgresql, patroni, pgpool-ii, high-availability, failover, etcd, lessons-learned]
excerpt: "Two programs deciding who is primary is one too many. After running a Patroni + etcd + pgpool-II cluster from a clean slate, pgpool lost every failover duty and gained a 5-second reattach timer. The 20 bugs that got us there, and what the numbers look like now."
read_time: 9
---

# pgpool-II as a Pooler Only: What Real Lab Runs Changed in a Patroni Cluster

The [first version of this cluster](/blog/2026/08/postgresql-ha-patroni-pgpool-complete-guide/) (August) used Patroni for leader election and **also** gave pgpool-II a `failover_command` and a `follow_primary_command`. When the primary died, both programs acted. It worked in the tests we had, and it was the wrong shape: two components with their own idea of who is primary, and scripts in the middle that had to agree.

In December the playbooks were run from a clean slate on three KVM virtual machines (4 vCPU, 4 GB each, CentOS Stream 9, PostgreSQL 16 and later 18, Patroni 4.1.5, pgpool-II 4.7.3). Twenty defects came out of that, and the design rule that came with them is short:

> **Patroni alone promotes, demotes and re-clones. pgpool-II is only the connection pooler and the virtual IP.**

## What "only a pooler" means in pgpool.conf

```ini
failover_command = ''
failback_command = ''
follow_primary_command = ''
auto_failback = on                  # pgpool re-attaches a standby itself, once it streams
auto_failback_interval = 15
detach_false_primary = off          # a switchover can briefly confuse it
failover_on_backend_error = off
search_primary_node_timeout = 10    # short: pgpool cannot re-attach anything while it searches
connect_timeout = 1000              # MILLISECONDS
```

No `failover.sh`, no `follow_master.sh`, no online recovery. What is left connecting the two components is read-only on Patroni's side:

1. **A Patroni `on_role_change` callback** runs `pcp_promote_node` on every pgpool node as soon as Patroni promotes, so a planned switchover does not wait for pgpool's polling. Before it existed, a switchover left the write path on the old primary for minutes.
2. **A 5-second timer** (`reattach_nodes.sh`) re-attaches the Patroni Leader if pgpool has it marked down. It acts only when Patroni confirms that node is the Leader, and only after the same mismatch is seen on two consecutive runs.

`auto_failback` handles returning *standbys*; it needs `backend_application_nameN` to equal the Patroni member name, or it never matches anything.

## The bugs that shaped it

| Symptom | Cause | Fix |
|---------|-------|-----|
| A healthy standby marked down under a little added latency | `connect_timeout = 10`: pgpool's unit is **milliseconds**, so this is 10 ms (the default is 10000) | 1000 |
| After Patroni restarted the primary in place, pgpool kept it detached, first for 60 s, then for good | `auto_failback` only re-attaches standbys; a restarted primary is not one | the 5 s reattach timer |
| That detachment became a 60 s outage | `search_primary_node_timeout = 60`: the main process re-attaches nothing while it searches | 10 |
| `auto_failback` never re-attached anything | no `backend_application_nameN` | set to the Patroni member names |
| pgpool refused to start | VIP commands began with a bare `sudo`; pgpool 4.7 prefixes it with `if_cmd_path` and looked for `/usr/sbin/sudo` | `/usr/bin/sudo` |
| The VIP never came up | a `CapabilityBoundingSet=` in the systemd drop-in removed the capabilities sudo needs | drop it; `AmbientCapabilities=CAP_NET_ADMIN CAP_NET_RAW` is enough |
| Writes stalled 26 s when the sync standby died | `synchronous_mode: true` | `quorum`: 2.5 s |
| A pgpool node that lost power left connections on the servers for 2 hours; the new primary refused pgpool (`remaining connection slots are reserved`) | no TCP keepalives | `tcp_keepalives_idle 30, interval 5, count 3` |
| Idle pooled connections never left | `connection_life_time = 0` | 120 s |
| Application roles could not log in through the VIP | not in `pool_passwd` | one line per role |

One non-bug is worth a line: `wd_quorum_exit`, which the August configuration set and the August guide described as split-brain protection, **is not a pgpool-II 4.7 parameter**. It was ignored. A watchdog leader that loses quorum gives up the VIP on its own.

## What it costs and what it buys

Single runs on one workstation, a canary writing 5 rows/s through the VIP:

| Event | Write gap |
|-------|-----------|
| Planned switchover | 3.4–4.2 s |
| `kill -9` of the primary's postgres (Patroni restarts it) | 5.8 s |
| Primary VM powered off | about 25–28 s (was 38–43 s with Patroni's default timing) |
| One standby powered off, quorum sync | 2.5 s |
| Primary cut off from both peers for 120 s | 22 s, no acknowledged commit lost, no split-brain sample |

The 25–28 s is mostly Patroni's lease (`ttl: 20`, `loop_wait: 5`) plus promotion plus pgpool re-attach. Shortening pgpool's watchdog timers did not shorten the VIP move (22–29 s either way), so the defaults stayed.

## What this does not show

- It is one workstation, one virtual network, and mostly single runs; differences of a few seconds are noise.
- The power-off tests were run on the first deployment, not repeated after the re-bootstrap.
- Failover under heavy concurrent write load was not run; the canary is one sequential writer.
- A VIP holder isolated from both of its peers leaves clients without an endpoint for about 30–40 s, and a short double VIP is possible. Applications must reconnect and retry.

The full configuration, with the manual deployment and the evidence tables, is in [the complete guide](/blog/2026/08/postgresql-ha-patroni-pgpool-complete-guide/) (§4, §9 Phase 4, §14).
