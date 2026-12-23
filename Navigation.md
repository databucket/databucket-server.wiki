### Required user role: MEMBER
This is the Databucket project view, where you work on the stored data.

![Working in the project](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/project-navigation.png)

* **Groups** - the groups of buckets you have access to. Buckets that belong to no group are shown in the automatic **Orphaned** group.
* **Bucket list** - the buckets of the selected group.
* **Bucket tabs** - the opened buckets. Drag a tab by its icon or name to change the order; Databucket remembers it for each project.
* **Views** - the views available for the active bucket, selected in the table toolbar. Each view defines the columns, the filter and the available features. For an admin the menu of the views ends with **Edit view**, which opens the active view in **Settings > Views**.
* **User profile** - your user name and roles; **Current project** - the active project; **Switch project** - your other projects, sorted by name (click one to switch; shown when you are assigned to at least two projects); switching between the light and dark theme (**Dark mode** / **Light mode**), and **Logout**. The browser tab shows the active project (*Databucket - &lt;project&gt;*).
* **Overview** - the buckets of the project with their numbers of rows and reserved rows and the size of their history; buckets without access can be asked for. See [Overview](https://github.com/databucket/databucket-server/wiki/Overview).
* **Swagger** - the API documentation (available for users with the **ROBOT** role). See [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API).
* **Info** - at the bottom of the side panel, also in **Settings** and **Management**: the application version, useful links and the technology stack.
* **Search** - the magnifier in the top bar, or **Ctrl+K** (**⌘K** on a Mac) on any page. See [Search](#search).
* **Data / Settings / Management** - the areas of the application, as icons in the top bar before the user profile, on every page; the current one is highlighted. **Settings** is the configuration of the current project (for users with the **ADMIN** role), **Management** the management of users and projects (for users with the **SUPER** role). A user who can open only the data doesn't see these icons.

### Linked items
In **Settings** and **Management** an item often points to others, e.g. a view to its columns and filter. While the item is only read, the arrow next to such a field, or in a row of a list, opens the other item on its own page; go back with the browser's **Back**. The arrows are not shown while you edit.

The tab **Used in** of columns, filters, classes, enums, icons, tasks and tags works the other way: it lists the items that use this one. Items used nowhere are grey and italic in the list.

### Search
**Search** takes you to a bucket, a row, a setting or a page without the mouse. The areas at the top of the window say where to look; choose one with a click or with **Tab** / **Shift+Tab**:

| Area | What it finds | For |
|---|---|---|
| **All** | everything below by name, the pages of the application and your other projects | everyone |
| **Data** | buckets, views (as *bucket › view*), rows by id and a text in the data of all buckets | everyone |
| **Settings** | the pages of Settings and their items: teams, users, classes, icons, enums, groups, buckets, tags, columns, filters, views, tasks and jobs | **ADMIN** |
| **Management** | the pages of Management, projects, and users by name or email (from 2 characters) | **SUPER** |

Names starting with the text come first, then those containing it. When no name contains the text, its letters don't have to be next to each other (*ordr* finds *orders*). With nothing typed, the search shows the buckets you opened last, and in **Settings** and **Management** their pages.

Choose with the arrow keys and **Enter**, or click; **Esc** closes the search.

![Search in all areas](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/quick-search-all.png)

#### A row by its id
* `15` or `#15` - the row 15 in the buckets you opened last,
* `orders 15` - the row 15 in the buckets with *orders* in the name.

The row opens with its details and is the only one in the table: the chip **Row 15** over the table says so. Remove the chip to see all the rows.

#### A text in the data of all buckets
In **Data**, type at least 3 characters: Databucket looks for the text in the data of all the buckets you have access to. In **All**, choose **Search the data of all buckets for "…"** at the end of the list.

Each bucket with the text shows the number of its rows (up to 100, then *more than 100 rows*) and the first 3 of them:
* **Enter** on the bucket opens its table with the text in the search field,
* **Enter** on a row opens its details.

Good to know:
* The text is searched in the same way as in the table, see [Searching](https://github.com/databucket/databucket-server/wiki/Searching).
* In a bucket with protected data you find only the rows reserved by you (an admin finds all of them).
* The filter of the view still applies when the bucket opens, so its table may show fewer rows than the search counted.
* A bucket is searched for at most 3 seconds, and all the buckets together for 10. A bucket there was no time for is marked *Not searched here*: open it to search in its table.

![Search in the data of all buckets](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/quick-search-data.png)

### Links
The address in the browser shows where you are, so you can copy it, share it or bookmark it:
* the active bucket: `<databucket url>/project/<project id>/bucket/<bucket name>`,
* a data row: `…/bucket/<bucket name>/data/<data id>` (see [Data details](https://github.com/databucket/databucket-server/wiki/Data-details#sharing-a-link)),
* the chosen item of a page of Settings or Management, e.g. `<databucket url>/project/<project id>/settings/jobs/780`.

A link of another of your projects switches to that project first.

## The data table
The toolbar of the table holds, from the left: the search field, **Refresh**, the **columns** button, **Import / Export** (⇅, a menu with the export and import of CSV files and the data generation), and the buttons of the other features enabled on the view (task execution, base filter, rich filter, adding data).

**Columns** - the columns button lists the columns of the view; uncheck a column to hide it. Drag a column header to move the column. Databucket remembers the order and visibility of the columns for each bucket and view, also after you sign in again on the same browser. **Reset columns** at the bottom of the columns menu restores the columns as defined in the view.

**Row actions** - click a row, and its actions show in the toolbar next to the view selector; right-click a row for the same actions in a menu: **Data details**, **Data history** (in buckets that collect history), **Duplicate data**, **Reserve** / **Release** and **Delete**, as enabled on the view.

**Editing** - with the view feature **Modifying**, double-click a cell (or press Enter) and change its value in place. The changes stay in the browser until **Save** (or Ctrl+S); leaving them for another bucket, view or page asks first. A row reserved by another user is locked: its lock icon or a double click asks **Edit anyway?** before it can be changed.

**Bucket info** - the info button of the toolbar shows the bucket, its tags with their ids and the properties of its class. For an admin the bucket, its class and the shown view are links to them in **Settings**.

**Copying a value** - double-click a cell to select its whole value, then copy it (Ctrl+C).

**Sorting** - click a column header to sort by the column. Properties are sorted by their value: numbers as numbers, texts alphabetically. The table starts with the default sort of the view (see [Views](https://github.com/databucket/databucket-server/wiki/Views)), or by id when the view has none.

**Remembered state** - the table keeps its search text, sort, column filters, page and rich filter for each bucket while you work: when you switch buckets, open the settings and come back, or reload the page. It is cleared when you close the browser tab, sign out or select another view. The number of rows per page is kept permanently for each bucket.

The pages of the project settings and of management remember the chosen item, its tab and the search of the list until you close the browser tab.

### Selected rows
Select rows with the checkboxes in the first column (the checkbox in the header selects the whole page); the checkboxes are shown when the view has the feature **Selection** (see [Views](https://github.com/databucket/databucket-server/wiki/Views)). The toolbar then shows how many rows are selected and the actions on them:
* **Copy as Markdown table** - copies the selected rows as a table: the visible columns in their order, the values as shown. Pasted into Mattermost, Slack or another Markdown editor, it shows as a table.
* **Set tag** - sets the chosen tag on the selected rows (with the **Modifying** feature).
* **Reserve** / **Release** - reserves the selected rows that are not reserved yet for you, or releases the selected rows (with the **Reservation** feature). See [Data reservation](https://github.com/databucket/databucket-server/wiki/Data-reservation).
* **Delete** - deletes the selected rows after a confirmation (with the **Removal** feature).

The selection is of the current page. To change all rows matching some rules, use a task (see [Task execution](https://github.com/databucket/databucket-server/wiki/Tasks-execution)).

## Settings and Management pages
**Settings** and **Management** open in the same frame as the data: the top bar with the area icons and the user profile, and the pages in the side panel (narrow it to the icons with the arrow at its top). The pages of **Settings** are in groups: **Access**, **Data model**, **Buckets**, **Presentation**, **Automation** and **History**.

Since 4.0.0 every page of **Settings** (except **Activity**) and **Management → Projects** and **Users** has the same layout: the list of the names on the left and the chosen item on the right, in tabs.

* **Details** - the fields of the item. The other tabs hold its lists (e.g. the **Items** of an enum, the **Properties** of a class) and what is linked to it (e.g. the **Users** of a team, the **Buckets** of a group), with their number in the tab.
* **Add** (**+** over the list) starts a new item; **Duplicate** next to it (columns, filters, tasks, views) starts a copy of the chosen one. **Refresh** reads the list again.
* **Edit**, **Delete** and the other actions of the chosen item are next to its name; right-click a name in the list for the same actions in a menu.
* An item is edited as a whole: **Edit** makes all its tabs editable, and one **Save** saves the changes of every tab (**Cancel** drops them). While a row of a list in a tab is being edited, **Save** is off: save or cancel the row first. Leaving unsaved changes, for another item or page, asks first.
* The question mark next to the title of the page says what its items are for.
* **Open data** (buckets and views) opens the table of the bucket in the data; for a view, with that view. A view shown in more buckets offers a menu of them.
