# Dictionary

Explanations of the names used in Databucket.

* **project** - an isolated workspace with its own buckets, users, teams and settings. A user can be assigned to many projects.
* **bucket** - the place where the data is stored. Configured by **ADMIN** in the project settings.
* **group** - a set of buckets shown together in the bucket list. Buckets that belong to no group are shown in the automatic **Orphaned** group.
* **field** - a data field stored as a separate column of the bucket (id, tag, reserved, owner, created/modified by and at).
* **property** - a data field stored as a part of the JSON structure (all properties are stored in the **properties** column).
* **class** - a data class: the list of properties predefined for a type of bucket.
* **enum** - a list of predefined values for a property.
* **tag** - a label that can be set on a data row, e.g. to mark its state.
* **reservation** - marks a data row as reserved by a user (the **owner**), so other users and tests don't take it at the same time.
* **columns** - the list of columns used by a view.
* **filter** - a list of rules to filter data by fields and/or properties.
* **view** - a data view: keeps information about columns, filter and available features. Many views can be assigned to one bucket.
* **feature** - an option enabled on a view, e.g. searching, creating data, reservation or history.
* **task** - a predefined action that modifies or removes many data rows, or clears their history.
* **team** - a group of users. Teams are used to grant access to buckets and views.
* **icon** - a built-in or custom SVG icon shown next to a bucket.
* **role** - a user role: **SUPER**, **ADMIN**, **MEMBER** or **ROBOT**. Read more about roles in [User roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions).
