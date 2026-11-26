# Audit log
### Required user role: SUPER

Since 3.22.0 **Management → Audit log** shows the changes of the whole Databucket: of all projects and their settings, of the projects themselves and of the user accounts, plus the sign-ins and the other operations. It is the same list as [Settings → Activity](https://github.com/databucket/databucket-server/wiki/Activity) of a project (read there what each column and operation means), with:
* the column and the filter **Project** (in the table header, like the other filters); *(outside projects)* = the changes of user accounts (description, roles, projects, teams, password) and the sign-ins without a project,
* all users and all projects.

![Audit log](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/management/audit-log.png)

Click a row to see its changes; **⬇** exports the changes matching the filters (up to 10 000) as a CSV file.

Examples of what you find here:
* who gave a user the ADMIN role, and when - filter **Object** = User: `roles: MEMBER → ADMIN`,
* failed sign-ins - filter **Action** = `auth.signin-failed`, with the reason,
* who cleared a project or imported a dataset - **Action** = `project.clear`, `project.dataset-import`.

The changes are kept for `databucket.audit.retention-days` (365 days by default), see [Activity](https://github.com/databucket/databucket-server/wiki/Activity#how-long-changes-are-kept).
