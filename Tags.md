# Defining tags in the project
### Required user role: ADMIN

Creating tags is optional. Each data row in a bucket has a tag field, which is used to filter data. Filtering by tag is much faster than filtering by properties.

A tag is available in a bucket when it is assigned to the bucket directly or to the bucket's class. When the **Available tags** feature is enabled for a view (see [Views](https://github.com/databucket/databucket-server/wiki/Views)), users can see the list of the bucket's tags in the data table toolbar.

![Tags](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/settings/tags.PNG)

### Tag fields: 
* **Id** - [unique] tag id
* **Name** - tag name
* **Description** - explanatory description
* **Available for buckets** - number of buckets the tag is directly assigned to
* **Available by classes** - number of classes the tag is assigned to
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier
* **Modified at** - last modification date and time

The tab **Used in** shows the filters, tasks and jobs that use the tag. Such a tag can't be removed (since 4.5.0). A tag that is only on data rows can be removed; the rows keep its id.
