# Chapter 234 - Recover Data to a Chosen Point in Time

| [Previous: Chapter 233 - Inspect Database Metadata and Performance](./233-inspect-database-metadata-and-performance.md) | [All chapters](./) | [Next: Chapter 235 - Build a Replication and Failover Plan](./235-build-a-replication-and-failover-plan.md) |

**Course section:** Database design and operations  
**Prerequisites:** Backups, transactions, command-line basics, and database privileges  
**Core idea:** A full backup restores a known baseline. Binary logs record later changes, allowing a prepared recovery process to replay transactions up to a chosen time or log position. A recovery plan is only real after a restore has been tested.

## 1. Backup and point-in-time recovery work together

A backup captures the database at a point in time. Binary logs record subsequent data-changing events. To recover to a later moment, restore a valid backup first, then replay the relevant binary-log events until just before an unwanted change or up to the desired recovery time.

Example timeline:

1. A full backup completes at 01:00.
2. Binary logging captures changes after that backup.
3. An accidental `DELETE` runs at 14:27.
4. Restore the backup to a separate server.
5. Replay log events from after 01:00 and stop before 14:27.
6. Validate recovered rows, then plan a controlled replacement or promotion.

Point-in-time recovery is not a substitute for backups: logs cannot restore data that predates the retained log history or repair a missing baseline backup.

## 2. Binary log basics

Binary logs are a sequence of files containing events needed for replication and recovery. File names and positions identify the event stream. GTIDs can identify transactions independently of a simple file position when GTID mode is configured.

Inspect common binary-log settings and status:

~~~sql
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_format';
SHOW BINARY LOGS;
SHOW BINARY LOG STATUS;
~~~

Availability of a status statement can differ across server releases and privileges. If a statement is unavailable, inspect the server's binary-log status using the command and system tables supported by that version.

Check the current position in versions that support this statement:

~~~sql
SHOW BINARY LOG STATUS;
~~~

Record the file and position associated with the backup. A backup tool should capture consistent coordinates while it creates the backup; do not guess them afterward.

## 3. Understand event positions and GTIDs

An event position is a byte offset in a binary-log file. An event-based recovery plan needs the correct file and starting coordinate. `mysqlbinlog` can display readable events for inspection:

~~~sh
mysqlbinlog --base64-output=DECODE-ROWS -vv binlog.000123
~~~

Row-based events may appear as decoded row details rather than ordinary SQL statements. The `-vv` output is for inspection; generated text can contain sensitive values.

With GTID-based replication, transactions have global transaction identifiers. A backup's captured GTID set can help determine which transactions are already included in its baseline. GTID recovery requires a consistent configuration and careful handling of transactions; do not simply copy a GTID set from an unrelated server.

## 4. Prepare for recovery before an incident

Before relying on point-in-time recovery, establish and document:

- A recurring full-backup schedule and retention policy.
- Binary logging enabled and log retention long enough for the recovery window.
- A protected, independent copy of backups and required log files.
- Time synchronization and a consistent timezone for operational timestamps.
- Backup metadata: completion time, log file/position or GTID set, server version, and restore steps.
- A separate recovery host or isolated instance for rehearsal.
- A contact and decision process for declaring a recovery point and validating the recovered result.

Example checks:

~~~sql
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_expire_logs_seconds';
SHOW BINARY LOGS;
~~~

Log expiration is a retention control. Its value must cover expected detection time, recovery time, and operational safety margin. Backups of binary logs must be protected and tested too.

## 5. Restore a backup to an isolated server

The exact restore command depends on how the backup was created. A logical SQL dump is commonly restored with a client:

~~~sh
mysql --user=recovery_user --password < full-backup.sql
~~~

For a compressed dump:

~~~sh
gzip -dc full-backup.sql.gz | mysql --user=recovery_user --password
~~~

Use placeholders for credentials in notes and scripts. Do not put passwords directly in shell history or a command visible to other users. For a physical backup, use the matching backup tool and restore procedure rather than importing it as SQL.

The restore target should be isolated from production writes. Confirm the expected schema, tables, character sets, users, routines, and baseline data before replaying changes.

## 6. Replay logs up to a timestamp

`mysqlbinlog` can read local binary-log files and emit events for a MySQL client to apply. A timestamp cutoff can stop replay at a chosen wall-clock time:

~~~sh
mysqlbinlog \
  --start-datetime="2026-12-07 01:00:00" \
  --stop-datetime="2026-12-07 14:26:59" \
  binlog.000123 binlog.000124 \
  | mysql --user=recovery_user --password --binary-mode=1
~~~

This is a schematic example: use the actual backup time, log file names, timezone, and cutoff for the incident. Include every log file in order from the backup's captured position. The exact second cutoff may include or exclude a transaction depending on event timestamps and transaction boundaries; inspect the logs and verify the resulting data.

Do not stream logs into the production database before validating the recovery point on an isolated restore. A mistake in file order, cutoff, or target can apply unwanted operations.

## 7. Inspect a log before applying it

First inspect a time window without piping it into a server:

~~~sh
mysqlbinlog \
  --start-datetime="2026-12-07 14:20:00" \
  --stop-datetime="2026-12-07 14:30:00" \
  binlog.000124
~~~

Search the output carefully for the table and destructive statement. Row-based logs may not show a literal `DELETE FROM ...` statement, which is why decoded row events and timestamps matter.

For exact event coordinates, use the log file and positions after inspecting the event boundaries. A stop position should be selected at a safe transaction boundary; stopping inside a transaction can yield incomplete or invalid recovery behavior.

## 8. Validate before returning recovered data

After replay:

1. Check that the intended schema and tables exist.
2. Compare key row counts and known business totals with expected values.
3. Confirm the unwanted transaction is absent and the valid preceding transactions remain.
4. Run application-level checks or a representative read-only test suite.
5. Record the selected cutoff, logs replayed, and validation evidence.
6. Decide whether to extract selected rows or promote the recovered instance under a controlled plan.

Example checks for an orders table:

~~~sql
SELECT COUNT(*) AS order_count FROM shop.orders;
SELECT MIN(created_at) AS first_order,
       MAX(created_at) AS last_order
FROM shop.orders;
SELECT status, COUNT(*) AS orders
FROM shop.orders
GROUP BY status
ORDER BY status;
~~~

Counts alone do not prove correctness. Compare important identifiers and totals against known application records or a clean reference point.

## 9. Common recovery mistakes

- Enabling binary logs after the incident and expecting earlier events to exist.
- Forgetting that the backup's log coordinates or GTID set are part of the backup metadata.
- Purging logs before they are copied and verified elsewhere.
- Applying a recovery stream directly to production without rehearsing it.
- Mixing logs from different servers or replaying files out of order.
- Treating a wall-clock timestamp as unambiguous when server and operator timezones differ.
- Stopping at a time without checking transaction boundaries and actual log events.
- Declaring success based only on the client returning without an error.

## Quick questions with answers

1. **What two ingredients are needed for common point-in-time recovery?** A usable full backup and the binary logs covering the interval after it.
2. **Why record log coordinates or GTIDs with a backup?** They identify where replay must start to avoid gaps or duplicate changes.
3. **Should recovery logs be tested on production first?** No. Restore and rehearse on an isolated target, validate, then follow a controlled production recovery plan.
4. **Does a backup alone recover changes made after it?** No. Later changes require retained logs or another newer backup.
5. **Why can an exact timestamp cutoff be tricky?** Timezone assumptions, event timestamps, and transaction boundaries can affect which events are applied.

## Exercises with solved answers

### Exercise 1: choose the right recovery inputs

A full backup is from 02:00. You need data from 16:10, and logs are retained from 01:55 onward. What do you restore and replay?

**Solution:** Restore the 02:00 full backup, then replay the correct binary-log events beginning at the backup's captured coordinate through the desired 16:10 recovery point. Confirm the exact starting coordinate from the backup metadata.

### Exercise 2: choose the safer target

You have a log stream that might include an accidental table drop. Should you apply it directly to the live server or to an isolated restored copy?

**Solution:** Apply it to an isolated restored copy first. Validate the desired state before deciding how to recover production.

### Exercise 3: explain missing history

Binary logging was disabled for several hours. Can a later full backup recreate the missing intermediate event history?

**Solution:** No. A new backup establishes a newer baseline but does not recreate the missing log events. Recovery is limited to retained, continuous history plus available backups.

### Exercise 4: pick an inspection command

Which tool can decode and display binary-log events for review before replay?

**Solution:** `mysqlbinlog`, using appropriate options for the event format.

## Coding challenge: plan recovery to just before an accidental delete

A tested full dump completed at 01:00 and captured a binary-log starting point. An accidental delete occurred at 14:27. Write a safe outline of the recovery steps and a schematic replay command that stops just before the incident.

**Solved solution:**

1. Restore the tested dump on an isolated MySQL instance.
2. Locate all retained log files beginning at the backup's captured coordinate, in order.
3. Inspect events around 14:27 and confirm the incident time and timezone.
4. Replay the logs to the isolated instance, stopping before the destructive transaction.
5. Verify affected rows and related totals; retain the recovery notes and logs.

~~~sh
mysqlbinlog \
  --start-datetime="2026-12-07 01:00:00" \
  --stop-datetime="2026-12-07 14:26:59" \
  binlog.000123 binlog.000124 \
  | mysql --user=recovery_user --password --binary-mode=1
~~~

The times, file names, timezone, and starting coordinate are examples. Confirm real event boundaries before applying anything.

## Key takeaways

- A backup provides the baseline; binary logs replay later changes.
- Preserve the backup's log coordinates or GTID metadata and retain a continuous log sequence.
- Rehearse recovery on an isolated server and validate business data, not just command success.
- Treat recovery logs, credentials, and runbooks as sensitive operational assets.

| [Previous: Chapter 233 - Inspect Database Metadata and Performance](./233-inspect-database-metadata-and-performance.md) | [All chapters](./) | [Next: Chapter 235 - Build a Replication and Failover Plan](./235-build-a-replication-and-failover-plan.md) |
## References

- [Point-in-time recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html)
