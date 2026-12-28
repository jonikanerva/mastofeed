# Mastofeed

Mastofeed polls your Mastodon home timeline, stores the statuses in
PostgreSQL, and publishes them as a JSON Feed at `/feed.json`. It is for
personal use: subscribe to your own home timeline in a feed reader.

## What it does

- Polls the home timeline at start and on a cron schedule (UTC).
- Stores each status once and rewrites it only when a rendered value
  changes, for example after an edit.
- Serves a JSON Feed (version 1) at `/feed.json`, with media attachments and
  an author footer in each item, and a small landing page at `/`.
- Answers conditional requests (`If-None-Match`) with `304 Not Modified`.

## Requirements

- [mise](https://mise.jdx.dev) and [rustup](https://rustup.rs). mise
  installs the other tools.
- A container tool. On an Apple silicon Mac: the Apple
  [container tool](https://github.com/apple/container/releases) 1.0.0 or
  later. On Linux: Docker. The local PostgreSQL servers run in containers.
  You do not install PostgreSQL.
- A Mastodon access token with read access to your account.
- A PostgreSQL database for the service.

## Setup (local)

1. Install the tools and the dependencies. `setup` also checks the
   container tool, starts its service when it is stopped, and fetches the
   PostgreSQL image.
   ```bash
   mise trust && mise run setup
   ```
2. Create your environment file and set your values:
   ```bash
   cp .env.example .env.local
   ```
   Use `.env.local`, not `.env`. The SQLx query macros read every `.env`
   file at compile time, and a value such as `*/5 * * * *` stops the build.
3. Run the service. `dev` starts the local PostgreSQL of this worktree,
   applies the migrations, and serves:
   ```bash
   mise run dev
   ```
4. Open `http://localhost:3000/feed.json`.

## Environment variables

- `DATABASE_URL`: PostgreSQL connection URL. The default `sslmode=prefer`
  uses TLS when the server offers it. `sslmode=require` also works. STACK.md
  §5 has the details. Locally, `mise run dev` and `mise run migrate` set it
  to the dev PostgreSQL of the worktree.
- `MASTOFEED_DATABASE_URL`: local only. When set, `mise run dev` and
  `mise run migrate` use this database instead of the dev PostgreSQL. Never
  set it to the production database.
- `MASTODON_BASE_URL`: base URL of your instance, for example
  `https://mastodon.social`. Item links point to this instance.
- `MASTODON_ACCESS_TOKEN`: access token of the account to read.
- `HOME_PAGE_URL`: public base URL of the service. The feed URL and the icon
  URL are built from it.
- `CRON_SCHEDULE`: poll schedule in UTC, five fields or six with seconds.
  Default `*/5 * * * *`.
- `PORT`: HTTP port. Default 3000.
- `FEED_LIMIT`: number of items in the feed, 1 to 1000. Default 200.
- `FEED_TITLE`: feed title. Default `Mastodon timeline`.
- `FEED_DESCRIPTION`: optional feed description.
- `LOG_FORMAT`: `json` (default) or `text`.
- `PUBLIC_DIR`: directory of the static files. Default `public`.

An invalid value stops the service at start. The message names the
variable but not its value.

## Commands

| Command | What it does |
| --- | --- |
| `mise run verify` | All checks: format, lint, query metadata, secrets, dependencies, build, tests |
| `mise run light` | The fast check: format, lint, script tests, and the tests without a database |
| `mise run test` | Unit and integration tests against a new PostgreSQL container for this run |
| `mise run build` | Release build |
| `mise run dev` | Migrate and run the service with `.env.local`, readable logs, and the dev PostgreSQL |
| `mise run migrate` | Apply the migrations to the dev PostgreSQL of this worktree |
| `mise run parity` | Compare the feed of the previous TypeScript service and of this service on your live timeline |
| `mise run db:start` / `db:stop` | Optional: keep the dev PostgreSQL of this worktree running / stop it. The data stays in a container volume. |
| `mise run db:info` | Show the PostgreSQL servers of this worktree |
| `mise run db:psql` | Open `psql` on the dev PostgreSQL |
| `mise run db:dump <file>` | Write the dev database to a `pg_dump` archive |
| `mise run db:restore <file>` / `db:clone <path>` / `db:reset` | Replace the dev database with an archive, the dev database of another worktree, or an empty one. The old one goes to `.tmp/db/backups/`. |
| `mise run db:gc` | Run the clean-up now and remove the kept test containers of this worktree |
| `mise run pg:rehearse <old> <new>` | Rehearse a PostgreSQL major upgrade with `pg_upgrade` in containers |

You do not start or stop a database yourself. `dev` and `migrate` start the
dev PostgreSQL of the worktree and stop it at exit. Each test run gets its
own PostgreSQL and removes it at the end. Parallel runs and worktrees do not
share databases. Each task first removes the servers of ended runs and the
dev data of removed worktrees; before you move a worktree, run
`mise run db:dump <file>`. Set
`MASTOFEED_DB_KEEP=failed` to keep the test container of a failed run for
debugging. STACK.md §3 has the details. Before this change, `db:start`
started the shared test server on port 55432; the tests now start their
own servers.

The binary has two commands: `mastofeed migrate` applies the migrations and
exits; `mastofeed serve` (the default) serves HTTP and polls.

## Endpoints

- `/`: landing page
- `/feed.json`: JSON Feed
- `/health`: liveness, with the deployed version when Railway provides it

## Deployment

The service runs on Railway, and its database runs on Neon
(docs/adr/0003). Railpack builds the service from `railpack.json`, and
the start command runs the migrations before the server starts. `STACK.md`
§15 describes the settings, the release checks, and the recovery.
