# Defining buckets in the project
### Required user role: ADMIN

A bucket is the primary item in Databucket. It stores data and the history of its changes.

![Buckets](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/buckets.PNG)

### Bucket fields: 
* **Icon** - representative icon: a built-in icon (optionally with a colour) or a custom SVG icon (see [Icons](https://github.com/databucket/databucket-server/wiki/Icons))
* **Name** - [unique] bucket name (*)
* **Description** - explanatory description (*)
* **Class support** - class name (links columns or filters dedicated to this class)
* **Show in groups** - number of groups the bucket is shown in
* **Protect orphaned data** - a MEMBER can see only the data reserved by them (and only their history), an ADMIN sees all data
* **Collect data history** - enables/disables collecting the data history
* **Limit data history** - how many of the latest history entries of each data row are kept; older entries are removed every night, the entry of the creation of the row always stays. Empty: all (see [Data history](https://github.com/databucket/databucket-server/wiki/Data-history))
* **Visible in Overview** - the bucket is listed in [Overview](https://github.com/databucket/databucket-server/wiki/Overview) also for users without access, who can ask for it (on by default)
* **Access for users** - number of users assigned to the bucket directly
* **Access via role** - role with access to the bucket (ADMIN or MEMBER); the role or a higher one, so MEMBER also lets in admins and SUPER users
* **Access via teams** - number of teams with access to the bucket
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier (*)
* **Modified at** - last modification date and time (*)

(*) Displayed in the bucket selection window.

See [User roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions) for how the access fields are combined.
