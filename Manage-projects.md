# Project management
### Required user role: SUPER

To work with Databucket, you first have to create a project. Projects are isolated from each other. You can assign multiple users to a project, and a user can be assigned to multiple projects.
You cannot remove a project: disable it instead.

![Projects](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/management/projects.PNG)

### Project fields: 
* **Id** - [unique] project id (*)
* **Enabled** - users can sign in only to enabled projects; signing in to a disabled project is refused with the message "The project is disabled!"
* **Name** - project name (*)
* **Description** - explanatory description
* **Expiration date** - end date of the project's activity; after it users can't sign in to the project
* **Users** - number of users assigned to the project; edit the row to select the users
* **Created at** - creation date and time
* **Created by** - creator name
* **Modified at** - last modification date and time (*)
* **Modified by** - last modifier (*)

(*) Displayed in the projects selection list.
