# Welcome to Databucket wiki!

**Databucket** is an open source Test Data Management tool. It helps you create and maintain test data and metadata for extensive tests across many projects, environments and integrated tools at the same time. Databucket stores data in flexible JSON structures, which makes it easy to keep up with test data that changes constantly during software development.

## Who is this wiki for?
This wiki is intended for people who use or administer Databucket. It explains every Databucket feature in detail. If anything is unclear, create a [GitHub issue](https://github.com/databucket/databucket-server/issues) with your question.

To install Databucket, start with [Installation](https://github.com/databucket/databucket-server/wiki/Installation). To connect your tests, see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API) and the [clients](https://github.com/databucket/databucket-server/wiki/Clients) for Java, Python and JavaScript.

## See it in action

**Build filters visually**  
Combine rules on any field, also deep inside nested JSON. Databucket shows the resulting query and how many records match before you apply it. See [Rules](https://github.com/databucket/databucket-server/wiki/Rules).

<picture>
  <source srcset="https://raw.githubusercontent.com/databucket/databucket-server-wiki-resources/master/resources/animations/rules-dark.webp" media="(prefers-color-scheme: dark)">
  <img src="https://raw.githubusercontent.com/databucket/databucket-server-wiki-resources/master/resources/animations/rules-light.webp" alt="Animation: two rules are added in the rich filter, then the API request tab shows them as a request" width="800">
</picture>

**Everything about a record**  
Open a record to read and edit its JSON, filter it with a JSON path and save a changed value. See [Data details](https://github.com/databucket/databucket-server/wiki/Data-details).

<picture>
  <source srcset="https://raw.githubusercontent.com/databucket/databucket-server-wiki-resources/master/resources/animations/details-filter-dark.webp" media="(prefers-color-scheme: dark)">
  <img src="https://raw.githubusercontent.com/databucket/databucket-server-wiki-resources/master/resources/animations/details-filter-light.webp" alt="Animation: a record opened in Data details, filtered by a JSON path, a value changed and saved" width="800">
</picture>

**See exactly what changed**  
Compare any two versions of a record side by side. See [Data history](https://github.com/databucket/databucket-server/wiki/Data-history).

<picture>
  <source srcset="https://raw.githubusercontent.com/databucket/databucket-server-wiki-resources/master/resources/animations/history-dark.webp" media="(prefers-color-scheme: dark)">
  <img src="https://raw.githubusercontent.com/databucket/databucket-server-wiki-resources/master/resources/animations/history-light.webp" alt="Animation: Data history of a row, two versions compared, a folded part unfolded" width="800">
</picture>

**Reserve data in a few clicks**  
Select rows in the table and reserve them with one click. Reserved records belong to one user or test until they are released, the same as through the API. See [Data reservation](https://github.com/databucket/databucket-server/wiki/Data-reservation).

<picture>
  <source srcset="https://raw.githubusercontent.com/databucket/databucket-server-wiki-resources/master/resources/animations/reserve-rows-dark.webp" media="(prefers-color-scheme: dark)">
  <img src="https://raw.githubusercontent.com/databucket/databucket-server-wiki-resources/master/resources/animations/reserve-rows-light.webp" alt="Animation: three rows selected in the table and reserved with one click" width="800">
</picture>

## Key features
**Multi-tenant client-server architecture**
- Easy integration through a REST API (with Swagger documentation).
- Data of different projects is isolated from each other.
- One user can work in several projects.

**Two-tier permissions**
- Access by user roles.
- Access to groups, buckets and views defined per user, role and team.

**Accounts and sign-in**
- Sign in with a user name and password, or with [single sign-on](https://github.com/databucket/databucket-server/wiki/Single-sign-on) (Microsoft Entra ID, Google, Okta, Keycloak or any OpenID Connect provider).
- Self-registration with email confirmation and password reset by email (see [Account](https://github.com/databucket/databucket-server/wiki/Account)).

**Rich data filtering**
- Searching in properties.
- Filtering on table columns.
- Rich filters built from rules on fields and properties.

**Data history**
- Collecting data changes allows detailed tracking of how data was created and modified.

**Data reservation**
- Access to data by reservation.
- Optional hiding of data reserved by nobody (orphaned data).

**Tasks**
- Modifying, removing or clearing the history of many data rows at once.

## What to use it for?
**Test data**
- Flexible data structure.
- All test data stored in one place.
- Ready-to-use methods for dynamic data.
- Easy work on unique data.
- Team members and automated tests can work on the same data at the same time.
- Ready for tests that require a sophisticated approach.

**Configuration**
- Parameters independent of the code.
- Quick searching and updating.
