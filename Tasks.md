# Defining tasks in the project
### Required user role: ADMIN

Creating tasks is optional. With tasks, you can easily modify, remove or reserve multiple data rows, or clear their history. Use **Duplicate** (over the list, next to **Add**) to create a new task from the chosen one. Users run tasks from the data view (see [Tasks execution](https://github.com/databucket/databucket-server/wiki/Tasks-execution)). Since 3.21.0 a task can also run by itself on a schedule or with other tasks by a keyword (see [Jobs](https://github.com/databucket/databucket-server/wiki/Jobs)), and from the API or an AI agent (see [Running a task](https://github.com/databucket/databucket-server/wiki/Get-started-with-API#running-a-task)).

![Tasks](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/tasks.PNG)

### Task fields: 
* **Name** - task name (*)
* **Description** - explanatory description
* **Class** - class name (links properties in the task action definition)
* **Filter** - filter definition (the task action is executed on the filtered data)
* **Buckets** - the buckets in which the task is available (a tab)
* **Classes** - the classes in whose buckets the task is available (a tab)
* **Action** - the action configuration (modify, remove, clear history or reserve), a tab
* **Modified by** - last modifier
* **Modified at** - last modification date and time

(*) Displayed in the task selection list.

### Action - configuration

The action is set in two tabs of the task:
* **Action** - remove data, modify data, clear history or reserve
* **Properties** - properties predefined in the class (selected in **Class**) or added here

The **Remove data** and **Clear history** actions don't need any additional configuration. **Clear history** removes the history of changes of the filtered data.

For the **Modify data** action you can configure:
* **Set tag** - available for a class with assigned tags. Select a tag if you want to change the tag of all filtered data.
* **Set reserved** - changes the **reserved** field of the data
* **Modify properties** - sets values of the selected properties or removes them

For the **Reserve data** action you can configure:
* **Number of data rows** - how many free rows are reserved (1-1000)
* **Random data rows** - random free rows instead of the first ones by id
* **Target owner** - for whom the rows are reserved; by default **The user who runs the task**. Only an **ADMIN** who runs the task reserves for another user.

The action is shown with the same controls when the task isn't being edited, greyed out.

![Task action](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/task-config-action.png)

The list of properties is filled with the properties defined in the class. You can also add more properties directly in the **Properties** tab.

![Task properties](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/task-config-properties.png)

### Tasks used by jobs
A task used by a [job](https://github.com/databucket/databucket-server/wiki/Jobs) can't be removed; remove the job first. A change of the task (its action or filter) applies to the next run of the job.
