# Account
This page describes what users can do with their own account: sign up, confirm the email and reset the password. Sending these emails requires the mail settings described in [Installation](https://github.com/databucket/databucket-server/wiki/Installation).

Users can also sign in with [single sign-on](https://github.com/databucket/databucket-server/wiki/Single-sign-on) when it is configured. Their account must still exist in Databucket.

## Sign up
On the login page, click **Don't have an account?** and fill in the user name, email and password (twice); the eye in a password field shows what you typed. When reCAPTCHA is enabled in the configuration (`recaptcha.enabled`), the form is protected by Google reCAPTCHA.

When some project is marked as **Public** (and mail is configured), signing up has two steps: after the account, **Next** shows the public projects; tick the ones you need and, optionally, write a message (**Ask for access to projects**, **Message (optional)**), then **Submit** — you can also submit without choosing any, and **Back** returns to the account. The projects and the message are emailed to the SUPER users once you confirm your email. When the server refuses the account (e.g. the user name or the email is taken), the form returns to the account.

After signing up:
1. Databucket creates the account with the **MEMBER** role. The account stays **disabled** until the email is confirmed.
2. You receive an email with a confirmation link, valid for **48 hours**.
3. After you open the link, the account is enabled and you receive a confirmation email.

A new account is not assigned to any project. The SUPER users are told about it (with the projects you asked for) and decide whether to assign you, see [Manage users](https://github.com/databucket/databucket-server/wiki/Manage-users). Until then signing in ends with *The user is not assigned to any project!*; try again later.

With single sign-on, an account can also be created after signing in at the identity provider, see [Single sign-on → Self-registration](https://github.com/databucket/databucket-server/wiki/Single-sign-on#self-registration).

Each email can be used by only one account.

## Forgot password
On the login page, click **Forgot your password?** and enter the email of your account.
1. You receive an email with a link, valid for **48 hours**.
2. After you open the link, you receive a second email with a **temporary password**.
3. Sign in with the temporary password. Databucket then asks you to set a new password.

To prevent abuse, each of these emails is sent at most once every 48 hours. If you don't see it, check your inbox and spam folder for the previous one.

A user with the **SUPER** role can also reset a user's password in [Manage users](https://github.com/databucket/databucket-server/wiki/Manage-users). Databucket generates a new random password, which the administrator passes to the user; the user has to change it at the next sign-in.

## Change password
Databucket asks you to change your password after you sign in with a temporary password or with a password set by an administrator. Enter the current password and the new one twice; the eye in each field shows what you typed.
