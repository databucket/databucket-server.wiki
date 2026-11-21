# Defining tasks in the project
### Required user role: ADMIN

Creating tasks is optional. With tasks, you can easily modify or remove multiple data rows, or clear their history. Use the **Duplicate** action to create a new task from an existing one. Users run tasks from the data view (see [Tasks execution](https://github.com/databucket/databucket-server/wiki/Tasks-execution)). Since 3.21.0 a task can also run by itself on a schedule (see [Schedules](https://github.com/databucket/databucket-server/wiki/Schedules)), and from the API or an AI agent (see [Running a task](https://github.com/databucket/databucket-server/wiki/Get-started-with-API#running-a-task)).

![Tasks](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/tasks.PNG)

### Task fields: 
* **Name** - task name (*)
* **Description** - explanatory description
* **Class support** - class name (links properties in the task action definition)
* **Filter** - filter definition (the task action is executed on the filtered data)
* **Show in buckets** - number of buckets for which the task is available
* **Show by classes** - number of classes for which the task is available
* **Action** - the action configuration (modify, remove, clear history or reserve)
* **Modified by** - last modifier
* **Modified at** - last modification date and time

(*) Displayed in the task selection list.

### Action - configuration

There are two tabs in the **Action** dialog:
* **Action** - remove data, modify data or clear history
* **Properties** - properties predefined in the class (selected in the **Class support** column) or added here

The **Remove data** and **Clear history** actions don't need any additional configuration. **Clear history** removes the history of changes of the filtered data.

For the **Modify data** action you can configure:
* **Set tag** - available for a class with assigned tags. Select a tag if you want to change the tag of all filtered data.
* **Set reserved** - changes the **reserved** field of the data
* **Modify properties** - sets values of the selected properties or removes them

![Task action](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/task-config-action.png)

The list of properties is filled with the properties defined in the class. You can also add more properties directly in this tab.

![Task properties](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/task-config-properties.png)

### Tasks used by schedules
A task used by a [schedule](https://github.com/databucket/databucket-server/wiki/Schedules) can't be removed; remove the schedule first. A change of the task (its action or filter) applies to the next run of the schedule.
