# PyBase documentation

Everything you need to use PyBase 0.2.6. New here? Start with [Getting started](GettingStarted).

## Guides

| Page | What it covers |
|---|---|
| [Getting started](GettingStarted) | From nothing to a small app |
| [Python](Python) | Hooks, your own routes, and using the data from Python |
| [Running PyBase](Running) | Commands, servers and proxies, backups, upgrades, and a checklist |

## API reference

Every endpoint a client can call, what it expects, and what it returns.

| Page | What it covers |
|---|---|
| [Overview](Overview) | Base URL, authentication, request bodies, the error format, API rules, health check |
| [Collections](Collections) | Creating and changing collections and their fields (superusers only) |
| [Views](Views) | Read-only collections made from an SQL query |
| [Records](Records) | Listing, viewing, creating, updating and deleting records; `expand` and `fields` |
| [Filters](Filters) | The filter and sort syntax used by queries, API rules and realtime |
| [Auth](Auth) | Password login, one-time codes, MFA, token refresh, impersonation, superusers |
| [OAuth2](OAuth2) | Log in with Google, GitHub or OpenID Connect |
| [Email](Email) | SMTP setup, email verification, password reset, email change, login alerts |
| [Realtime](Realtime) | Live record changes over Server-Sent Events |
| [Files](Files) | Uploading, downloading, thumbnails and protected files |
| [Batch](Batch) | Several record changes in one transaction |
| [Settings](Settings) | The app's settings (superusers only) |

## Endpoint index

| Method | Path | Page |
|---|---|---|
| GET | `/api/health` | [Overview](Overview#health-check) |
| GET | `/api/collections` | [Collections](Collections#list-collections) |
| GET | `/api/collections/meta/scaffolds` | [Collections](Collections#scaffolds) |
| GET | `/api/collections/{collection}` | [Collections](Collections#view-a-collection) |
| POST | `/api/collections` | [Collections](Collections#create-a-collection) |
| PATCH | `/api/collections/{collection}` | [Collections](Collections#update-a-collection) |
| DELETE | `/api/collections/{collection}` | [Collections](Collections#delete-a-collection) |
| DELETE | `/api/collections/{collection}/truncate` | [Collections](Collections#truncate-a-collection) |
| PUT | `/api/collections/import` | [Collections](Collections#import-collections) |
| POST | `/api/collections/meta/dry-run-view` | [Views](Views#try-a-query) |
| GET | `/api/collections/{collection}/records` | [Records](Records#list-records) |
| GET | `/api/collections/{collection}/records/{id}` | [Records](Records#view-a-record) |
| POST | `/api/collections/{collection}/records` | [Records](Records#create-a-record) |
| PATCH | `/api/collections/{collection}/records/{id}` | [Records](Records#update-a-record) |
| DELETE | `/api/collections/{collection}/records/{id}` | [Records](Records#delete-a-record) |
| GET | `/api/collections/{collection}/auth-methods` | [Auth](Auth#auth-methods) |
| POST | `/api/collections/{collection}/auth-with-password` | [Auth](Auth#log-in-with-a-password) |
| POST | `/api/collections/{collection}/request-otp` | [Auth](Auth#one-time-codes) |
| POST | `/api/collections/{collection}/auth-with-otp` | [Auth](Auth#one-time-codes) |
| POST | `/api/collections/{collection}/auth-with-oauth2` | [OAuth2](OAuth2#log-in) |
| GET, POST | `/api/oauth2-redirect` | [OAuth2](OAuth2#redirect-urls) |
| GET | `/api/collections/meta/oauth2-providers` | [OAuth2](OAuth2#providers) |
| POST | `/api/collections/{collection}/auth-refresh` | [Auth](Auth#refresh-a-token) |
| POST | `/api/collections/{collection}/impersonate/{id}` | [Auth](Auth#impersonate) |
| POST | `/api/collections/{collection}/request-verification` | [Email](Email#verify-an-email) |
| POST | `/api/collections/{collection}/confirm-verification` | [Email](Email#verify-an-email) |
| POST | `/api/collections/{collection}/request-password-reset` | [Email](Email#reset-a-password) |
| POST | `/api/collections/{collection}/confirm-password-reset` | [Email](Email#reset-a-password) |
| POST | `/api/collections/{collection}/request-email-change` | [Email](Email#change-an-email) |
| POST | `/api/collections/{collection}/confirm-email-change` | [Email](Email#change-an-email) |
| GET | `/api/realtime` | [Realtime](Realtime#connect) |
| POST | `/api/realtime` | [Realtime](Realtime#set-subscriptions) |
| GET | `/api/files/{collection}/{recordId}/{filename}` | [Files](Files#download) |
| POST | `/api/files/token` | [Files](Files#protected-files) |
| POST | `/api/batch` | [Batch](Batch#send-a-batch) |
| GET | `/api/settings` | [Settings](Settings#view-the-settings) |
| PATCH | `/api/settings` | [Settings](Settings#update-the-settings) |
| POST | `/api/settings/test/email` | [Email](Email#set-up-smtp) |

`{collection}` is always a collection name or id.

## Clients

The API is compatible with the official JavaScript SDK of the project PyBase is based on (see the Credits in the main [README](https://github.com/1sun12/PyBase/blob/main/README.md)). Any HTTP client works too: every example here uses `curl`.

## Not available yet

Logs, backups through the API, scheduled jobs, S3 storage and a dashboard. Their routes return 404. For backups, see [Running PyBase](Running#backups).
