# Users in the project
### Required user role: ADMIN

The **Users** tab of the project settings lists the users assigned to the project. Here you assign them to [teams](https://github.com/databucket/databucket-server/wiki/Teams), which then gives them the permissions granted to those teams, and give them [API tokens](#api-tokens) for AI agents and robots.

User accounts, their roles and their projects are managed by a SUPER user on the management site (see [Manage users](https://github.com/databucket/databucket-server/wiki/Manage-users)). That's why in this tab you can't add users or change their roles: the roles are shown for information only.

### User fields: 
* **State** - icon showing whether the user is active, disabled or expired
* **Name** - user name
* **Roles** - user roles (read-only, see [User roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions))
* **Teams** - the teams the user is assigned to: the **Teams** tab
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier
* **Modified at** - last modification date and time

## API tokens
Since 4.3.0. An **API token** lets an [AI agent](https://github.com/databucket/databucket-server/wiki/AI-agents) or a robot (a CI pipeline, a test framework) call the API and the MCP server as a user of the project for weeks or months, without signing in again every day. Choose the user in the list and open the tab **API tokens**.

![API tokens](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/api-tokens.png)

* **Create token** - give the token a name (what it is for, e.g. *Claude Code* or *CI pipeline*) and choose how long it is valid: 30, 90 or 365 days, or until a date. The longest validity is set in the configuration (`databucket.api-tokens.max-days`, 365 by default, see [Installation](https://github.com/databucket/databucket-server/wiki/Installation)); there are no tokens without an end.
* The token (`dbk_...`) is **shown only once**, right after it is created: copy it with the button next to it and keep it like a password. Databucket keeps only a fingerprint (hash) of it, so nobody can read it again - not even an admin.
* The list shows the name, the beginning of the token, when it expires, when it was last used (updated every few minutes) and who created it and when.
* **Revoke** (the icon at the end of the row) - the token stops working at once.

Send the token in the header `Authorization: Bearer dbk_...` - to the [API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API) or to the [MCP server](https://github.com/databucket/databucket-server/wiki/AI-agents#get-a-token), like a token from the sign-in.

A token:
* acts **as its user**, with the user's current role (see [User roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions)) and access to buckets, and **only in this project**. Changes are recorded under the user's name in the [data history](https://github.com/databucket/databucket-server/wiki/Data-history). For an AI agent, create a separate user with the **AGENT** role and give the token to that user.
* stops working when it expires or is revoked, or when its user is disabled, expires, is deleted or leaves the project. Deleting the user or the project, or taking the user out of the project, removes the user's tokens there.
* can't be used to create other tokens or to sign in to another project (**403**): a token can't outlive its end or its project.

A user can have up to 20 tokens in a project, with different names. Only a SUPER user can create a token for a SUPER user. Creating and revoking tokens is recorded in the [Activity](https://github.com/databucket/databucket-server/wiki/Activity) (object *API token*).

Through the API (ADMIN): `GET` and `POST /api/users/{userId}/api-tokens` (body `{"name": "CI pipeline", "days": 90}` or `{"name": "...", "expiresAt": "2027-03-31T23:59:59Z"}`; the response holds the `token`), `DELETE /api/users/{userId}/api-tokens/{id}`.
