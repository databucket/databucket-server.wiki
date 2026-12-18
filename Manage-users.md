# User management
### Required user role: SUPER

Here, you create and modify user accounts, assign their roles and projects, reset their passwords and delete accounts. You can't change a user name.

![Users](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/management/users.PNG)

### User fields: 
* **Id** - [unique] user id
* **State** - icon showing whether the user is active, disabled or expired
* **Enabled** - only enabled users can sign in
* **Name** - [unique] user name, set when the user is created (*)
* **Email** - [unique] email address, used for the password reset and for [Single sign-on](https://github.com/databucket/databucket-server/wiki/Single-sign-on); emails are compared case-insensitively
* **Description** - explanatory description
* **Role** - the user's role, one of SUPER, ADMIN, MEMBER, ROBOT, AGENT; a higher role includes the lower ones, see [User roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions) (*)
* **Projects** - the projects the user is assigned to: the **Projects** tab
* **Expiration date** - end date of the user's access; after it the user can't sign in
* **Created at** - creation date and time
* **Created by** - creator name
* **Modified at** - last modification date and time (*)
* **Modified by** - last modifier (*)

(*) Displayed in the users selection dialog.

Every change of a user (description, role, projects, teams, password) is in the [audit log](https://github.com/databucket/databucket-server/wiki/Audit-log), with who made it.

### Reset password
The **Reset password** action of the chosen user generates a new random password. Type the user name to confirm, then copy the new password and pass it to the user securely. With **Force password change at next sign-in** (a choice since 4.0.0; on by default, off for ROBOT and AGENT users, who use only the API) the user has to set an own password at the next sign-in.

Users with an email address can also reset their password themselves with the **Forgot your password?** link on the login page.

### Delete a user
Since 3.29.0 the **Delete** action deletes a user account. Type the user name to confirm. Databucket keeps the user names in `created_by`, `modified_by` and `reserved_by` of the data, in the [data history](https://github.com/databucket/databucket-server/wiki/Data-history) and in the [audit log](https://github.com/databucket/databucket-server/wiki/Audit-log), so a deleted account is not removed from the database:
* it can't sign in any more, and the tokens it already has stop working,
* it disappears from the users lists and loses its projects, teams and the assignments to buckets, views and groups,
* its email is cleared, so the address can be used for a new account,
* its name stays taken: the history and the audit log still point to the right person.

You can't delete your own account, nor a user that [jobs](https://github.com/databucket/databucket-server/wiki/Jobs) run as: the message lists the jobs; save them as another user or delete them first. Rows reserved by the deleted user stay reserved; an admin can release them.

API: `DELETE /api/manage/users/{id}` (SUPER).

To block an account for a while instead, disable it (**Enabled**) or set an **Expiration date**.

### Restore a deleted user
Since 3.29.3 a deleted user can be brought back, e.g. after a deletion by mistake or when a person returns. Add a user with the name of the deleted one (**Add**, fill in the details, **Save**): Databucket asks whether to restore that user. **Restore** brings back the same account with the values you entered (email, description, role, projects, enabled, expiration), so the data history, the audit log and `created_by`, `modified_by` and `reserved_by` point to it again. **Cancel** keeps the new user open to choose another name.
* The password is not restored: set a new one with **Reset password**, as for a new user.
* Tokens issued before the deletion stay invalid: the user signs in again.
* Teams and the assignments to buckets, views and groups are not restored; assign them again.
* The email must not be used by another account.

The audit log records it as **RESTORE**. API: `POST /api/manage/users?restore=true` with the same body as creating a user (SUPER); without the parameter the name of a deleted user is refused with `406` and `"deletedUser": true`.

### Users who sign up themselves
When self-registration is used, the new account gets the **MEMBER** role and stays disabled until the user confirms their email address with the link sent to them. A SUPER user still has to assign the user to projects.

Since 3.11.0 the SUPER users (enabled, with an email) get an email about every new account, from the sign-up or from [SSO self-registration](https://github.com/databucket/databucket-server/wiki/Single-sign-on#self-registration), with the **Public** projects the person asked for and their message. Nothing is stored: the email is the request. Assign the projects here (edit the user), if you agree.

### Single sign-on
With [Single sign-on](https://github.com/databucket/databucket-server/wiki/Single-sign-on) enabled, a person signs in with an existing Databucket account that has the same email as at the identity provider. Create the user here first and enter their email, or let people create their accounts themselves with [SSO self-registration](https://github.com/databucket/databucket-server/wiki/Single-sign-on#self-registration).
