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

Your own rich filter replaces the filter of the view. **Reset to view's filter** (since 3.30.2) forgets it and brings back the filter of the view.

### Relative dates
Since 3.24.0 a date in a rule can be relative to now instead of a fixed day: click the clock icon next to the date picker and write e.g. `@now-2h`. The rule then means *modified more than 2 hours ago* every time the filter is used, also in a saved filter, a task or a [job](https://github.com/databucket/databucket-server/wiki/Jobs).

| Value | Means |
|---|---|
| `@now` | now |
| `@now-2h` | 2 hours ago |
| `@now-1d` | 1 day ago |
| `@now+1w` | in 1 week |

Units: `s` (seconds), `m` (minutes), `h` (hours), `d` (days), `w` (weeks). It works for **Created at**, **Modified at** and the date and datetime properties, with all comparison operators and **Between**. The calendar icon switches back to a fixed date. See [Functions](https://github.com/databucket/databucket-server/wiki/Functions#relative-dates).

### The filter as an API request
The last tab of the rich filter, **API request**, shows the filter as a request of the API, ready for an API client (Postman, Bruno) or an automated test: the URL of the bucket, the headers and the body with the rules in the format of [Rules](https://github.com/databucket/databucket-server/wiki/Rules), a rule per line. **JSON** copies the body, **curl** the whole request; replace `$TOKEN` with your token (see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API)).

The body is read-only: change the filter in the **Rules** tab. A filter that can't be written as rules is shown in the internal format of the rich filter (`logic`). This happens with a text value that the rules would read as a property or a field: a text starting with `$` (e.g. `$10`) or equal to a field name (e.g. `owner`). In your request write such a comparison with `in` and a one-element list, e.g. `["$.price", "in", ["$10"]]`, see [Rules](https://github.com/databucket/databucket-server/wiki/Rules#text-that-looks-like-a-field-or-a-property).

You can add new properties if you want to build rules on properties that are not on the properties list yet.

![Rich filter properties](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/rich-filter-properties.png)

Properties added this way are removed from the list when you change the view. To have them always available, define them in the data class in the project settings (see [Classes](https://github.com/databucket/databucket-server/wiki/Classes)).
