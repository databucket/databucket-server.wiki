# Data details
### Required user role: MEMBER
The **Details** feature must be enabled on the view.

The table shows only a part of a data row. The data details dialog shows everything about the row, except its history.

![Data details button](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/data-details-dialog-icon.png)

In the data details dialog you can modify the properties stored as a JSON structure. When the structure is incorrect, the dialog shows an error message.

![Data details dialog](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/data-details-dialog.png)

The dialog also lets you:
* **filter the properties with a JSONPath** expression to see only a part of a large structure (the ✕ at the start of the field clears it),
* **copy the content** of the properties,
* **choose the JSON colors** (the palette button): three palettes for the light theme and three for the dark one; the browser remembers the choice for each theme, and the [data history](https://github.com/databucket/databucket-server/wiki/Data-history) shows the JSON in the same colors,
* **copy a direct link to the data** - the link (`<databucket url>/project/<project id>/bucket/<bucket name>/data/<data id>`, optionally followed by a JSONPath) opens the table of the bucket with the details of the row, which is handy for sharing a data row with your team (see [Sharing a link](#sharing-a-link)); while the details are open, the address of the browser shows the same link,
* **open the details in a new tab** - the same link in a new browser tab,
* make the dialog **smaller** or **larger**.

## Sharing a link
Anyone who opens the link must sign in to Databucket (with a password or single sign-on); after signing in, the link opens. They see the data only when they have access to its bucket.

The link always opens the data of its project. When the person who opens it is working in another project, Databucket switches to the project of the link first, as when changing the project in the menu (other open Databucket tabs switch too). When they don't belong to that project, they get a message instead of the data.
