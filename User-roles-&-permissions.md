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

### Examples for custom permissions
|               | Artifact configuration|    
| User role     | Access for user  | Access via role | Access via team | Result access |
| ------------- | -------------    | ------------- | ------------- |
| Content Cell  | Content Cell     | Content Cell  | fff |
| Content Cell  | Content Cell     | Content Cell  | ff |