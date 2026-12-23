## Prerequisites

**Java 17**

Databucket server runs on Java 17 or newer.

**PostgreSQL database**

Databucket works only with a PostgreSQL server; it relies on PostgreSQL features (`jsonb`, triggers). The current version is developed and tested on PostgreSQL 18. Before configuration, create an empty database dedicated only to Databucket, and a user that owns it.

**Databucket server JAR file**

Download the latest Databucket server release from the [Releases](https://github.com/databucket/databucket-server/releases/latest) page, use the [Docker image](#docker), or build it yourself as described in the [README.md](https://github.com/databucket/databucket-server/blob/master/README.md). The JAR contains both the server and the web application.

## Configuration
Before you run Databucket server using the **databucket-server-3.x.x.jar** file, prepare a configuration file and save it as **application-profile_name.yaml** in the directory you run Databucket from, where **profile_name** is the name used in the run command. You can keep several such files with different profile names, e.g. **application-test.yaml** and **application-prd.yaml**, and use one or the other depending on your needs.

Here you can see an example base configuration:
```yaml
jwt:
  secret: change-me-to-a-random-text-of-at-least-32-characters # signs the users' sign-in tokens
  expire.hours: 24 # how long a sign-in is valid

server:
  port: 8080 # Databucket server port
  servlet.context-path: / # Databucket url suffix. If your base Databucket url is localhost:8080/test, then this path should be set as /test

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/databucket # PostgreSQL connection string
    username: username # database user name
    password: userpassword # database user password
```

**`jwt.secret`** is required and must be your own, at least **32 characters** long: since 3.20.2 Databucket doesn't start without it, with a shorter one, or with a published one (the old built-in value, the example above). Whoever knows it can sign in as any user. Generate a random one, e.g. with `openssl rand -base64 48`. Changing it later signs out all users. When you run several Databucket instances, all of them must use the same secret.

**Optional settings**

* **Password of the user `super`** (since 3.26.3) - the password of the default SUPER account that Databucket creates on the first start, on an empty database (see [Database initialization](#database-initialization)). Without it, Databucket generates a random password and writes it once to the startup log. Set it before the first start; later it does nothing, the account already exists.
```yaml
databucket:
  super-password: <your own password>   # or the environment variable DATABUCKET_SUPER_PASSWORD
```

* **Emails** (registration confirmation, account activation, forgot password links, temporary passwords and requests for access to buckets from [Overview](https://github.com/databucket/databucket-server/wiki/Overview)) are sent through the SMTP server configured in `spring.mail`:
```yaml
spring:
  mail:
    host: smtp.example.com
    port: 587
    username: username
    password: password
    from: databucket@example.com
    properties.mail.smtp.auth: true
    properties.mail.smtp.starttls.enable: true
```
* **Single sign-on** with Microsoft Entra ID, Google, Okta, Keycloak or another OpenID Connect provider — see [Single sign-on](https://github.com/databucket/databucket-server/wiki/Single-sign-on).
* **Datasets of the server** — a folder of dataset files (`*.json`, e.g. projects exported for trainings) that are offered in **Management → Projects → Import dataset** next to the built-in ones (see [Project management](https://github.com/databucket/databucket-server/wiki/Manage-projects)). New files are listed without a restart.
```yaml
databucket:
  datasets-dir: /opt/databucket/datasets
```

* **MCP server for AI agents** (since 3.15.0) at `<databucket url>/mcp`, off by default - see [AI agents (MCP)](https://github.com/databucket/databucket-server/wiki/AI-agents):
```yaml
databucket:
  mcp:
    enabled: true
```

* **Jobs** (since 3.21.0, on by default) - how often the server looks for jobs to run by cron and the limits of a run, see [Jobs](https://github.com/databucket/databucket-server/wiki/Jobs#configuration):
```yaml
databucket:
  task-schedules:
    enabled: true
    poll-interval: 60s
    max-rows: 10000
    max-failures: 5
```

* **API tokens** (since 4.3.0) - the longest validity of a new [API token](https://github.com/databucket/databucket-server/wiki/Users#api-tokens) in days:
```yaml
databucket:
  api-tokens:
    max-days: 365
```

* **Activity and audit log** (since 3.22.0, on by default) - the changes of the settings, the sign-ins and the bulk operations, kept in the database for `retention-days` (0 = for ever) and removed every night, see [Activity](https://github.com/databucket/databucket-server/wiki/Activity):
```yaml
databucket:
  audit:
    enabled: true
    retention-days: 365
    cleanup-cron: "0 45 2 * * *"
```

Every property can also be set as an environment variable instead of in the file, e.g. `SPRING_DATASOURCE_PASSWORD` or `JWT_SECRET`. This is handy for passwords and secrets.

## Docker
Every release is also a Docker image on Docker Hub: [`databucket/databucket-server`](https://hub.docker.com/r/databucket/databucket-server), for `linux/amd64` and `linux/arm64`. Tags: `latest` (the latest release), `3.22.0` (a release), `3.22` (the latest patch of a minor version). The image holds the jar of the release, run with Java 17 as user 1000, on port 8080.

The configuration is given as environment variables - every property of the [configuration file](#configuration) has one (`spring.datasource.url` → `SPRING_DATASOURCE_URL`, `jwt.secret` → `JWT_SECRET`...). A minimal `docker-compose.yaml` with PostgreSQL:

```yaml
services:
  postgres:
    image: postgres:18-alpine
    environment:
      POSTGRES_DB: databucket
      POSTGRES_USER: databucket
      POSTGRES_PASSWORD: change-me
    volumes:
      - pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U databucket -d databucket"]
      interval: 5s
      retries: 10

  databucket:
    image: databucket/databucket-server:latest
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/databucket
      SPRING_DATASOURCE_USERNAME: databucket
      SPRING_DATASOURCE_PASSWORD: change-me
      JWT_SECRET: <your own random text of at least 32 characters, e.g. from: openssl rand -base64 48 - required>
      DATABUCKET_SUPER_PASSWORD: <the password of the user super, optional - random and in the log without it>

volumes:
  pgdata:
```

`docker compose up`, open `http://localhost:8080` and sign in as `super` with the password from `DATABUCKET_SUPER_PASSWORD`, or without it with the password from the log (`docker compose logs databucket`) - Databucket then asks you to change it. To upgrade, pull the new tag and start it on the same database (see [Upgrading](#upgrading)).

The [docker compose of the repository](https://github.com/databucket/databucket-server/tree/master/docker) is a complete setup for trying Databucket on your machine - with single sign-on (Keycloak), a mail catcher and the MCP server - built from the sources; its `JWT_SECRET` is public, so don't use it for a real installation.

## Running
Suppose you have the following files in your directory:
* application-prd.yaml
* databucket-server-3.7.3.jar

Then, from the command line, run:
```
java -Dspring.profiles.active=prd -jar databucket-server-3.7.3.jar
```

Open `http://localhost:8080` (with your port and context path) in the browser.

### Time zone
Run Databucket in **UTC**: `java -Duser.timezone=UTC -Dspring.profiles.active=prd -jar databucket-server-<version>.jar`. The dates of the data rows (**Created at**, **Modified at**) are stored without a time zone, in the time zone of the server, and dates in [rules](https://github.com/databucket/databucket-server/wiki/Rules) (e.g. `2026-11-20T10:00:00.000Z` from the rich filter or a client) are read in it too. With a server outside UTC such a rule is shifted by the server's offset (an hour or two in Central Europe); relative dates (`@now-2h`) are not affected.

The [Docker image](#docker) runs in UTC unless the container sets another time zone (e.g. the `TZ` environment variable). Choose the time zone before the first start: changing it later shifts the dates already stored.

### Additional JDBC drivers
Databucket contains the PostgreSQL driver. Another JDBC driver - e.g. the [AWS Advanced JDBC Wrapper](https://github.com/awslabs/aws-advanced-jdbc-wrapper) for AWS RDS with IAM authentication - is added as jars in a directory given in `LOADER_PATH` (since 3.28.0; before, `java -jar` ignored jars outside the Databucket jar):
```
LOADER_PATH=/opt/databucket/drivers java -Dspring.profiles.active=prd -jar databucket-server-<version>.jar
```
`LOADER_PATH` accepts several directories or jars separated by commas. The [Docker image](#docker) already sets `LOADER_PATH=/app/drivers` (empty), so mount the jars there or copy them in your own image.

Put only what the driver needs and **no libraries Databucket already has**: the jars of `LOADER_PATH` come first, so e.g. another `postgresql` or `slf4j-api` would replace Databucket's own (`slf4j-api` 1.7 turns off part of the logging).

**Example: AWS RDS with IAM authentication.** A `pom.xml` listing the jars - the wrapper and, for the `iam` plugin, the AWS SDK (`sts`: IAM roles for service accounts on EKS):
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <groupId>local</groupId>
    <artifactId>databucket-drivers</artifactId>
    <version>1</version>
    <dependencies>
        <dependency>
            <groupId>software.amazon.jdbc</groupId>
            <artifactId>aws-advanced-jdbc-wrapper</artifactId>
            <version>4.7.0</version>
        </dependency>
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>rds</artifactId>
            <version>2.59.1</version>
        </dependency>
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>sts</artifactId>
            <version>2.59.1</version>
        </dependency>
    </dependencies>
</project>
```
and a `Dockerfile` next to it:
```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS drivers
COPY pom.xml .
# slf4j-api: Databucket has its own (2.x)
RUN mvn -q dependency:copy-dependencies -DoutputDirectory=/drivers -DexcludeArtifactIds=slf4j-api

FROM databucket/databucket-server:<version>
COPY --from=drivers /drivers/ /app/drivers/
```
Configuration of the container:
```
SPRING_DATASOURCE_DRIVER_CLASS_NAME: software.amazon.jdbc.Driver
SPRING_DATASOURCE_URL: jdbc:aws-wrapper:postgresql://<rds-endpoint>:5432/<database>?wrapperPlugins=iam
SPRING_DATASOURCE_USERNAME: <database user with the rds_iam role>
```
No password: the wrapper uses a short-lived IAM token (created and cached by it) from the AWS credentials of the pod (IAM role for the service account or EKS Pod Identity, or `AWS_*` environment variables). The region comes from the endpoint, or set `iamRegion=<region>` in the URL.

## Database initialization
The database is initialized during the first Databucket startup. In this process, the application creates the required tables and a default user account **super** with the **SUPER** role. Use this account to create your personal account. After that, disable the default user. Don't delete it: Databucket would create it again on the next startup.

The password of `super` (since 3.26.3; before, it was always `super`):
- **Set in the configuration** - `databucket.super-password` (environment variable `DATABUCKET_SUPER_PASSWORD`): `super` signs in with it, no change asked.
- **Not set** - Databucket generates a random password and writes it once to the startup log:
```
********************************************************************************
  Created the user 'super' with the password: 7kQm...
  Sign in and change it now (or set databucket.super-password before the first start).
********************************************************************************
```
  Sign in with it and change it right away: Databucket asks for a new password at the first sign-in.

Until the password is changed, the sign-in gives a token that works only for the password change (15 minutes); the API refuses every other request with it (**403**).

Installations created before 3.26.3 keep their `super` account as it is: if its password is still `super`, change it.

## Upgrading
1. Back up the database.
2. Stop Databucket and replace the JAR file with the new one.
3. Run the upgrade scripts of the versions you are skipping, in order, as listed below.
4. Start Databucket. New tables and columns are added automatically during startup.

The scripts are in the [upgrade](https://github.com/databucket/databucket-server/tree/master/upgrade) directory of the repository. Run them with `psql`:
```
psql -h <host> -U <user> -d <database> -f 3.7.0.sql
```
Each script runs in one transaction (4.5.1: one for each bucket) and can be run more than once.

| Version | Script | What it does |
|---|---|---|
| 3.7.0 | [3.7.0.sql](https://github.com/databucket/databucket-server/blob/master/upgrade/3.7.0.sql) | User emails must be unique (single sign-on matches users by email). The script stores the emails trimmed and lower-cased and adds the unique constraint. When several users share an email, it lists them and changes nothing. Give each of them a unique email (or clear it) and run the script again. |
| 3.7.1 | — | No database changes. Replace the JAR file. |
| 3.7.2 | — | No database changes. Replace the JAR file. |
| 3.7.3 | [3.7.3.sql](https://github.com/databucket/databucket-server/blob/master/upgrade/3.7.3.sql) | Indexes on the tables of the existing buckets (data by tag and reservation, history by data row) and the tag of history entries stored as bigint. Changing the type rewrites the history tables, so run it while Databucket is stopped. Buckets created by 3.7.3 get the indexes themselves. |
| 3.7.4 | — | No database changes. Replace the JAR file. |
| 3.7.5 | — | No database changes. Replace the JAR file. Icons are now checked when saved: saving a bucket or an enum whose icon contains unsafe SVG or is larger than 32 KB is refused until another icon is chosen. |
| 3.8.0 | — | No upgrade script. Replace the JAR file; the new column for the default sort of views is added during startup. |
| 3.8.1 | — | No database changes. Replace the JAR file. |
| 3.8.2 | — | No database changes. Replace the JAR file. |
| 3.9.0 | — | No upgrade script. Replace the JAR file; the new bucket settings (**Visible in Overview**, on for existing buckets, and **Limit data history**) and the table of access requests are added during startup. |
| 3.9.1 | — | No database changes. Replace the JAR file. |
| 3.9.2 | — | No database changes. Replace the JAR file. |
| 3.9.3 | — | No upgrade script. Replace the JAR file; the table of used SSO sign-in codes is added during startup. |
| 3.10.0 | — | No upgrade script. Replace the JAR file; the user name columns are widened to 50 characters during startup. |
| 3.11.0 | — | No database changes. Replace the JAR file. |
| 3.12.0 | — | No upgrade script. Replace the JAR file. One role per user now: users with several roles work with their highest one. Roles of buckets, views and groups now mean that role or higher; check them after upgrading. |
| 3.13.0 | — | No database changes. Replace the JAR file. API version 2 (header `Databucket-Api-Version: 2`); move automated tests to it, version 1 will be removed. |
| 3.13.1 | — | No database changes. Replace the JAR file. The checkboxes of the data table are a view feature now (**Selection**), off in existing views: enable it in Settings → Views where they are wanted. |
| 3.13.2 | — | No database changes. Replace the JAR file. |
| 3.13.3 | — | No database changes. Replace the JAR file. |
| 3.13.4 | — | No database changes. Replace the JAR file. |
| 3.13.5 | — | No database changes. Replace the JAR file. |
| 3.14.0 | — | No database changes. Replace the JAR file. ROBOT accounts can read and clear the data history; new endpoint to search the history. |
| 3.15.0 | — | No database changes. Replace the JAR file; the AGENT role is added during startup. MCP server for AI agents, off by default (see [AI agents](https://github.com/databucket/databucket-server/wiki/AI-agents)). |
| 3.15.1 | — | No database changes. Replace the JAR file. |
| 3.16.0 | — | No database changes. Replace the JAR file. From this version Databucket is licensed under the Apache License 2.0 (up to 3.15.1: MIT). |
| 3.16.1 | — | No database changes. Replace the JAR file. |
| 3.16.2 | — | No database changes. Replace the JAR file. |
| 3.16.3 | — | No database changes. Replace the JAR file. |
| 3.17.0 | — | No database changes. Replace the JAR file. API version 1 removed: rules given as SQL text and the `#func:` prefix are refused with 400 (write them as `[left, operator, right]` rules); `conditions` still work, translated like the rules. The header `Databucket-Api-Version` is ignored. |
| 3.18.0 | — | No manual database changes (the new column of the buckets is added at startup). Replace the JAR file. New: [indexed properties](https://github.com/databucket/databucket-server/wiki/Buckets#indexed-properties) of a bucket. |
| 3.18.1 | — | No database changes. Replace the JAR file. New: `count=false` for `/get` (a page without counting the matching rows). |
| 3.19.0 | — | No database changes. Replace the JAR file. New for AI agents: [`generate_data`](https://github.com/databucket/databucket-server/wiki/AI-agents#generating-data) and [`create_bucket`](https://github.com/databucket/databucket-server/wiki/AI-agents#creating-a-bucket). A token stops working at once when its user is disabled or expires, is taken out of the project, or the project is disabled or expires; a role taken away applies at once. Dates in the API: any ISO 8601 accepted. |
| 3.20.0 | — | No database changes. Replace the JAR file. New: [data generation](https://github.com/databucket/databucket-server/wiki/Data-generation) in the web application (view feature **Generate**, off in existing views - enable it in Settings → Views) and in the API (`POST /api/bucket/{bucketName}/generate`). |
| 3.20.1 | — | No database changes. Replace the JAR file. The [DEMO dataset](https://github.com/databucket/databucket-server/wiki/Manage-projects) has the view feature **Generate** in the views of users; projects with DEMO imported earlier keep their views. |
| 3.20.2 | — | **Set your own `jwt.secret` (`JWT_SECRET`) before upgrading**, at least 32 characters: without it, or with the old built-in value, Databucket doesn't start. The jar no longer has default database (`localhost:5432/databucket`, `databucket_user`) and mail settings: set them if you relied on them. Changing the secret signs out all users. No database changes. |
| 3.21.0 | — | No manual database changes: the tables of the [jobs](https://github.com/databucket/databucket-server/wiki/Jobs) (`task_schedules`, `task_schedule_runs`) are created at startup. Replace the JAR file. Jobs run by cron by default (`databucket.task-schedules.enabled`); none runs until an admin adds one. |
| 3.22.0 | — | No manual database changes: the table of the [activity](https://github.com/databucket/databucket-server/wiki/Activity) (`audit_events`) is created at startup. Replace the JAR file. The changes are recorded from now on (on by default, `databucket.audit.enabled`) and kept for 365 days (`databucket.audit.retention-days`). |

| 3.23.0 | `upgrade/3.23.0.sql` | Only for databases used by 3.21.0 or later: drops the NOT NULL constraint of `task_schedules.cron`, so a [job](https://github.com/databucket/databucket-server/wiki/Jobs) can have no cron (the new column `keyword` is added at startup). Replace the JAR file. New: a [job](https://github.com/databucket/databucket-server/wiki/Jobs) (**Settings → Jobs**) can also run by its keyword (`POST /api/task-schedules/run`, MCP `run_jobs`), and **Run** runs the task as the user who clicks, not as the one who saved the job. |
| 3.23.1 | — | No database changes. Replace the JAR file. Management → Users loads much faster with many users. |
| 3.24.0 | — | No database changes. Replace the JAR file. New: [relative dates](https://github.com/databucket/databucket-server/wiki/Filtering#relative-dates) (`@now-2h`) in the rich filter. |
| 3.24.1 | — | No database changes. Replace the JAR file. New: [datasets](https://github.com/databucket/databucket-server/wiki/Manage-projects#datasets) hold the jobs (imported disabled). |
| 3.24.2 | — | No database changes. Replace the JAR file. [Jobs](https://github.com/databucket/databucket-server/wiki/Jobs): the rules are edited in a window, the table shows their number; [Activity](https://github.com/databucket/databucket-server/wiki/Activity) layout fixes. |
| 3.25.0 | — | The column `properties` of `task_schedules` is added on startup, no script. Replace the JAR file. [Jobs](https://github.com/databucket/databucket-server/wiki/Jobs): the Job rules window with the rule builder, own properties and a JSON editor; [Activity](https://github.com/databucket/databucket-server/wiki/Activity) and [Audit log](https://github.com/databucket/databucket-server/wiki/Audit-log): the filters in the table header. |
| 3.26.0 | — | No database changes. Replace the JAR file. Data rows are changed with PATCH ([Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API)); PUT still works (deprecated), so scripts need no change. |
| 3.26.1 | — | No database changes. Replace the JAR file. The data table counts the rows again after a row added or deleted in it; the web application no longer sends the ignored header `Databucket-Api-Version`. |
| 3.26.2 | — | No database changes. Replace the JAR file. Tables keep a row being added or edited when the validation refuses it or a list of the page arrives meanwhile. |
| 3.26.3 | — | No database changes. Replace the JAR file. A new database gets the password of `super` from `databucket.super-password` (`DATABUCKET_SUPER_PASSWORD`) or a random one from the startup log instead of `super` ([Database initialization](#database-initialization)). A user who has to change the password gets a token that works only for the change: API scripts signing in as such a user (e.g. a ROBOT whose password was reset) get **403** until the password is changed. Security updates of the frontend libraries. |
| 3.30.3 | — | No database changes. Replace the JAR file. From this version on, a browser tab left open during an upgrade reloads itself instead of going blank when Management is opened (tabs opened in an earlier version: refresh them once). The number of matching rows in the data filter is always that of the current rules. |
| 4.0.0 | — | No database changes. Replace the JAR file and reload open browser tabs. The new look: one kind of table everywhere (the classic bucket table and the view feature **Compact row actions** are gone; views that had it keep working), the pages of Settings and Management → Projects / Users as a list with the chosen item in tabs and one **Save**, **Reset password** with an optional forced change. No API changes. |
| 4.1.0 | — | No database changes. Replace the JAR file. Property paths of classes, columns, filters, tasks and jobs are checked: a path like `$.a.b` (names of letters, digits, `_`, `-`, `( )` and spaces), anything else is refused with 400 - fix such paths before saving these items again. The column setting **Enabled** is gone: columns that were disabled are shown now (set **Hidden** or remove them). New: **Duplicate** of buckets and groups, **Reserve data** in saved tasks, Material icons and shapes in **Icons**. |
| 4.2.0 | — | No database changes. Replace the JAR file and reload open browser tabs. New navigation: Settings and Management in the frame of the data with the areas **Data / Settings / Management** as icons in the bar (the close button X and the links at the bottom of the data panel are gone, **Info** is under **Swagger**), items of Settings / Management, the active bucket and an open row in the address (links to rows keep working, they open the table with the details of the row), **Open data** in Settings > Buckets / Views, **Edit view** in the menu of the views, search with **Ctrl+K**. No API changes. |
| 4.3.0 | — | No database changes to run: the new table `api_tokens` is created at startup. Replace the JAR file and reload open browser tabs. New: [API tokens](https://github.com/databucket/databucket-server/wiki/Users#api-tokens) for AI agents and robots (Settings > Users > API tokens, ADMIN); optional setting `databucket.api-tokens.max-days` (365). API: `/api/users/{userId}/api-tokens`, header `Databucket-Token-Expires` in answers to requests with an API token. The panels of the details are shown one under the other in a narrow window. |
| 4.4.0 | — | No database changes. Replace the JAR file and reload open browser tabs. New in the [search (Ctrl+K)](https://github.com/databucket/databucket-server/wiki/Navigation#search): the areas **All / Data / Settings / Management**, a text in the data of all buckets, rows by id, all items of Settings, projects and users of Management. API: `POST /api/session/search-data`. Bookmarks in Firefox get the icon of Databucket. |
| 4.5.0 | — | No database changes. Replace the JAR file and reload open browser tabs. New: [linked items](https://github.com/databucket/databucket-server/wiki/Navigation#linked-items) open with an arrow, the tab **Used in**, items used nowhere are grey in the lists; a new window for [choosing an icon](https://github.com/databucket/databucket-server/wiki/Icons#choosing-an-icon). A tag used by a filter, a task or a job can't be removed; enums are also checked in classes and jobs, classes in tasks (403). |
| 4.5.1 | `upgrade/4.5.1.sql` | Recommended: run the script once, also while Databucket is running. It changes how buckets created before check the tags of their rows; no data is changed. Without it, deleting such a bucket still waits for a running import of a dataset. Replace the JAR file and reload open browser tabs. Security: an admin changes only the users of their own project; before, saving a user shared by several projects also removed their teams in the other ones, so check the teams of such users in **Settings → Users**. |
| 3.30.2 | — | No database changes. Replace the JAR file. The search of a bucket ignores case and finds ids and tags too ([Searching](https://github.com/databucket/databucket-server/wiki/Searching)), new operators `ilike` / `!ilike`, **Reset to view's filter**, optional `skipReservedByOthers` when modifying data, fixes of Settings, Management and Tasks. |
| 3.30.1 | — | No database changes. Replace the JAR file. The server uses Jackson 3; the JSON of the API stays the same. Properties `spring.jackson2.*` set by hand in 3.30.0 are `spring.jackson.*` again. |
| 3.30.0 | — | No database changes. Replace the JAR file; Java 17 as before. The server runs on Spring Boot 4.2 (Spring Framework 7, Spring Security 7, Hibernate 7, Tomcat 11) and Spring AI 2.1: security fixes the 3.5 line could not get. The configuration keys keep working; `server.forward-headers-strategy` is deprecated (new name `server.request.header.forwarded.strategy`, the old one works until Spring Boot 4.4). MCP: clearer error messages for agents. |
| 3.29.6 | — | No database changes. Replace the JAR file. Security updates of the Java dependencies (PostgreSQL JDBC driver 42.7.15, Apache Commons Lang 3.18.0). |
| 3.29.5 | — | No database changes. Replace the JAR file. Security updates of the Java dependencies (Spring Boot 3.5.16, Tomcat 10.1.63, Jackson 2.21.9, Log4j 2.25.6). |
| 3.29.4 | — | No database changes. Replace the JAR file. Fix: rules builder in the dark theme (white rules after choosing a saved filter, beige groups). |
| 3.29.3 | — | The column `users.tokens_valid_from` is added on startup, no script. Replace the JAR file. New: [restore a deleted user](https://github.com/databucket/databucket-server/wiki/Manage-users#restore-a-deleted-user) by creating it again under its name; API: `POST /api/manage/users?restore=true`. |
| 3.29.2 | — | The table `dataset_imports` is added on startup, no script. Replace the JAR file. **Import dataset** runs in the background (a large dataset no longer fails behind a proxy that stops waiting); API: `?background=true` + `GET /api/manage/projects/{id}/dataset-imports/{importId}`. |
| 3.29.1 | — | No database changes. Replace the JAR file. Creating a user with the name of a deleted user says that the name stays reserved instead of "already exists". |
| 3.29.0 | — | The column `users.deleted` is added on startup, no script. Replace the JAR file. New: [delete users](https://github.com/databucket/databucket-server/wiki/Manage-users#delete-a-user) in **Management → Users** (soft delete, the name stays taken); a failed dataset import rolls back completely; the messages of the server are always in English; a card instead of a red error when there is no bucket or view. |
| 3.28.2 | — | No database changes. Replace the JAR file. Clearing or deleting projects and deleting buckets at the same time (or while data is added to them) no longer fails with a PostgreSQL deadlock; change password page: no password suggestion of another user. |
| 3.28.1 | — | No database changes. Replace the JAR file. DOMPurify 3.5.1 (sanitizes the icons); the unused ESLint removed from the frontend build. |
| 3.28.0 | — | No database changes. Replace the JAR file. Extra JDBC drivers (e.g. the AWS Advanced JDBC Wrapper for RDS with IAM) are loaded from `LOADER_PATH` - see [Additional JDBC drivers](#additional-jdbc-drivers); the Docker image reads `/app/drivers`. The jar starts with `PropertiesLauncher`: without `LOADER_PATH` it loads the same as before. |
| 3.27.2 | — | No database changes. Replace the JAR file. The web application works again under a context path other than `/` (`server.servlet.context-path`, e.g. `/test`); before, the page stayed blank (since 3.6.0). |
| 3.27.1 | — | No database changes. Replace the JAR file. Starts also when your own configuration replaces the default `application.yaml` (no more "beans … form a cycle" error); to override only some settings prefer `spring.config.additional-location`. DOMPurify 3.4.18. |
| 3.27.0 | — | No database changes. Replace the JAR file. **API change**: `/get` and `/reserve` no longer count the matching rows by default - add `count=true` where you read `total`, `totalPages` or `available` (`limit=0` still counts). The web application and the MCP tools are not affected; clients 2.4.1 send the option explicitly. |
| 3.26.4 | — | No database changes. Replace the JAR file. The single sign-on registration window shows the email text above the user name and keeps Back at the bottom; changes made without a signed-in user (sign-up, registration, forgotten password) are recorded as `system` instead of `anonymousUser`; the Info dialog lists what Databucket is built with. |

A new, empty database doesn't need any scripts.

## Copying the database
To copy a Databucket database, e.g. to rehearse an upgrade or to test on a copy of the data, restore the copy into an empty database **before** Databucket starts on it:

1. Make the copy: `pg_dump -h <host> -U <user> -d databucket -F c -f databucket.dump`
2. Create an empty database: `CREATE DATABASE databucket_copy OWNER <user>;`
3. Restore the copy into it: `pg_restore -h <host> -U <user> -d databucket_copy databucket.dump`
4. Only now start Databucket with `spring.datasource.url` pointing to `databucket_copy`.

Don't start Databucket on the empty database first. On its first start Databucket creates its tables and the default user with the **SUPER** role (see above). Restoring the copy afterwards fails on everything that already exists (`pg_restore` reports many "already exists" errors): the users of the copy are not restored, only the default user remains, and the users of the copy can't sign in. In that case drop the database, create it again and restore the copy, or restore with `pg_restore --clean --if-exists -d databucket_copy databucket.dump`.
