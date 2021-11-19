# Two-tier permissions
Databucket has two-tier permission architecture. Each user can be assigned multiple roles.

## User roles

- **SUPER** - access to managment site (creating projects, users account, assigning users to projects)
- **ADMIN** - access to project configuration (creating project artifacts, assigning users to teams, custom permissions)
- **MEMBER** - access to project data (access to artifacts by custom permissions)
- **ROBOT** - only API access to project data (access to artifacts by custom permissions)

## Custom permissions

- You can assign custom access for user to **buckets**, **groups** and **views**.
- The custom access can be assigned directly for **user** or by user **role** and/or **team**.

Custom permittion: **`(access for user) or ((access via role) and (access via team))`**
- **access for user** - empty is treated as false
- **access via role** - empty is treated as true
- **access via team** - empty is treated as true

### Examples for custom permissions
| User role     | Result access | Access for user  | Access via role | Access via team |
| :-----------: | :-----------: | :--------------: | :-------------: | :-------------: |
| MEMBER        | 👍🏻            | + |  |  |
| ADMIN         | 👍🏻            | + |  |  |
| MEMBER        | 👍🏻            | | MEMBER | |
| ADMIN         | 👎🏻            | | MEMBER | |
| MEMBER        | 👍🏻            | | MEMBER | + |
| ADMIN         | 👎🏻            | | MEMBER | + |
| MEMBER        | 👍🏻            | + | MEMBER | + |
| ADMIN         | 👍🏻            | + | MEMBER | + |
| MEMBER        | 👍🏻            | | | + |
| ADMIN         | 👍🏻            | | | + |