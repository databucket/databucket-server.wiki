# Searching in properties
### Required user role: MEMBER
The **Search** feature must be enabled on the view.

The search shows the rows that contain the typed text. It looks in:

| Where | How |
|---|---|
| **Properties** | any part of the text, in all the properties of the row: also nested ones, lists, and those without a column in the view. Numbers and `true` / `false` are found as text. The names of the properties are searched too: `email` finds every row that has a property with this name |
| **Id** | the whole number, e.g. `125` (since 3.30.2) |
| **Tag** | a part of the name of the tag (since 3.30.2) |

It does not look in: reserved, owner, created by, created at, modified by, modified at. To find rows by them, use the [filters](https://github.com/databucket/databucket-server/wiki/Filtering).

Good to know:
* Upper and lower case don't matter (since 3.30.2), accents do: `zoe` doesn't find `Zoë`.
* The text is searched as one piece, with its spaces: `john smith` finds only properties with exactly these words next to each other, not a first name and a last name in two properties.
* A property with a list of values (enum) is searched by the stored value, not by the text shown in the table.
* The characters `%` and `_` are searched as they are.

The search text stays when you switch buckets, open the settings and come back, or reload the page, until you close the browser tab or select another view (see [Navigation](https://github.com/databucket/databucket-server/wiki/Navigation#the-data-table)).

![Search](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/search-properties.PNG)
