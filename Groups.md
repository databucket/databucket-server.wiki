# Defining groups in the project
### Required user role: ADMIN

Creating groups is optional. Groups help organize buckets in the Databucket web application. Use **Duplicate** (over the list, next to **Add**) to create a copy of the chosen group: the same short name and buckets, the name followed by `copy`.

When at least one group is defined, buckets that the user can see but that aren't in any of the user's groups are shown in an automatic group **Orphaned** (short name **ORP**). It isn't defined in the settings and disappears when every bucket belongs to a group.

![Groups](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/groups.PNG)

### Group fields: 
* **Short name** - short group name (1-5 characters) (*)
* **Name** - group name (5-30 characters) (*)
* **Description** - explanatory description (*)
* **Assigned buckets** - number of buckets assigned to the group
* **Access for user** - number of users assigned to the group directly
* **Access via role** - role with access to the group (ADMIN or MEMBER); the role or a higher one, so MEMBER also lets in admins and SUPER users
* **Access via team** - number of teams with access to the group
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier (*)
* **Modified at** - last modification date and time (*)

(*) Displayed in the group selection window.

See [User roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions) for how the access fields are combined.
