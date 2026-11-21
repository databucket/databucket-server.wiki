# Schedules
### Required user role: ADMIN

Since 3.21.0 a [task](https://github.com/databucket/databucket-server/wiki/Tasks) can run by itself, on a schedule: every night, every hour, on weekdays at 6:00... For example:
* release the reservations older than 2 hours,
* move the rows marked as used to the trash every night,
* remove the rows in the trash every Sunday.

A schedule runs a saved task on one bucket. Add schedules in **Settings → Schedules**.

### Schedule fields
* **Name** - schedule name (*)
* **Description** - explanatory description
* **Task** - the task to run: its action (modify, remove, clear history or reserve) and its filter
* **Bucket** - the bucket the task runs on; the task must be available in it (**Show in buckets** or **Show by classes** of the task)
* **Rules** - optional rules narrowing the filter of the task, in the format of the [API rules](https://github.com/databucket/databucket-server/wiki/Rules), e.g. `[["modifiedAt", "<", "@now-2h"]]`
* **Cron** - when the task runs (see below)
* **Time zone** - the time zone of the cron, e.g. `Europe/Warsaw` or `UTC`; a new schedule gets the time zone of your browser
* **Enabled** - the schedule runs only when enabled
* **Run as** - the user the task runs as: the one who saved the schedule last (read only)
* **Next run** - when the schedule runs next
* **Last run** - when it ran last, with ✔ or ✖ and the number of rows; the tooltip shows the message
* **Modified by**, **Modified at**

(*) Shown in the history and in the logs.

### Which rows
The task runs on the rows matching **the filter of the task and the rules of the schedule**, both together. A task without a filter needs rules, so a schedule never runs on the whole bucket by mistake. The rules can use relative dates: `@now`, `@now-2h`, `@now-1d`, `@now+1w` (units `s`, `m`, `h`, `d`, `w`) - see [Functions](https://github.com/databucket/databucket-server/wiki/Functions#relative-dates).

Examples:
| The task | Rules of the schedule | Cron |
|---|---|---|
| *release* (modify: set reserved = false), no filter | `[["reserved", "==", true], ["modifiedAt", "<", "@now-2h"]]` | `0 * * * *` (every hour) |
| *trash used* (modify: set the tag *trash*), filter *tag is used* | | `0 2 * * *` (every day at 2:00) |
| *remove trash* (remove), filter *tag is trash* | `[["modifiedAt", "<", "@now-7d"]]` | `0 3 * * SUN` (Sundays at 3:00) |

### Cron
Five fields, separated by spaces: **minute hour day-of-month month day-of-week**.

| Cron | Runs |
|---|---|
| `0 2 * * *` | every day at 2:00 |
| `*/15 * * * *` | every 15 minutes |
| `0 6 * * MON-FRI` | on weekdays at 6:00 |
| `30 7 1 * *` | on the first day of the month at 7:30 |
| `0 */4 * * *` | every 4 hours |

A cron with six fields (the second first, as in Spring) is accepted too. A schedule runs at most once a minute. When the server was down at the time of a run, the schedule runs once when the server is up again (not once for every missed time).

### Saving a schedule
Saving checks the schedule the way it will run: the task must be one of the bucket's tasks, you must have access to the bucket and the role the task needs (removing rows and clearing the history: ROBOT or higher, which every ADMIN has), and the rules must be valid. A schedule that wouldn't run can't be saved; the message says why.

The schedule runs **as the user who saved it last** (**Run as**), with that user's access to the bucket. When another admin saves the schedule, it runs as them from then on. A run fails when that user can't sign in to the project any more (disabled, expired, removed from the project).

### Run now and history
* **Run now** (▶ in the row) runs the schedule at once, also a disabled one, and shows the result. Use it to try a new schedule.
* **History** (🕘 in the row) shows the last 100 runs: when, by the scheduler or *Run now*, as which user, the result, the number of rows, the duration and the message.

### Safety
* A run that would change or remove more than **10 000 rows** fails instead and changes nothing (`databucket.task-schedules.max-rows`). Narrow the rules, or raise the limit.
* After **5 failed runs in a row** the schedule is disabled (`databucket.task-schedules.max-failures`); the last message says why. A run that works resets the count. Enabling the schedule again starts the count from zero.
* A task used by a schedule can't be removed. Removing a bucket removes its schedules.

### Configuration
The defaults, in the configuration file (see [Installation](https://github.com/databucket/databucket-server/wiki/Installation)):
```yaml
databucket:
  task-schedules:
    enabled: true        # false: no schedule runs by itself (Run now still works)
    poll-interval: 60s   # how often the server looks for schedules to run
    max-rows: 10000
    max-failures: 5
    history-size: 100    # runs kept per schedule
```
With several Databucket instances (e.g. in Kubernetes) each run happens once: the instance that takes a schedule locks it in the database.

Every run is also written to the log, as `task.schedule-run` (and `task.run`), see [Logging](https://github.com/databucket/databucket-server/wiki/Logging).

### From the API
A saved task can also be run by a test or a script, without a schedule: `POST /api/bucket/{bucketName}/tasks/{taskId}/run` - see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API#running-a-task).
