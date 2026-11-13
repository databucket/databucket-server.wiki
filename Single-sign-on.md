Since version **3.7.0** users can sign in to Databucket through any **OpenID Connect** provider, e.g. Microsoft Entra ID (Azure AD), Google, Okta or Keycloak. The login page then shows a **Sign in with ...** button next to the user name and password form.

## How it works

Single sign-on only **authenticates** the user. Everything else stays in Databucket:

- A person can sign in only if a Databucket user with the **same email** already exists. Create the user in Databucket first (see [Manage users](https://github.com/databucket/databucket-server/wiki/Manage-users)) and enter the email the person has at the identity provider, or let people create their accounts themselves (see [Self-registration](#self-registration), since 3.11.0).
- Roles, projects and teams are still assigned in Databucket.
- The user name and password login and the API keep working, unless you switch the password sign-in off (see [Without passwords](#without-passwords)).

Emails are compared case-insensitively, and since 3.7.0 every user must have a unique email. When upgrading an existing database, run the upgrade script first (see [Installation → Upgrading](https://github.com/databucket/databucket-server/wiki/Installation#upgrading)).

After signing in at the provider the user lands back in Databucket:

- user assigned to **one project** → goes straight into it,
- user assigned to **several projects** → chooses the project from a list,
- otherwise → the login page shows the reason (see [Troubleshooting](#troubleshooting)).

## Register Databucket at the provider

Register Databucket as a **web application** (a confidential client using the authorization code flow) and note its **client ID** and **client secret**.

| Setting at the provider | Value |
|---|---|
| Redirect URI | `<databucket url>/login/oauth2/code/oidc`, e.g. `https://databucket.example.com/login/oauth2/code/oidc` |
| Post logout redirect URI (only with `provider-logout: true`) | `<databucket url>/login` |
| Scopes | `openid email profile` |

`<databucket url>` is the address users open in the browser, including the context path when Databucket runs under one (e.g. `https://example.com/databucket`).

## Configuration

Add the `sso` section to your configuration file (see [Installation](https://github.com/databucket/databucket-server/wiki/Installation)):

```yaml
sso:
  enabled: true
  provider: microsoft          # button style: microsoft, google, okta, keycloak or generic
  name:                        # "Sign in with <name>"; empty = the provider's name
  issuer-uri: https://login.microsoftonline.com/<tenant id>/v2.0
  client-id: <client id>
  client-secret: <client secret>
```

| Property | Default | Description |
|---|---|---|
| `sso.enabled` | `false` | Shows the SSO button and enables the SSO endpoints. |
| `sso.provider` | `generic` | Style of the button: `microsoft`, `google`, `okta`, `keycloak` or `generic`. Any OpenID Connect provider works with `generic`. |
| `sso.name` | | Text after "Sign in with". When empty, the provider's name is used (`SSO` for `generic`). |
| `sso.issuer-uri` | | Issuer of the provider. Databucket reads the provider's settings from `<issuer-uri>/.well-known/openid-configuration`. |
| `sso.client-id` | | Client ID from the provider. |
| `sso.client-secret` | | Client secret from the provider. |
| `sso.scopes` | `openid, email, profile` | Requested scopes. |
| `sso.email-claim` | `email` | Claim of the ID token compared with the users' emails. |
| `sso.provider-logout` | `false` | Logging out of Databucket also logs out of the provider, see [Logout](#logout). |
| `sso.password-login` | `true` | `false` switches off every sign-in with a password, see [Without passwords](#without-passwords). Since 3.10.0. |
| `sso.robot-claim` | `azp` | Claim of a robot's client token whose value is the robot's user name, see [Robots](#robots). Since 3.10.0. |
| `sso.robot-audience` | | Audience a robot's client token must have. Empty = `sso.client-id`. Since 3.10.0. |
| `sso.self-registration` | `false` | Someone without an account can create one after signing in at the provider, see [Self-registration](#self-registration). Since 3.11.0. |
| `sso.self-registration-domains` | | Email domains allowed to register themselves, e.g. `[example.com]`. Empty = anyone the provider lets in. Since 3.11.0. |
| `sso.code-ttl-seconds` | `120` | How long the short-lived sign-in code handed to the browser after the provider login is valid. Since 3.9.3 the code can be used only once: it travels in a URL and may end up in proxy access logs. |

Like any Spring Boot property, they can also be set as environment variables, which is handy for the secret: `SSO_ENABLED=true`, `SSO_ISSUER_URI=...`, `SSO_CLIENT_ID=...`, `SSO_CLIENT_SECRET=...`.

Databucket contacts the provider only when someone clicks the SSO button. If the provider is unreachable, Databucket still starts and the user name and password login works. Clicking the SSO button then shows a "not available" message.

## Self-registration

By default, someone who signs in at the provider without a Databucket account sees *There is no Databucket account for your email address*. With self-registration they can create the account themselves:

```yaml
sso:
  self-registration: true
  self-registration-domains: [example.com]   # optional; empty = anyone the provider lets in
```

1. After the provider login, the login page shows **Create an account**: a user name suggested from the email (it can be changed; up to 50 characters, unique), the projects to ask for and an optional message. The ⓘ next to the title shows the email given by the provider.
2. **Create account** creates a user with the **MEMBER** role, the email from the provider, no projects and no password: they always sign in with SSO.
3. The SUPER users get an email with the new user, the projects asked for and the message. They decide and assign projects in [Manage users](https://github.com/databucket/databucket-server/wiki/Manage-users); then the admins of the project give access to buckets in the project's settings.
4. Until the user has a project, signing in ends with *The user is not assigned to any project!*

While registering, the person can tick the projects they need from the projects marked as **Public** (see [Manage projects](https://github.com/databucket/databucket-server/wiki/Manage-projects)) and write a message. The SUPER users (enabled, with an email) get both by email; nothing is stored. The list is shown only when mail is configured and at least one project is public.

The form has to be sent within 15 minutes of the provider login, and each login allows one account; after that, sign in with SSO again. A taken user name can be corrected in the same form.

Restrict who can register with `self-registration-domains`, or at the provider (e.g. only the users of your Entra ID tenant, or an assignment of the Databucket application to a group).

## Without passwords

Since 3.10.0 Databucket can work without any passwords: people sign in through SSO and robots (test automation) with a client token from the provider.

### Switching the password sign-in off

```yaml
sso:
  enabled: true
  password-login: false
```

The server then refuses every sign-in with a user name and password, for all roles including **SUPER** and **ROBOT**, as well as the sign-up and the forgotten password. The login page shows *Password sign-in is disabled. Use single sign-on.* Tokens issued before keep working until they expire.

There is no exception for the SUPER user. If SSO stops working, stop Databucket, set `password-login: true` (or remove it), start Databucket and sign in with a password.

Before switching the passwords off, move the robots to client tokens (below): otherwise the tests can't sign in.

### Robots

A robot signs in with the **client credentials** grant of the provider instead of a password:

1. Register the robot at the provider as a client (an application with its own client ID and secret) that may get tokens for Databucket.
2. In Databucket, create a user with the **ROBOT** role (or **AGENT** for an AI agent, see [AI agents](https://github.com/databucket/databucket-server/wiki/AI-agents)) whose **user name is the robot's client ID**, and assign the projects (and teams/buckets) as for any robot. The password of this user is never used.
3. The test gets an access token from the provider and exchanges it for a Databucket token:

```bash
# 1. token from the provider (Keycloak shown; the token URL is in <issuer-uri>/.well-known/openid-configuration)
PROVIDER_TOKEN=$(curl -s https://<keycloak host>/realms/<realm>/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=tests-robot -d client_secret=<robot secret> | jq -r .access_token)

# 2. Databucket token, the same response as POST /api/public/signin
TOKEN=$(curl -s -X POST <databucket url>/api/public/sso/token-exchange \
  -H "Content-Type: application/json" \
  -d "{\"token\": \"$PROVIDER_TOKEN\", \"projectId\": 1}" | jq -r .token)
```

Databucket accepts the provider's token only when it is signed by the provider (`sso.issuer-uri`), not expired, and issued for Databucket: its audience (`aud`) must contain `sso.robot-audience` (by default `sso.client-id`). The claim `sso.robot-claim` (by default `azp`, the client ID of the robot) names the Databucket user, who must be enabled and have a role (AGENT or higher). Like `/api/public/signin`, without `projectId` the response holds the token for the only project or the list of projects.

```yaml
sso:
  robot-claim: azp          # Keycloak, Entra ID: azp; Okta: cid
  robot-audience:           # empty = client-id
```

**Keycloak**
1. **Clients → Create client** `tests-robot`: **Client authentication: On**, only **Service accounts roles** enabled (no standard flow). Copy the secret from **Credentials**.
2. The token must name Databucket as its audience: **Client scopes → tests-robot-dedicated → Configure a new mapper → Audience**, **Included Client Audience** `databucket` (the Databucket client), **Add to access token: On**.
3. Databucket user: `tests-robot`, role ROBOT.

**Microsoft Entra ID**
1. In the app registration of **Databucket**: **Expose an API → Application ID URI** (accept `api://<client id>`), and in the **Manifest** set `"requestedAccessTokenVersion": 2` (older manifests: `"accessTokenAcceptedVersion": 2`). With version 2 the tokens have the issuer `https://login.microsoftonline.com/<tenant id>/v2.0` and the audience `<client id>`, as Databucket expects.
2. Register the robot as a **separate app registration** with a client secret (**Certificates & secrets**).
3. The robot asks for the scope `api://<databucket client id>/.default`:
   `curl https://login.microsoftonline.com/<tenant id>/oauth2/v2.0/token -d grant_type=client_credentials -d client_id=<robot client id> -d client_secret=<robot secret> -d scope=api://<databucket client id>/.default`
4. Databucket user: the robot's **Application (client) ID**, e.g. `3f2a9c1e-7b4d-4e1a-9c2f-8d6e5a4b3c21` (user names can have up to 50 characters); describe the robot in the user's description.

**Okta**
1. Client credentials work only with a **custom authorization server**, so `sso.issuer-uri` must be one too, e.g. `https://<your org>.okta.com/oauth2/default` (it serves the browser sign-in as well).
2. Create an **API Services** application for the robot and allow it a scope of the authorization server (**Security → API → default → Scopes**, e.g. `databucket`).
3. `sso.robot-claim: cid` (Okta puts the client ID in `cid`), and `sso.robot-audience`: the audience of the authorization server (`api://default` for the default one).
4. Databucket user: the robot's client ID.

## Provider examples

### Microsoft Entra ID (Azure AD)

1. **App registrations → New registration**, platform **Web**, redirect URI `<databucket url>/login/oauth2/code/oidc`.
2. **Certificates & secrets → New client secret**.
3. **Token configuration → Add optional claim → ID → email**. Entra ID does not send the email by default.

```yaml
sso:
  enabled: true
  provider: microsoft
  issuer-uri: https://login.microsoftonline.com/<directory (tenant) id>/v2.0
  client-id: <application (client) id>
  client-secret: <client secret value>
```

Use your tenant ID in the issuer, not `common` or `organizations`. When the users' emails in Databucket are their sign-in names (UPN), you can use `email-claim: preferred_username` instead of adding the optional claim.

### Google

1. **Google Cloud console → APIs & Services → Credentials → Create credentials → OAuth client ID**, type **Web application**.
2. Add `<databucket url>/login/oauth2/code/oidc` to **Authorized redirect URIs**.

```yaml
sso:
  enabled: true
  provider: google
  issuer-uri: https://accounts.google.com
  client-id: <client id>.apps.googleusercontent.com
  client-secret: <client secret>
```

Google has no logout endpoint for applications, so `provider-logout` has no effect with Google.

### Okta

1. **Applications → Create App Integration → OIDC → Web Application**.
2. **Sign-in redirect URI** `<databucket url>/login/oauth2/code/oidc`; with `provider-logout: true` also **Sign-out redirect URI** `<databucket url>/login`.

```yaml
sso:
  enabled: true
  provider: okta
  issuer-uri: https://<your org>.okta.com/oauth2/default
  client-id: <client id>
  client-secret: <client secret>
```

### Keycloak

1. In your realm: **Clients → Create client**, type **OpenID Connect**, **Client authentication: On**, **Standard flow** enabled.
2. **Valid redirect URIs** `<databucket url>/login/oauth2/code/oidc`; with `provider-logout: true` also **Valid post logout redirect URIs** `<databucket url>/login`.
3. Copy the secret from the **Credentials** tab.
4. Users need an email, and it must be **verified** (Keycloak sends `email_verified`, and Databucket refuses unverified emails).

```yaml
sso:
  enabled: true
  provider: keycloak
  issuer-uri: https://<keycloak host>/realms/<realm>
  client-id: databucket
  client-secret: <client secret>
```

## Logout

By default, **Logout** in Databucket ends only the Databucket session. The session at the provider stays, so the next click on the SSO button signs the user in without asking for the password again. This is the usual behaviour with Microsoft or Google accounts.

With `sso.provider-logout: true`, logging out of Databucket after an SSO sign-in also ends the session at the provider. Afterwards the provider sends the user back to the Databucket login page. Keep in mind:

- With Microsoft or Google this signs the user out of their **whole account** (mail, Teams, ...), not only Databucket.
- The provider may ask the user to confirm the logout (Keycloak does).
- `<databucket url>/login` must be allowed as a post logout redirect URI at the provider.
- Users who signed in with a user name and password are logged out of Databucket only.

## Several instances and reverse proxies

The SSO login keeps no session on the server (only the ids of used sign-in codes, in the database), so it works with several Databucket instances behind a load balancer without sticky sessions. All instances must use the same `jwt.secret`.

Behind a reverse proxy, Databucket builds the redirect URI from the `X-Forwarded-Proto`, `X-Forwarded-Host` and `X-Forwarded-Port` headers. It trusts them only from internal addresses (10.x, 172.16–31.x, 192.168.x, localhost). If the provider reports a redirect URI mismatch, e.g. `http://` instead of `https://`, check that the proxy sends these headers.

## Troubleshooting

When the SSO sign-in does not succeed, the login page shows one of these messages:

| Message | Reason |
|---|---|
| There is no Databucket account for your email address. | No Databucket user has the email sent by the provider. Create the user, or correct their email. |
| Your Databucket account is disabled. | The Databucket user is disabled. |
| Your email address is not verified at the identity provider. | The provider marked the email as unverified (`email_verified: false`). |
| The identity provider did not send your email address. | The ID token has no email claim. Add the claim at the provider (Entra ID: optional claim `email`), check that the `email` scope is allowed, or change `sso.email-claim`. |
| Single sign-on is not available at the moment. | Databucket cannot read the provider's configuration from `issuer-uri`. Check the URL and that Databucket can reach the provider. The server log shows the details. |
| Signing in with the identity provider failed. | The provider returned an error, or the client ID or secret is wrong. The server log shows the details. |
| The sign-in has expired. Please sign in again. | The sign-in code was older than `sso.code-ttl-seconds`, or it had already been used (each code works once). Start the sign-in again. |
| The registration has expired. Sign in with single sign-on again. | The **Create an account** form was sent more than 15 minutes after the provider login, or an account was already created with that login. |
| Password sign-in is disabled. Use single sign-on. | `sso.password-login` is `false`; use the SSO button. |
| User access has expired! / The user is not assigned to any project! | The same checks as for the user name and password login. |

Each SSO sign-in and each refusal is written to the server log by the `pl.databucket.server.operation.auth` logger, with the email and the reason.

Robots signing in with a client token get these answers from `POST /api/public/sso/token-exchange` (the server log has the details, event `auth.robot-signin-failed`):

| Status, message | Reason |
|---|---|
| 401 The token is not valid for Databucket | Wrong signature, expired, another issuer, or the audience doesn't contain `sso.robot-audience` / `sso.client-id`; or the token has no `sso.robot-claim` claim. |
| 401 There is no enabled Databucket user ... | Create a user named like the robot's client ID, or enable it. |
| 403 The user has no role | Give the user a role: ROBOT, or AGENT for an AI agent. |
| 404 Single sign-on is not enabled | `sso.enabled` is `false`. |
| 503 Single sign-on is not available at the moment. | Databucket can't read the provider's configuration from `sso.issuer-uri`. |
