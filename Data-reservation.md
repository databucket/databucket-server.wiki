# Data reservation
### Required user role: MEMBER
The **Reservation** feature must be enabled on the view.

Reserving a data row marks it as yours (you become its **owner**), so that other users and automated tests don't use it at the same time.

Reservation is most useful in buckets with the **Protect orphaned data** option enabled (see [Buckets](https://github.com/databucket/databucket-server/wiki/Buckets)). In such buckets, **MEMBER** users see only the data reserved by them, while users with the **ADMIN** role still see all data. To take another data row, a **MEMBER** reserves it.

### Reserving free rows
Open the task execution dialog (the **Task execution** button in the table toolbar) and choose the action **Reserve data**. When the view has reservation but not tasks, the dialog is called **Reservation** and has only this action.
* **Number of data rows** - how many rows to reserve at once (1 to 1000),
* **Target owner** - the user to reserve the data for (only for users with the **ADMIN** role),
* **Random data rows** - reserve randomly chosen rows instead of the first ones.

Only free rows (not reserved by anyone) are reserved, among the rows matching the rules of the **Rules** tab. The rules start with the rich filter of the table; the search text and the column filters don't count. The bottom of the dialog shows how many free rows match the rules. Click **EXECUTE**; the message tells how many rows were reserved and how many free rows are left, e.g. *Reserved 4 data rows · 354 free rows match the rules now*.

### Reserving or releasing chosen rows
Select rows with their checkboxes (the view feature **Selection**) and click **Reserve** or **Release** in the toolbar (see [Navigation](https://github.com/databucket/databucket-server/wiki/Navigation#selected-rows)). **Reserve** makes you the owner of the selected rows that are not reserved yet; rows reserved by someone (also by you) stay as they are, and the message says how many were reserved, e.g. *Reserved 2 of 4 data rows, the others are already reserved*. To take over a row reserved by someone else, **Release** it first and then **Reserve** it — the change is recorded in the data history.

Automated tests can reserve data through the API, see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API).
