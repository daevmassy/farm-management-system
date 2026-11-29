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

## Password reset email

Set the following environment variables for the web service to enable password
reset:

- `RESET_EMAIL_BASE_URL`: the public HTTPS URL of the deployed app, without a
  trailing slash.
- `SMTP_HOST` and optionally `SMTP_PORT` (defaults to `587`).
- `SMTP_FROM`: the sender address. If omitted, `SMTP_USER` is used.
- `SMTP_USER` and `SMTP_PASSWORD` when authentication is required.

The app uses SMTP with STARTTLS. Reset links expire after 30 minutes and are
invalidated after use or when a new reset is requested.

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
