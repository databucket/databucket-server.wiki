# Data export
### Required user role: MEMBER
The **Export** feature must be enabled on the view.

The **Import / Export** button (⇅) in the table toolbar, next to the columns button, opens a menu; its export items save the data as a CSV file:
* **Export CSV - current page** - the rows shown on the current page of the table,
* **Export CSV - all matching rows** - all rows that match the current search, base filter and rich filter, in the current sort order, up to 10 000 rows. When more rows match, Databucket exports the first 10 000 and tells you how many there are.

The file contains the visible columns, in the order shown in the table (see [Navigation](https://github.com/databucket/databucket-server/wiki/Navigation#the-data-table)), with the values as shown: tag and enum names instead of their ids. It is named after the bucket and the time of the export, e.g. `dev-users-2026-10-31-09-05-08.csv`.

The CSV uses commas as separators and UTF-8 encoding (with a byte order mark, so Excel reads national characters correctly). Excel with a regional setting that uses semicolons as the list separator (e.g. Polish) puts each row into one column when you open the file directly; use **Data → From Text/CSV** instead.

To import such a file back, see [Data import](https://github.com/databucket/databucket-server/wiki/Data-import).

![Export](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/export-data.png)
