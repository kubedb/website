---
title: Postgres DC-DR Overview
menu:
  docs_v2026.12.15:
    identifier: guides-postgres-distributed-overview
    name: Overview
    parent: guides-postgres-distributed
    weight: 5
menu_name: docs_v2026.12.15
section_menu_id: guides
info:
  autoscaler: v0.55.0
  cli: v0.70.0
  dashboard: v0.46.0
  installer: v2026.12.15
  ops-manager: v0.57.0
  product: kubedb
  provisioner: v0.70.0
  schema-manager: v0.46.0
  ui-server: v0.46.0
  version: v2026.12.15
  webhook-server: v0.46.0
---

> New to KubeDB? Please start [here](/docs/v2026.12.15/README).

# PostgreSQL across data centers (DC-DR)

KubeDB can run one PostgreSQL database in two data centers. One data center takes the writes; the other streams every change and takes over in a planned switchover or when the active data center is lost. This feature is called **DC-DR** (cross data center disaster recovery).

## How it fits together

<p align="center">
  <img alt="The hub cluster delivers the database pods to data center A and data center B. Data center A is active and takes the writes; data center B streams WAL from it over KubeSlice." src="/docs/v2026.12.15/guides/postgres/distributed/overview/images/dcdr-overview.svg">
</p>

- **Hub.** One Kubernetes cluster runs KubeDB, the DR control plane and Open Cluster Management. It decides which data center is active, through a Lease, and runs no database pods.
- **Data centers.** Each data center is its own Kubernetes cluster (a *spoke*) with its own Postgres pods and its own Raft group. Raft never stretches across data centers.
- **Network.** KubeSlice connects the clusters. Applications connect to `<db>.<namespace>.svc.slice.local`, which always points to the current primary.

[Concepts](/docs/v2026.12.15/guides/postgres/distributed/concepts/) explains each part, how split-brain is prevented, and the limitations.

## Choose your path

**Set up**

1. [Build the stretched hub](/docs/v2026.12.15/guides/postgres/distributed/stretched-hub/): a hub whose etcd survives the loss of one site.
2. [Set up the spoke clusters](/docs/v2026.12.15/guides/postgres/distributed/spoke-clusters/): register them with OCM and connect them with KubeSlice.
3. [Install KubeDB and dr-controlplane](/docs/v2026.12.15/guides/postgres/distributed/install/).
4. [Provision a DC-DR Postgres](/docs/v2026.12.15/guides/postgres/distributed/provision/).

**Operate**

- [Switchover and failover](/docs/v2026.12.15/guides/postgres/distributed/switchover-failover/): move the writes on purpose, or survive a lost data center.
- [Day-2 operations](/docs/v2026.12.15/guides/postgres/distributed/day-2-operations/): which PostgresOpsRequests work, and what they do differently across data centers.
- [Horizontal scaling](/docs/v2026.12.15/guides/postgres/distributed/scaling/) and [Update version](/docs/v2026.12.15/guides/postgres/distributed/update-version/).

**Protect**

- [Backup, archiving and PITR](/docs/v2026.12.15/guides/postgres/distributed/backup/), and [Accept a WAL archive gap](/docs/v2026.12.15/guides/postgres/distributed/wal-archive-gap/).
- [Teardown](/docs/v2026.12.15/guides/postgres/distributed/teardown/).

## What to expect

Cross data center replication is asynchronous. Measured on a test installation of this guide's topology; see [Data loss and recovery time](/docs/v2026.12.15/guides/postgres/distributed/concepts/#data-loss-rpo-and-recovery-time-rto) for how and on which release.

| Scenario | Acknowledged writes lost | Writes back after |
|---|---|---|
| Planned switchover | none | about 15 s |
| Primary pod fails inside the active data center | none | 4-6 s |
| Active data center lost | only writes not yet streamed (none in the test) | about 80 s |

> **Note:** After every move of the primary, `<db>.<namespace>.svc.slice.local` needs about 30 s to point to the new primary. Make your applications retry failed connections.

## How to read these pages

- Every command names its cluster with `--kubeconfig`: `$HUB` for the hub, `$S1` and `$S2` for the data centers `spoke-1` and `spoke-2`.
- **Warning** marks a step that can lose data or make two data centers writable. **Note** marks behaviour that differs from a single-cluster Postgres.

## Next Steps

- [Concepts](/docs/v2026.12.15/guides/postgres/distributed/concepts/).
- [Provision a DC-DR Postgres](/docs/v2026.12.15/guides/postgres/distributed/provision/), if your clusters are already set up.
