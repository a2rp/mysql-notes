# Chapter 230 - Schedule Recurring Tasks with Events

| [Previous: Chapter 229 - Model Places with Spatial Data](./229-model-places-with-spatial-data.md) | [Next: Chapter 231 - Import and Export CSV Data](./231-import-and-export-csv-data.md) |

**Course section:** Database design and operations
**Prerequisites:** Stored procedures, triggers, date intervals, and permissions
**Core idea:** A MySQL event is a scheduled database task. It can run once or on a repeating schedule when the Event Scheduler is enabled.

## Event versus trigger

A trigger runs in response to a row change on its table, such as an INSERT or UPDATE. An event runs because its scheduled time arrives. Use an event for periodic database maintenance or snapshots; use a trigger for automatic behavior tied to a table write.

Events run on the database server, not in the user's browser or application session. They continue according to their schedule while the server and scheduler are running.

## Check whether the scheduler is enabled

~~~sql
SHOW VARIABLES LIKE 'event_scheduler';
~~~

The value must be `ON` for enabled events to execute. Changing a global server setting requires appropriate administrative permission and may depend on server configuration. Do not enable it on a production server without the server owner's approval and an operational plan.

## Create a one-time event

The event below inserts a reminder row at a future time. Use a disposable practice schema.

~~~sql
CREATE TABLE scheduled_notes (
  note_id INT AUTO_INCREMENT PRIMARY KEY,
  note_text VARCHAR(200) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE EVENT one_time_learning_note
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 1 DAY
ON COMPLETION PRESERVE
DO
  INSERT INTO scheduled_notes (note_text)
  VALUES ('Review the database backup checklist');
~~~

`AT` specifies one execution time. `ON COMPLETION PRESERVE` keeps the event definition after it runs; without it, a completed one-time event is normally removed.

## Create a recurring event

This event records one daily snapshot row:

~~~sql
CREATE TABLE daily_order_counts (
  snapshot_date DATE PRIMARY KEY,
  order_count INT NOT NULL,
  recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE EVENT daily_order_count_snapshot
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_TIMESTAMP + INTERVAL 1 DAY
DO
  INSERT INTO daily_order_counts (snapshot_date, order_count)
  VALUES (CURRENT_DATE, (SELECT COUNT(*) FROM orders)) AS incoming
  ON DUPLICATE KEY UPDATE
    order_count = incoming.order_count,
    recorded_at = CURRENT_TIMESTAMP;
~~~

`EVERY` sets the repeat interval. `STARTS` specifies when the first run should occur. An optional `ENDS` limits when a recurring schedule stops. `ON DUPLICATE KEY UPDATE` makes rerunning the same day's snapshot replace its count instead of adding duplicate rows.

## Use a compound event body

For several statements, change the client delimiter while defining a BEGIN...END body:

~~~sql
DELIMITER //
CREATE EVENT weekly_summary_note
ON SCHEDULE EVERY 1 WEEK
STARTS CURRENT_TIMESTAMP + INTERVAL 1 WEEK
DO
BEGIN
  INSERT INTO scheduled_notes (note_text)
  VALUES ('Weekly summary task ran');

  UPDATE job_status
  SET last_run = CURRENT_TIMESTAMP
  WHERE job_name = 'weekly-summary';
END//
DELIMITER ;
~~~

Make sure the statements are safe to repeat if an event is delayed or rerun after an operational issue.

## Manage event status and definitions

~~~sql
SHOW EVENTS FROM training_db;
SHOW CREATE EVENT daily_order_count_snapshot;

ALTER EVENT daily_order_count_snapshot DISABLE;
ALTER EVENT daily_order_count_snapshot ENABLE;

DROP EVENT IF EXISTS daily_order_count_snapshot;
~~~

Disable an event to pause its schedule without deleting its definition. Drop it only when you intend to remove the schedule permanently.

## Security and operational considerations

- Creating events requires the appropriate event-management privilege.
- An event executes with a definer security context; understand which account owns it and what privileges it has.
- Keep event bodies small, observable, and safe to retry.
- A long-running event may overlap with a later scheduled run; prevent overlap if that would corrupt results.
- Check server time zone and the event's schedule when diagnosing unexpected run times.
- Event execution failures and warnings are recorded in the server error log.
- Back up event definitions along with other required database objects.
- Prefer application scheduling when the task requires application logic, external APIs, deployment coordination, or detailed workflow monitoring.

## Worked example: monthly archive marker

~~~sql
CREATE TABLE month_end_runs (
  run_month DATE PRIMARY KEY,
  recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE EVENT record_month_end
ON SCHEDULE EVERY 1 MONTH
STARTS '2027-01-01 00:10:00'
DO
  INSERT IGNORE INTO month_end_runs (run_month)
  VALUES (DATE_FORMAT(CURRENT_DATE, '%Y-%m-01'));
~~~

This demonstrates the syntax, but production schedules should account for month boundaries, time zone, retry behavior, and the task's actual business calendar.

## Common mistakes

- Creating an enabled event without checking that the Event Scheduler is on.
- Assuming a trigger and an event are the same mechanism.
- Forgetting that an `EVERY` schedule continues indefinitely unless an `ENDS` time is set or the event is disabled.
- Writing a recurring INSERT that creates duplicate rows each time.
- Giving an event's definer too little or too much privilege.
- Testing a scheduled event against live data before reviewing its body and schedule.

## Quick questions with answers

1. **What starts a trigger?**
   A matching table-row operation such as INSERT, UPDATE, or DELETE.

2. **What starts an event?**
   Its scheduled time, provided the Event Scheduler is enabled.

3. **How do you pause an event without deleting it?**
   `ALTER EVENT event_name DISABLE`.

4. **How can a recurring event avoid duplicate snapshot rows?**
   Use a unique key for the period and an idempotent insert or update pattern.

5. **Where can event failures be investigated?**
   In the MySQL server error log and by inspecting the event definition and scheduler status.

## Exercises with solutions

### Exercise 1: inspect scheduler status

Write the statement that checks whether the event scheduler is on.

**Solution:**

~~~sql
SHOW VARIABLES LIKE 'event_scheduler';
~~~

### Exercise 2: schedule a one-time task

Create a disabled one-time event named `practice_reminder` for one day from now that inserts a row into `scheduled_notes`.

**Solution:**

~~~sql
CREATE EVENT practice_reminder
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 1 DAY
DISABLE
DO
  INSERT INTO scheduled_notes (note_text)
  VALUES ('Practice reminder');
~~~

The event remains inactive until it is deliberately enabled.

### Exercise 3: stop a recurring task

Disable `weekly_summary_note` but keep its definition.

**Solution:**

~~~sql
ALTER EVENT weekly_summary_note DISABLE;
~~~

## Coding challenge: safe daily snapshot

Create an event that records a daily count of `support_tickets` into a table keyed by snapshot date. The event should be safe to rerun for the same date.

**Solved solution:**

~~~sql
CREATE TABLE ticket_daily_snapshot (
  snapshot_date DATE PRIMARY KEY,
  ticket_count INT NOT NULL,
  refreshed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP
);

CREATE EVENT refresh_ticket_daily_snapshot
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_TIMESTAMP + INTERVAL 1 DAY
DO
  INSERT INTO ticket_daily_snapshot (snapshot_date, ticket_count)
  VALUES (CURRENT_DATE, (SELECT COUNT(*) FROM support_tickets)) AS incoming
  ON DUPLICATE KEY UPDATE
    ticket_count = incoming.ticket_count,
    refreshed_at = CURRENT_TIMESTAMP;
~~~

## Key takeaways

- Events are server-side scheduled SQL tasks; triggers respond to table-row operations.
- The Event Scheduler must be enabled for events to execute.
- Use one-time `AT` schedules or recurring `EVERY` schedules with optional start and end times.
- Make scheduled work safe to repeat, observable, and limited to appropriate privileges.

| [Previous: Chapter 229 - Model Places with Spatial Data](./229-model-places-with-spatial-data.md) | [Next: Chapter 231 - Import and Export CSV Data](./231-import-and-export-csv-data.md) |
## References

- [Event Scheduler](https://dev.mysql.com/doc/refman/8.4/en/event-scheduler.html)
