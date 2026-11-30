# Render Deployment

The Render Blueprint in `render.yaml` provisions the Flask web service and a
managed PostgreSQL database on Render's free plans.

## Deploy

1. Push this repository to GitHub.
2. In Render, choose **New > Blueprint** and connect this repository.
3. Review the free web and database plans, then create the resources.

Render supplies `DATABASE_URL` from the PostgreSQL service and generates
`SESSION_SECRET`. On startup, the app initializes its schema from
`database/schema_fms.sql`. The web process binds to Render's `PORT`.

## Internal password recovery

Password recovery uses an internal recovery PIN; no email or SMTP configuration
is needed. After creating an account, users can set a recovery PIN (at least 4
letters or numbers) in **Profile & Settings**. After a failed sign-in, they can use **Forgot
password?** and provide their account email, recovery PIN, and a new password.

If an account has not set a recovery PIN, a farm owner or manager can reset a
team member's password from the **Team** page and share the temporary password
securely.

If the locked-out account belongs to the farm owner, a system administrator
must verify the owner's identity outside the app, then run this command from a
trusted terminal with the app's `DATABASE_URL` configured:

```bash
flask --app app reset-user-password
```

The command prompts for the account email and a new password without echoing
the password. Do not expose this command through a public web route or share
server/database credentials with the account holder.

## Google Maps

The farm map uses Google Maps when `GOOGLE_MAPS_API_KEY` is configured; otherwise
it uses OpenStreetMap. To enable Google Maps, create a browser key in Google
Cloud Console, enable the Maps JavaScript API, enable billing as required by
Google, then add `GOOGLE_MAPS_API_KEY` as an environment variable for the Render
web service. Restrict the key to the Maps JavaScript API and to the deployed
site's HTTP referrers (and any local development origins you need). This is a
public browser key, so do not treat it as a server-side secret or commit it to
the repository.

Free Render web services use ephemeral storage, so uploaded files are not
preserved across restarts or redeploys. Free PostgreSQL instances expire after
30 days; export or back up the database before expiry, or upgrade to a paid
plan for continued storage. The database should be kept in the same region as
the web service.
