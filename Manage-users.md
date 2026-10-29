# User management
### Required user role: SUPER

Here, you create and modify user accounts, assign their roles and projects, and reset their passwords. You can't change a user name, and you can't delete a user: disable the account instead.

![Users](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/management/users.PNG)

### User fields: 
* **Id** - [unique] user id
* **State** - icon showing whether the user is active, disabled or expired
* **Enabled** - only enabled users can sign in
* **Name** - [unique] user name, set when the user is created (*)
* **Email** - [unique] email address, used for the password reset and for [Single sign-on](https://github.com/databucket/databucket-server/wiki/Single-sign-on); emails are compared case-insensitively
* **Description** - explanatory description
* **Roles** - user roles, see [User roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions) (*)
* **Projects** - number of projects the user is assigned to; edit the row to select the projects
* **Expiration date** - end date of the user's access; after it the user can't sign in
* **Created at** - creation date and time
* **Created by** - creator name
* **Modified at** - last modification date and time (*)
* **Modified by** - last modifier (*)

(*) Displayed in the users selection dialog.

### Reset password
The **Reset Password** action generates a new random password for the user. Type the user name to confirm, then copy the new password and pass it to the user securely. The user has to change it at the next sign-in.

Users with an email address can also reset their password themselves with the **Forgot your password?** link on the login page.

### Users who sign up themselves
When self-registration is used, the new account gets the **MEMBER** role and stays disabled until the user confirms their email address with the link sent to them. A SUPER user still has to assign the user to projects.

### Single sign-on
With [Single sign-on](https://github.com/databucket/databucket-server/wiki/Single-sign-on) enabled, a person signs in with an existing Databucket account that has the same email as at the identity provider. Accounts aren't created automatically, so create the user here first and enter their email.
