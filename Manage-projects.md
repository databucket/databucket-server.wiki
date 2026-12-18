# Project management
### Required user role: SUPER

To work with Databucket, you first have to create a project. Projects are isolated from each other. You can assign multiple users to a project, and a user can be assigned to multiple projects.

![Projects](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/management/projects.PNG)

### Project fields: 
* **Id** - [unique] project id (*)
* **Enabled** - users can sign in only to enabled projects; signing in to a disabled project is refused with the message "The project is disabled!"
* **Name** - project name (*)
* **Description** - explanatory description
* **Public** - new users can ask for access to the project while registering (the sign-up, or [SSO self-registration](https://github.com/databucket/databucket-server/wiki/Single-sign-on#self-registration)); the name and description of a public project are shown on the registration form to anyone. The SUPER users get the request by email.
* **Expiration date** - end date of the project's activity; after it users can't sign in to the project
* **Users** - the users assigned to the project: the **Users** tab
* **Created at** - creation date and time
* **Created by** - creator name
* **Modified at** - last modification date and time (*)
* **Modified by** - last modifier (*)

(*) Displayed in the projects selection list.

### Actions
The actions of the chosen project are next to its name, and in the menu of the right mouse button on the list (see [Settings and Management pages](https://github.com/databucket/databucket-server/wiki/Navigation#settings-and-management-pages)):
* **Edit** - change the project's fields and users
* **Import / Export dataset** (⇅) - a menu with **Import dataset…**, to fill an empty project with a dataset (see below; greyed out when the project isn't empty), and **Export dataset**, to download the project's content as a dataset file (greyed out for an empty project)
* **Clear project** - remove all the content of the project: buckets with their data and history, views, columns, filters, classes, enums, tags, groups, teams, tasks, jobs and icons. The project and its users stay. The dialog shows what the project holds and asks you to type the project's name to confirm. This can't be undone.
* **Delete** - delete the project; only an empty project can be deleted, so clear it first

## Datasets
A dataset is the content of a project in one JSON file: the project's structure (classes, enums, tags, groups, buckets, columns, filters, views, tasks, [jobs](https://github.com/databucket/databucket-server/wiki/Jobs), teams, icons) and the data rows of its buckets. Use datasets to start a project with example data, or to keep a project for a training or a demo in a file and recreate it whenever you need it.

An exported dataset holds no users: after the import, assign users to the project and to its teams. A dataset can list its own users (as DEMO does): those that don't exist yet are created with the password and role of the dataset, existing users keep theirs, and all of them get access to the project. A dataset can also hold a history of changes: it is replayed after the data is created, by the users of the dataset, and back-dated to the days before the import.

### Importing a dataset
**Import dataset** fills an **empty** project. You can choose:
* **a built-in dataset** - shipped with Databucket. **DEMO** is an example project: users of a tested application in dev, int and prd environments (1074 in each, with country flags, payment and account icons), scheduler, jobs and configuration buckets, with tags, enums, filters, views and tasks, 3658 data rows with a history of 30 days, and the demo users `demo-admin` (ADMIN), `demo-member` (MEMBER) and `demo-robot` (ROBOT), password `test`.
* **a dataset of the server** (marked *server*) - a file from the folder set in the configuration with `databucket.datasets-dir` (see [Installation](https://github.com/databucket/databucket-server/wiki/Installation)). A file named like a built-in dataset replaces it.
* **From a file…** - a dataset file from your disk, e.g. a project exported before. The dialog shows its name, description and what it holds before you import it. The file can be up to 50 MB.

The data rows are created by you; rows that are reserved in the dataset are reserved for you, and you join the teams of the dataset.

Every dataset is checked before anything is created: its objects must be valid as if they were saved in the settings (names, sizes, safe icons) and they may refer only to objects of the same dataset. When something is wrong, the dialog lists the problems, for example:
```
The dataset can't be imported:
Icon evil: structure: The icon contains a forbidden element: script
View - all -: refers to a missing columns 999
```
The import runs in one transaction: when it fails, the project stays empty.

The import runs on the server in the background and the dialog waits for its result: a large dataset (e.g. DEMO with its history) can take a minute, also behind a proxy that would stop waiting for an answer. Only one import into a project runs at a time.

Over the API (SUPER), `POST /api/manage/projects/{id}/datasets/{datasetId}` (a built-in or server dataset) and `POST /api/manage/projects/{id}/dataset` (a file as the JSON body) answer when the import is done. With `?background=true` they answer `202` at once with the import's `id`; `GET /api/manage/projects/{id}/dataset-imports/{importId}` gives its `state`: `RUNNING`, `DONE` (with `rows`) or `FAILED` (with `message`).

### Exporting a project
**Export dataset** downloads the project as `<project name>.json` in the same format. Objects deleted before are not exported, and references to them are removed, so the file can always be imported again. You can put the file into the server's datasets folder, keep it on your disk, or edit it, e.g. to change the description.

Since 3.24.1 a dataset also holds the project's [jobs](https://github.com/databucket/databucket-server/wiki/Jobs) (cron, keyword, rules). They are imported **disabled**: the cron runs a job as the admin who saved it last, so an admin of the new project checks each job and enables it (and becomes the user it runs as). Running a job by its keyword or by **Run** works at once.

A dataset file starts with its format version (`"format": 2` since 3.13.1, which added the users and the history; files of format 1 are read too). A file of a newer format than the running Databucket reads is refused with a message saying so.
