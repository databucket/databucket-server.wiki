# Defining views in the project
### Required user role: ADMIN

You need to define views to see bucket data. Use **Duplicate** (over the list, next to **Add**) to create a new view from the chosen one. **Open data** (next to the name of the chosen view) opens the table of its bucket with the view; a view shown in more buckets offers a menu of them. In the data, **Edit view** at the end of the menu of the views brings you back here.

![Views](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/views.PNG)

### View fields: 
* **Name** - view name (shown in the view list)
* **Description** - explanatory description (shown in the header of the data table)
* **Columns** - columns definition
* **Filter** - filter definition
* **Default sort** - the sort the data table starts with: one of the view's columns that can be sorted, ascending or descending; empty = by id. Users can sort the table differently, and their own sort is remembered (see [Navigation](https://github.com/databucket/databucket-server/wiki/Navigation)). Through the API the value has the format of the `sort` parameter, e.g. `desc(modifiedAt)` or `asc($.lastName)`.
* **Show in buckets** - number of buckets for which the view is available
* **Show by classes** - number of classes for which the view is available
* **Access for user** - number of users assigned to the view directly
* **Access via role** - role with access to the view (ADMIN or MEMBER); the role or a higher one, so MEMBER also lets in admins and SUPER users
* **Access via team** - number of teams with access to the view
* **Enabled features** - number of features enabled for the view
* **Modified by** - last modifier
* **Modified at** - last modification date and time

See [User roles & permissions](https://github.com/databucket/databucket-server/wiki/User-roles-&-permissions) for how the access fields are combined.

### View features:
* **Search** - search data by properties
* **Filter** - filter data in the table columns
* **Rich filter** - filter data with the rich filter dialog (see [Filtering](https://github.com/databucket/databucket-server/wiki/Filtering))
* **Details** - show the data details dialog
* **Creation** - create data
* **Modifying** - edit data
* **Duplicate** - create a copy of a data row (with the same tag, reservation and properties)
* **Removal** - delete data
* **History** - show the data history dialog
* **Tasks** - run tasks (modify, remove, clear history)
* **Reservation** - reserve data: the **Reserve data** action of the task execution, and **Reserve** / **Release** of selected rows
* **Available tags** - show the list of tags available in the bucket
* **Import** - import data from a CSV file (see [Data import](https://github.com/databucket/databucket-server/wiki/Data-import))
* **Export** - export data to a CSV file (see [Data export](https://github.com/databucket/databucket-server/wiki/Data-export))
* **Generate** - generate random data rows (see [Data generation](https://github.com/databucket/databucket-server/wiki/Data-generation)). Since 3.20.0; views created earlier don't have it: enable it where it is wanted
* **Compact row actions** - removed in 4.0.0 with the classic table: the actions of a row are in its right-click menu now (see [Navigation](https://github.com/databucket/databucket-server/wiki/Navigation)). Views that had it keep working
* **Selection** - the checkboxes of the data rows, to act on the selected rows (see [Navigation](https://github.com/databucket/databucket-server/wiki/Navigation#selected-rows)). Views created before 3.13.1 don't have it: enable it where the checkboxes are wanted
