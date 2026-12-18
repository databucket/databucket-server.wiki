# Data history
### Required user role: MEMBER
The **History** feature must be enabled on the view.

To collect data changes, check **History** in the details of the bucket in the project settings (see [Buckets](https://github.com/databucket/databucket-server/wiki/Buckets)). The history action of the rows (**Data history** in the toolbar after a click on a row, or in the menu of the right mouse button) shows only in buckets with this option.

![Data history icon](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/show-data-history-dialog.png)

The data history contains every change of a data row. In buckets with **Protected** (see [Buckets](https://github.com/databucket/databucket-server/wiki/Buckets)), a user below **ADMIN** sees the history only of the data rows reserved by them, as the data itself.

![Data history dialog](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/data-history-dialog.png)

You can also compare the properties before and after a change. The JSON is shown in the colors chosen in the [data details](https://github.com/databucket/databucket-server/wiki/Data-details).

![Properties diff](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/data-history-properties-diff.png)

The **Clear data history** button removes the history of the data row. To clear the history of many rows at once, use a task (see [Tasks execution](https://github.com/databucket/databucket-server/wiki/Tasks-execution)); users with the **ADMIN** role can clear the whole history of a bucket in [Overview](https://github.com/databucket/databucket-server/wiki/Overview), which also shows how big the history of each bucket is.

### History in the API
The history can be read, searched and cleared through the API, also by **ROBOT** accounts (since 3.14.0) and read and searched by **AGENT** accounts (since 3.15.0), e.g. by automated tests or [AI agents](https://github.com/databucket/databucket-server/wiki/AI-agents) (see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API#data-history)). The rules about protected data are the same as in the web application.

### History limit
Every change of a row adds a history entry with its properties, so the history of busy buckets grows. Set **History limit** on the bucket (see [Buckets](https://github.com/databucket/databucket-server/wiki/Buckets)) to keep only the latest entries of each data row: every night the older entries are removed, the entry of the creation of the row always stays. With several instances of Databucket, one of them cleans a bucket at a time.

The time of the cleanup is set in the configuration file (cron expression, default 2:30 every night):
```yaml
databucket:
  history-cleanup:
    enabled: true
    cron: "0 30 2 * * *"
```
