# Data filtering
### Required user role: MEMBER
There are two types of data filters, each enabled by its own feature on the view:
* **Filter** - the base filter on table columns,
* **Rich filter** - filters built from rules on fields and properties.

Both types can be used together. When you define rules in both, the data is filtered as `(base filter) and (rich filter)`.

The table remembers both filters for each bucket until you close the browser tab or select another view; selecting a view starts with the filter defined in it.

![Filters](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/filters.png)

## Base filter
These are filters on the visible columns. To define one, first show the filter row by clicking the base filter icon. A yellow filter icon means that a filter is set on some column. Hiding the filter row turns the column filters off.

The tables in **Settings** and **Management** filter the same way (since 3.16.2): the filter icon shows the filter row, turns yellow while some column is filtered, and hiding the row clears the filters.

## Rich filter
In the rich filter you can define almost any filter you want. Build its rules from the fields and properties of the bucket.

![Rich filter rules](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/rich-filter-rules.png)

You can also load a predefined filter (see [Filters](https://github.com/databucket/databucket-server/wiki/Filters)) and adjust it.

### The filter as an API request
The last tab of the rich filter, **API request**, shows the filter as a request of the API, ready for an API client (Postman, Bruno) or an automated test: the URL of the bucket, the headers and the body with the rules in the format of [Rules](https://github.com/databucket/databucket-server/wiki/Rules), a rule per line. **JSON** copies the body, **curl** the whole request; replace `$TOKEN` with your token (see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API)).

The body is read-only: change the filter in the **Rules** tab. A filter that can't be written as rules is shown in the internal format of the rich filter (`logic`). This happens with a text value that the rules would read as a property or a field: a text starting with `$` (e.g. `$10`) or equal to a field name (e.g. `owner`). In your request write such a comparison with `in` and a one-element list, e.g. `["$.price", "in", ["$10"]]`, see [Rules](https://github.com/databucket/databucket-server/wiki/Rules#text-that-looks-like-a-field-or-a-property).

You can add new properties if you want to build rules on properties that are not on the properties list yet.

![Rich filter properties](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/rich-filter-properties.png)

Properties added this way are removed from the list when you change the view. To have them always available, define them in the data class in the project settings (see [Classes](https://github.com/databucket/databucket-server/wiki/Classes)).
