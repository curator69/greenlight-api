# Greenlight API

A JSON API for movie data, written in Go with PostgreSQL. It has the parts a real API needs around its endpoints: accounts, permissions, rate limiting and metrics.

It uses the standard library plus a few small packages, with no web framework and no ORM.

## What it does

- **Movies:** add, update, delete, search by title, filter by genre, sort and page through results.
- **Accounts:** sign up, then activate with a token sent by email.
- **Permissions:** reading and writing movies are separate. New accounts can only read.
- **Rate limiting:** 2 requests a second for each IP address, with bursts of 4. You can change both.
- **Metrics:** request counts, response codes, timings and database stats at `/debug/vars`.

## Decisions worth a look

- **Tokens are random strings, not JWTs.** Only a SHA-256 hash is stored, so a leaked database doesn't leak usable tokens.
- **Two people can't overwrite each other's edits.** Each movie has a version number, and an update only goes through if the version hasn't changed since it was read.
- **Sort columns come from a fixed list**, because column names can't be passed to SQL as safe parameters.

Every request goes through the same chain:

```mermaid
flowchart LR
  request --> metrics --> r[panic recovery] --> cors[CORS] --> limit[rate limit] --> auth[authenticate] --> p[permission check] --> handler
```

## Endpoints

| Method | Path | Needs |
|---|---|---|
| GET | `/v1/healthcheck` | |
| GET | `/v1/movies` | `movies:read` |
| POST | `/v1/movies` | `movies:write` |
| GET | `/v1/movies/:id` | `movies:read` |
| PATCH | `/v1/movies/:id` | `movies:write` |
| DELETE | `/v1/movies/:id` | `movies:write` |
| POST | `/v1/users` | |
| PUT | `/v1/users/activated` | activation token |
| POST | `/v1/tokens/authentication` | |
| GET | `/debug/vars` | |

## Run it

You need Go 1.23, PostgreSQL and the [migrate](https://github.com/golang-migrate/migrate) tool.

Create an empty `greenlight` database, then put this line in both `.env` (read by the app) and `.envrc` (read by the Makefile):

```bash
GREENLIGHT_DB_DSN=postgres://username:password@localhost/greenlight?sslmode=disable
```

```bash
make db/migrations/up
make run/api
```

The API starts on port 4000. To receive activation emails, add your mail login to `.env`. It uses [Mailtrap](https://mailtrap.io) unless you pass `-smtp-host`.

```bash
SMTP_USERNAME=...
SMTP_PASSWORD=...
```

## Try it

```bash
# Sign up, then activate with the token from the email
curl -d '{"name":"Alice","email":"alice@example.com","password":"pa55word"}' localhost:4000/v1/users
curl -X PUT -d '{"token":"TOKEN_FROM_EMAIL"}' localhost:4000/v1/users/activated

# Sign in to get a token, which lasts 24 hours
curl -d '{"email":"alice@example.com","password":"pa55word"}' localhost:4000/v1/tokens/authentication

# Newest sci-fi movies first
curl -H "Authorization: Bearer YOUR_TOKEN" "localhost:4000/v1/movies?genres=sci-fi&sort=-year&page_size=5"
```

New accounts can't add movies. To allow it, run this in the database:

```sql
INSERT INTO users_permissions
SELECT users.id, permissions.id FROM users, permissions
WHERE users.email = 'alice@example.com' AND permissions.code = 'movies:write';
```

## Credits

Built while working through [Let's Go Further](https://lets-go-further.alexedwards.net/) by Alex Edwards.
