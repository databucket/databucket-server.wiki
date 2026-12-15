# Searching in properties
### Required user role: MEMBER
The **Search** feature must be enabled on the view.

You can search data by all its properties. Since 3.30.2 the search ignores case and also finds:
* a row by its **id** (the whole number, e.g. `125`),
* the rows of a **tag** by a part of its name.

The characters `%` and `_` are searched as they are. The search skips the fields: reserved, owner, createdBy, createdAt, modifiedBy, modifiedAt.

The search text stays when you switch buckets, open the settings and come back, or reload the page, until you close the browser tab or select another view (see [Navigation](https://github.com/databucket/databucket-server/wiki/Navigation#the-data-table)).

![Search](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/search-properties.PNG)
