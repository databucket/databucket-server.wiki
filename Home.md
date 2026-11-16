# Welcome to Databucket wiki!

**Databucket** is an open source Test Data Management tool. It helps you create and maintain test data and metadata for extensive tests across many projects, environments and integrated tools at the same time. Databucket stores data in flexible JSON structures, which makes it easy to keep up with test data that changes constantly during software development.

## Who is this wiki for?
This wiki is intended for people who use or administer Databucket. It explains every Databucket feature in detail. If anything is unclear, create a [GitHub issue](https://github.com/databucket/databucket-server/issues) with your question.

To install Databucket, start with [Installation](https://github.com/databucket/databucket-server/wiki/Installation). To connect your tests, see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API) and the [clients](https://github.com/databucket/databucket-server/wiki/Clients) for Java, Python and JavaScript.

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
