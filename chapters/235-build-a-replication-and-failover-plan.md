# Chapter 235 - Build a Replication and Failover Plan

| [Previous: Chapter 234 - Recover Data to a Chosen Point in Time](./234-recover-data-to-a-chosen-point-in-time.md) | [All chapters](./) | [Next: Chapter 236 - Organize Large Tables with Partitions](./236-organize-large-tables-with-partitions.md) |

**Course section:** Database design and operations  
**Prerequisites:** Binary logs, backups, transactions, users, and server configuration  
**Core idea:** Replication copies database changes from a source to one or more replicas. It can support read scaling, reporting, disaster recovery, and availability, but replication delay and failure modes mean it is not a backup by itself.

## 1. Source and replica roles

A **source** accepts changes and writes them to its binary log. A **replica** connects to the source, receives the log events, and applies them to its own data. Older materials may use the terms master and slave; current MySQL statements use source and replica.

Simple topology:

~~~text
Application writes ──> Source
                         │
                         ├──> Replica A (reports)
                         └──> Replica B (standby)
~~~

Each replica has its own copy of data. It is not the same storage volume as the source, but accidental deletes, corrupt writes, or malicious changes can still replicate.

## 2. Asynchronous replication

In asynchronous replication, the source commits without waiting for a replica to receive and apply the transaction. This keeps source writes independent of replica speed, but an abrupt source failure can leave recent committed transactions absent from a replica.

The replication pipeline has two useful stages:

1. The replica receives events from the source and writes them to a relay log.
2. The replica applier reads relay-log events and applies them to local tables.

This distinction helps diagnose lag. The network receiver may be caught up while the applier is still processing a backlog.

## 3. Semi-synchronous replication

Semi-synchronous replication adds an acknowledgment requirement for at least one replica to receive a transaction's events before the source reports a successful commit. It can reduce the chance that acknowledged changes exist only on the source, but it does not mean the replica has fully applied every transaction or that failover is automatic. Behavior also depends on timeouts and configuration.

Use it when the durability/latency tradeoff fits the workload. Measure commit latency and have a fallback plan if acknowledgments are delayed.

## 4. Binary-log positions and GTIDs

File-and-position replication identifies a stream location using a binary-log file name and offset. GTID-based replication identifies transactions by global transaction IDs and can auto-position the replica based on transactions it has already executed.

Inspect GTID-related state:

~~~sql
SELECT @@GLOBAL.gtid_mode;
SELECT @@GLOBAL.gtid_executed;
~~~

On a replica, inspect configured source and replication status:

~~~sql
SHOW REPLICA STATUS\G
~~~

The output is wide. Look for receiver/applier running states, last errors, source identity, retrieved and executed GTID sets, and lag indicators. A zero lag number is not a complete correctness proof.

GTID auto-positioning is commonly configured using a statement shaped like this, after both servers and the replication account have been prepared correctly:

~~~sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST = 'db-source.internal',
  SOURCE_PORT = 3306,
  SOURCE_USER = 'replicator',
  SOURCE_PASSWORD = 'use-a-secret-manager',
  SOURCE_AUTO_POSITION = 1;
~~~

This is an instructional shape, not a complete production setup. Protect replication credentials, use encrypted transport where appropriate, configure unique server identities, provision a consistent replica baseline, and follow the applicable server-version setup process before starting replication.

## 5. Verify replication health

Check status regularly, and inspect error text instead of looking only at a lag number:

~~~sql
SHOW REPLICA STATUS\G
~~~

Performance Schema provides structured connection and applier state. A compact receiver view:

~~~sql
SELECT
  channel_name,
  service_state,
  source_uuid,
  received_transaction_set
FROM performance_schema.replication_connection_status;
~~~

Inspect worker/applier errors where available:

~~~sql
SELECT
  channel_name,
  worker_id,
  service_state,
  last_error_number,
  last_error_message
FROM performance_schema.replication_applier_status_by_worker;
~~~

Exact columns and visibility depend on version and privileges. Check the table definition on the actual server before building a monitoring dashboard.

Monitor at least:

- Whether receiver and applier threads are running.
- Last receiver and applier errors.
- Replication lag and transaction backlog trends.
- Disk space for binary and relay logs.
- Whether replicas have applied the latest expected transaction or GTID.
- Data consistency for critical tables using safe checksums or application-level verification.

## 6. Reads from replicas and stale data

Replicas are useful for read-heavy workloads such as dashboards and reports, but a recent write may not yet be visible there. The application must tolerate stale reads or route read-after-write requests to the source (or use a consistency strategy).

Example design:

~~~text
Update profile  ──> source
Immediately load updated profile ──> source (read-your-writes)
Daily analytics ──> replica (small delay acceptable)
~~~

Do not send every read to replicas automatically without measuring connection load, lag, and query impact. A replica can become the bottleneck or fall behind under a large report.

## 7. Failover is a controlled role change

Failover means directing writes to a healthy replacement after deciding the old source cannot safely continue. A safe process needs:

1. Detect the outage and verify whether the old source is truly isolated.
2. Compare candidate replicas and determine which has the most complete valid history.
3. Stop or fence writes to the old source to avoid split-brain.
4. Promote one selected replica according to the runbook.
5. Redirect application connections through a controlled endpoint or router.
6. Verify writes and critical reads, then rebuild other replicas from the new source.

Automation may help detect and orchestrate a failover, but it still requires a tested decision policy. Two servers independently accepting writes can create conflicting histories.

## 8. High-availability options

Common architecture choices include:

- **Single source with asynchronous replicas:** straightforward; failover can lose changes that had not reached the replica.
- **Semi-synchronous source/replica:** waits for receipt acknowledgment under configured conditions; adds latency and still needs failure handling.
- **Group-based replication:** coordinates multiple members and can support single-primary or multi-primary modes depending on setup. It has strict operational requirements and does not replace application routing.
- **Managed database service:** may automate monitoring, backups, failover, and patching, but the owner still needs to understand its consistency guarantees, recovery objectives, and limitations.

High availability describes service continuity goals, not a guarantee of zero data loss in every failure scenario.

## 9. Replication versus backup

| Replication | Backup |
| --- | --- |
| Copies ongoing changes to another server | Preserves a recoverable historical state |
| Helps serve reads or replace a failed server | Helps restore deleted, corrupted, or overwritten data |
| Can copy an accidental `DELETE` quickly | Can return data to a point before that deletion |
| May lag or stop due to an error | Must be tested and retained independently |

Use both. Keep backups isolated from the same failure domain and test restores.

## 10. Plan recovery objectives

Define two goals with stakeholders:

- **Recovery Time Objective (RTO):** how long the service can be unavailable.
- **Recovery Point Objective (RPO):** how much recent data loss is acceptable.

Example: an RTO of 30 minutes means the team targets restoring service within that window. An RPO of 5 minutes means the business accepts at most about five minutes of lost changes under the planned recovery scenario. These are design targets, not automatic guarantees.

Build and rehearse a runbook that covers detection, decision authority, communication, traffic switching, validation, and return to normal topology.

## Common mistakes

- Treating a replica as a backup.
- Assuming asynchronous replication guarantees the last committed transactions survive a source failure.
- Treating `Seconds_Behind_Source` as the only health signal.
- Promoting a replica without preventing the old source from accepting writes.
- Sending immediate read-after-write traffic to a lagging replica.
- Copying replication passwords into code, shell history, or public logs.
- Enabling multi-primary writes without a conflict and key-allocation design.

## Quick questions with answers

1. **What does asynchronous mean?** The source does not wait for a replica to receive and apply each transaction before committing locally.
2. **What does GTID auto-positioning simplify?** The replica can request transactions based on transaction identifiers instead of a manually supplied log file/offset pair.
3. **Does replication protect against a mistaken DELETE?** Usually not; the deletion can replicate. Use backups and point-in-time recovery too.
4. **Why can a zero lag value be misleading?** It does not by itself prove that every needed transaction is applied correctly or that the measurement reflects the full pipeline.
5. **What is split-brain?** Two nodes act as independent writable sources, producing divergent histories.

## Exercises with solved answers

### Exercise 1: select a read target

A customer changes an email address and the page immediately reloads the new address. Where should that immediate read go if replica lag is possible?

**Solution:** Route it to the source or use a consistency mechanism that waits until the replica has applied the write.

### Exercise 2: explain a replica thread issue

The receiver is connected, but the applier reports an error. Is the replica necessarily current?

**Solution:** No. It may be receiving events while failing to apply them. Inspect the applier error and transaction backlog.

### Exercise 3: compare RTO and RPO

The business allows at most ten minutes of lost data and wants service restored within one hour. State the targets.

**Solution:** RPO = 10 minutes; RTO = 1 hour.

### Exercise 4: identify split-brain prevention

During failover, what must happen to the old source before the replacement accepts writes?

**Solution:** Fence or isolate the old source so it cannot continue accepting writes independently.

## Coding challenge: create a replica health checklist query set

Write a short diagnostic set that shows source/replica thread states, GTID mode, and worker errors. State one limitation of the result.

**Solved solution:**

~~~sql
SELECT @@GLOBAL.gtid_mode AS gtid_mode;
SHOW REPLICA STATUS\G

SELECT
  channel_name,
  service_state,
  source_uuid,
  received_transaction_set
FROM performance_schema.replication_connection_status;

SELECT
  channel_name,
  worker_id,
  service_state,
  last_error_number,
  last_error_message
FROM performance_schema.replication_applier_status_by_worker;
~~~

These results are point-in-time diagnostics. They do not prove data equality; combine them with lag trends and application-level consistency checks.

## Key takeaways

- Replication copies changes and can support read scaling or failover, but asynchronous replicas can lag and repeat destructive changes.
- GTIDs simplify transaction tracking and auto-positioning when correctly configured.
- Monitor receiver and applier health, errors, lag, and data correctness.
- Failover needs a tested plan that fences the old source and prevents split-brain.
- Maintain independent backups and point-in-time recovery alongside replication.

| [Previous: Chapter 234 - Recover Data to a Chosen Point in Time](./234-recover-data-to-a-chosen-point-in-time.md) | [All chapters](./) | [Next: Chapter 236 - Organize Large Tables with Partitions](./236-organize-large-tables-with-partitions.md) |
## References

- [Replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html)
