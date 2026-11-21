# Task execution
### Required user role: MEMBER
The **Tasks** feature must be enabled on the view (for reserving data, the **Reservation** feature).

Tasks modify or remove many data rows of the selected bucket at once, clear their history, or reserve free rows.

![Task execution dialog](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/show-task-execution-dialog.png)

You can load a predefined configuration (action and rules) from the list of available tasks, or define a new one yourself. The available actions are:
* **Modify data** - set a tag, set the reservation (true or false) and change properties,
* **Remove data** - remove the data rows,
* **Clear history** - remove the history of the data rows; only in buckets that collect data history,
* **Reserve data** - reserve free data rows for you or, for an **ADMIN**, another user; only with the **Reservation** feature (see [Data reservation](https://github.com/databucket/databucket-server/wiki/Data-reservation)).

The actions apply to the rows matching the rules of the **Rules** tab, which start with the rich filter of the table. The bottom of the dialog shows how many rows match them; with **Reserve data**, how many free rows.

![Task actions](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/task-execution-action.png)

The last tab, **API request**, shows the task as the request of the chosen action (method, URL, headers and body), to run the same task from an API client (Postman, Bruno) or an automated test – see [The filter as an API request](https://github.com/databucket/databucket-server/wiki/Filtering#the-filter-as-an-api-request). The request is the one **EXECUTE** sends.

When the task is ready, click **EXECUTE** and wait for the confirmation message.

![Confirmation message](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/task-execution-confirmation-message.png)

To run a saved task regularly (e.g. every night), add a [schedule](https://github.com/databucket/databucket-server/wiki/Schedules). A test or a script can also run a saved task by its id, see [Running a task](https://github.com/databucket/databucket-server/wiki/Get-started-with-API#running-a-task).

Read more about configuring tasks in [Tasks](https://github.com/databucket/databucket-server/wiki/Tasks).
