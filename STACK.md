# STACK.md — Mastofeed: Rust / Axum service with PostgreSQL

> One Rust service polls the owner's Mastodon home timeline into PostgreSQL
> and serves it as a JSON Feed. Axum, Tokio, and Tower provide HTTP and
> concurrency. SQLx gives checked SQL. Jiff represents time. There is no
> browser application: the landing page is one static HTML file.

This file adapts the agent-setup profile `stacks/STACK-RUST.md` (selection of
15 October 2026) to this repository. The risk classes (§0) and the fast
check, the tests outside CI, and the local services (§3) come from the
profile at agent-setup commit `1636ea2` (29 November 2026), the version of
`DOCTRINE.md` and `CLAUDE.md`. This file is used with `DOCTRINE.md` (P1–P9)
and `CLAUDE.md`. MUST, MUST NOT, SHOULD, and MAY have the meanings in the
doctrine. A rule of the profile that this file does not adopt is listed in
§0 "Not applicable" with its reason, or in §13 as an exception.

---

## 0. Project shape

- **Project risk rationale:** one user (the owner) reads the feed in a feed
  reader. A failure delays or breaks the owner's reading; nobody else depends
  on the service. The data is a copy of the owner's home timeline: other
  people's public and unlisted statuses. The highest-risk asset is the
  Mastodon access token, which gives read access to the owner's account. A
  leak of the token or the status data is the worst outcome. A broken feed is
  recoverable by a revert PR in minutes (§15). A loss of the database is
  recoverable only inside the Neon history window of 6 hours; there is no
  other backup (§5). Feed readers key their read state by
  item id, so a change of item ids or links is visible to the owner and hard
  to undo.
- **Change risk:** `DOCTRINE.md` (introduction) decides the risk class of
  each changed surface. High-class surfaces of this project:
  - stored data: `migrations/`, the queries, the upsert, and the change
    guard in `crates/server/src/store.rs`, the stored `raw` format
    (`crates/server/src/mastodon/keys.rs`, `crates/domain/src/status.rs`,
    docs/adr/0001), the query metadata in `.sqlx/`,
    `crates/server/sqlx.toml`, and the sync and the paging in
    `crates/server/src/poller.rs`: the database is the only copy of older
    statuses;
  - secrets and access control: the Mastodon access token and
    `DATABASE_URL` in `crates/server/src/config.rs`, the token in the
    requests of `crates/server/src/mastodon.rs`, and the redaction of both
    in logs and errors (`crates/server/src/observability.rs`), and a new
    dependency or a dependency with a build script or a proc macro
    (`Cargo.toml`, `Cargo.lock`; §13). The service has no accounts and no
    sessions;
  - private data: the stored statuses, in a response other than
    `/feed.json`, a log line, or an error;
  - the item `id` and `url` values of the feed
    (`crates/domain/src/feed.rs`): feed readers key their read state by
    them, so a revert does not undo a change;
  - spending: a change that makes the Neon compute active for more time
    (the poll schedule, a database query for each feed request; §5), a new
    paid service, or a new provider;
  - the release path: `railpack.json`, `rust-toolchain.toml`, the Railway
    and Neon settings (§15), and the `migrate` and `serve` commands
    (`crates/server/src/main.rs`, `crates/server/src/lifecycle.rs`);
  - the check gates: the check tasks of `mise.toml`, `scripts/`,
    `clippy.toml`, `deny.toml`, `.gitleaks.toml`, `.claude/settings.json`,
    and `DOCTRINE.md`, `CLAUDE.md`, and this file.

  Every other surface has the light class, for example the other values of
  the feed output, the HTML of an item, the landing page in `public/`, the
  HTTP headers except the status code and a redirect of `/feed.json`, a test of a light-class surface, and a document that is not
  a contract. The parity tests of `/feed.json` stay required for them
  (§14). A class does not waive a required check.
- **Shape:** one Rust service in a two-crate workspace. No SPA, no API client.
- **Critical execution paths:** (1) poll: timeline request, key conversion,
  normalization, upsert; (2) feed: query, render, conditional response.
  Blocking work must not stall async I/O.
- **Reason for Rust:** owner decision (2026-10-14) to align with the owner's
  other Rust services on Railway (commute, psstore). The profile notes that a
  small integration service may cost less as one TypeScript system; the owner
  accepted that trade-off.

### Not applicable (with reasons)

| Profile part | Reason |
| --- | --- |
| Frontend: TypeScript 7, React, Vite, TanStack, pnpm, Oxlint, Vitest (§1, §2, §2.4) | No browser application. `public/index.html` is static and unchanged. |
| OpenAPI, utoipa, Hey API, Zod, `contract:check` (§2.1) | No application API and no generated client. The public contract is JSON Feed version 1, checked by parity tests against the TypeScript output (§14). |
| Playwright and axe journeys (§11) | No interactive UI. HTTP tests check the static files and headers. |
| Authentication and sessions (§2.5) | No accounts. `/feed.json` is public by design (`VISION.md`). |
| Node.js and Prettier | The repository has no JavaScript. Markdown and JSON files have no formatting check (§14 gap). |
| Tailwind, uuid, rust_decimal, proptest | No current need. Request ids are a process counter (§8). |

### Repository layout and boundaries

```text
crates/
  domain/src/         # status normalization, JSON Feed rendering, HTML escaping, JS value rules
  server/src/         # config, Mastodon adapter, store, poller, HTTP, logging, lifecycle
  server/tests/       # integration tests and fixtures (golden files of the TypeScript service)
  server/sqlx.toml    # SQLx macro type overrides (TIMESTAMPTZ -> jiff_sqlx::Timestamp)
  server/build.rs     # rebuild the server crate when migrations/ changes
migrations/           # SQLx migrations
.sqlx/                # committed SQLx query metadata
public/               # static landing page and favicon
scripts/              # db.sh + db-project.sh (local PostgreSQL containers), db-lock-test.sh, db-service-test.sh, parity.sh (owner-run live check),
                      # pg-upgrade-rehearsal.sh (pg_upgrade rehearsal)
docs/adr/             # decisions
.claude/              # Claude Code agents and skills (copy of agent-setup, PR #8)
.agents/              # Codex skills (copy of agent-setup, PR #8)
.codex/               # Codex agents (copy of agent-setup, PR #8)
Cargo.toml  Cargo.lock  rust-toolchain.toml  clippy.toml  deny.toml  mise.toml
railpack.json  .gitleaks.toml
STACK.md  VISION.md  DOCTRINE.md  CLAUDE.md
```

- `mastofeed-domain` depends only on `jiff`, `serde`, and `serde_json`. It
  MUST NOT depend on Axum, Tokio, SQLx, reqwest, or the server crate. It reads
  no clock, environment, or file; the server passes `now` and the settings.
- `mastofeed-server` owns all effects: configuration, the Mastodon adapter
  (`mastodon.rs`, `mastodon/keys.rs`), the store (`store.rs`), the poller
  (`poller.rs`), the feed in memory (`feed_cache.rs`), HTTP (`http.rs`),
  logging (`observability.rs`), and the
  process lifecycle (`lifecycle.rs`, `main.rs`).
- Cargo enforces the crate dependencies. Purity inside the domain crate (no
  `std::env`, `std::fs`, `Timestamp::now`) is a review check; there is no
  Clippy disallowed-method rule yet.

---

## 1. Language & Runtime

- **Language:** Rust 1.100.1, edition 2024, pinned in `rust-toolchain.toml`
  with rustfmt and Clippy. `rust-version = "1.100"` in the workspace; the
  server crate repeats it (§15, Railpack).
- **Dependency MSRVs:** SQLx 0.9.1 and jiff-sqlx 1.0.0 declare 1.94; the
  others are lower or undeclared and build with 1.100.1.
- **Runtime:** a native Linux binary in the Railpack runtime image. A local
  macOS build does not validate the Linux artifact.
- **Package manager:** Cargo with workspace dependency inheritance, committed
  `Cargo.lock`, `--locked` on every task.
- **Strictness:** the workspace lints of the profile (`unsafe_code = "forbid"`,
  Clippy pedantic, and the deny list) plus `missing_debug_implementations`.
  `clippy.toml` allows unwrap, expect, panic, and print in tests. The
  integration test binary has one `#![expect(clippy::unwrap_used)]` with a
  reason, for its helper functions.

### Provisioning

Install mise and rustup. Then run in the repository root:

```bash
mise trust && mise run setup
```

`rust-toolchain.toml` owns the Rust version. `mise.toml` owns the other
tools: sqlx-cli 0.9.1 (built from source with the `postgres` feature),
cargo-deny 0.22.2, cargo-nextest 0.9.152, cargo-shear 1.14.1, and Gitleaks
8.30.1. It also owns the PostgreSQL image of the local servers
(`MASTOFEED_PG_IMAGE`, §3).

The Mac has no PostgreSQL install. The local servers run in Apple
containers: install the
[container tool](https://github.com/apple/container/releases) 1.0.0 or
later (Apple silicon, macOS 26). `mise run setup` and the database tasks
start the service of the tool when it is stopped (§3). `mise run setup`
checks the tool and fetches the image.
The tool is shared by all projects of the Mac: do not stop the system
service or remove images or containers of other projects.

---

## 2. Frameworks

| Concern | Technology | Role |
| --- | --- | --- |
| HTTP | Axum 0.8, tower-http 0.6 | Routes, static files (`ServeDir`), security headers, panic containment |
| Concurrency | Tokio 1 (multi-thread, 2 workers) | Async I/O, the poller task, signals |
| Errors | `Result`, enums, thiserror | Fixed-text error kinds per adapter |
| Wire representation | serde, serde_json (`preserve_order`) | Mastodon JSON, the feed document |
| Time | Jiff 1, jiff-sqlx 1 | `Timestamp` everywhere; cron times in UTC |
| Schedule | croner 5 (`std` and `jiff` features) | `CRON_SCHEDULE` |
| Persistence | PostgreSQL 19, SQLx 0.9 | Checked query macros, migrations, transactions |
| Outbound HTTP | reqwest 0.13 (rustls, gzip) | The Mastodon timeline request |
| Logging | tracing, tracing-subscriber | One line per event with a field allowlist |
| Tests | nextest, `#[sqlx::test]`, Tokio test utilities | Unit, integration, parity, lifecycle |

### 2.1 Public contract: JSON Feed parity

`/feed.json` MUST stay equal to the output of the TypeScript service
(commit `d17168d`, `feed` 5.1.0 `json1()`), because feed readers depend on
item ids, links, and HTML. The rules are in `crates/domain/src/feed.rs`:
JSON Feed version 1, four-space indentation, fixed key order, keys omitted
by JavaScript truthiness, dates with exactly three fraction digits, items
oldest first, `escapeHtml` of `& < > "` only, and links of the form
`MASTODON_BASE_URL/@acct/id`. `crates/server/tests/fixtures/golden` holds the
TypeScript output for a synthetic timeline; `parity.rs` compares the parsed
JSON (gate) and the bytes. A change of the output is a product change
(`VISION.md`).

Intentional difference (issue #9, owner decision 2026-10-19): the poller
pages the statuses that are newer than the newest stored status (§2.3). The
TypeScript service requested one page of 40 and lost the older statuses of
a larger gap. When at most 40 statuses are newer, the stored rows and the
feed stay equal to the TypeScript service. The requests differ only by one
last request with `max_id`, which gets an empty page; `parity.rs` checks
this. With more than 40, the Rust service stores more statuses, so its feed
has items that the TypeScript feed does not have. The existing items stay
equal.

### 2.2 Errors and failure containment

- Public failures use RFC 9457 `application/problem+json` with `type`
  (`about:blank`), `title`, `status`, and a stable `code`: `not_found` (404,
  also for an unsupported method), `unavailable` (503, the cache is empty
  and the feed query failed or passed its 20 s deadline; §9), `internal_error` (500, a panic or a render
  failure). Bodies contain no SQL, URL, or error text.
- `CatchPanicLayer` turns a handler panic into the 500 problem. The poller
  catches a panic of one sync and continues with the next schedule time.
- A failed sync writes nothing: the upsert runs in one transaction. A failed
  request on any page fails the whole sync, so the next sync requests the
  same gap again.
- A body above the 2 MiB limit fails the sync with `body_too_large`, also on
  a later page and in the check request after the page cap. Every sync then
  fails in the same way until newer statuses push the large status out of
  the requested range: about 240 statuses (the newest page, 5 pages, and the
  check request). Until then, the feed gets no new statuses.
- Adapters map every failure to a fixed kind (`MastodonError`, `StoreError`)
  with a fixed `code()` for logs. Transport error text never leaves the
  adapter, because it can contain the request URL.
- An invalid timeline entry (no id, no url, invalid time) is left out and
  counted as `rejected`; the other entries are stored. This is the partial
  success of the TypeScript service.

### 2.3 Outbound source: Mastodon

`MastodonClient` (`crates/server/src/mastodon.rs`):

- `GET {MASTODON_BASE_URL}/api/v1/timelines/home?limit=40[&since_id=…][&max_id=…]`
  with `Authorization: Bearer` (a sensitive header value), `Accept:
  application/json`, and `User-Agent: mastofeed/<version>`.
- One sync requests the newest page (no `since_id`). When a stored status
  exists, it then requests the newer statuses with `since_id` set to the
  newest stored id. After a page with entries, the next request adds
  `max_id` set to the id of the oldest entry of that page (for a boost, the
  id of the boost), like the `next` link of Mastodon. Only an empty page
  ends the requests. A short page does not, because Mastodon applies the
  limit before it removes deleted statuses.
- The page cap is 5 pages of newer statuses (`NEWER_PAGE_CAP`, 200
  statuses, the default feed length). After 5 pages, one more request of
  40 tells whether more newer statuses exist; its entries are not stored.
  If they exist, the sync stores what it received and logs a warning with
  `code` `page_cap`. The older statuses of the gap stay missing, because
  the next sync starts from the new newest stored status.
- Body budget: the response bodies of one sync stay at or below two
  maximal bodies (`BODY_BUDGET_PAGES`, 2 × 2 MiB = 4 MiB). A request
  starts only if a maximal body still fits, so all 7 requests run while
  the pages average at most about 0.3 MiB. A page of 40 statuses is
  usually below 200 KiB. With larger pages, the sync stores what it
  received and logs a warning with `code` `body_budget`. The warning can
  also appear when no status is missing.
- Memory: the body limit is 2 MiB, 10 times a usual page. The memory bound
  covers Mastodon status entities, not every JSON shape (owner decision
  2026-10-19). The measurements show it for status-like bodies only. The service reads only the owner's instance, and
  its serializers produce status objects with fixed fields. A byte limit
  cannot bound the parsed size of every JSON shape.
- The ignored tests in `tests/integration/memory.rs` measure one sync at
  the body budget: two bodies just below the limit (macOS arm64, release
  build, 2026-10-19, two runs each). The container limit is 250 MB, about
  238 MiB (§15). The Linux numbers are not measured.

  | Body shape | 2 MiB limit | 4 MiB limit |
  | --- | --- | --- |
  | Hashtag objects (status-like) | +45 MiB | +87 MiB |
  | Array of small numbers (synthetic) | +149 MiB | +299 MiB |
  | One-element arrays (synthetic) | +395 MiB | not measured |
  | One-key objects (synthetic) | +212 MiB | not measured |

- A page whose oldest entry has no string id stops the requests, with
  `code` `missing_cursor`.
- Request bounds of one sync: at most 7 requests (`MAX_SYNC_REQUESTS`).
  A sync has a 240 s deadline: 7 requests at the 30 s timeout plus 30 s
  for the database work, which usually takes well below 1 s. A
  compile-time assertion in `poller.rs` keeps the deadline above that sum.
- Redirects are off, so the token never goes to another host.
- Connect timeout 10 s. The request timeout of 30 s covers the body. The
  body limit is 2 MiB after decompression. One sync has a 240 s deadline.
- Any 2xx status is a success, like masto.js. The body MUST be a JSON array.
  `serde_json::Value` keeps the last of repeated keys, like `JSON.parse`.
- `mastodon/keys.rs` converts every object key to camelCase with the rules
  of `change-case` 5, except keys with `:` or a leading `_` (docs/adr/0001).
- No retry inside a sync. The next scheduled sync is the retry.

---

## 3. Build & verify commands

| Variable | Command |
| --- | --- |
| `$FORMAT_CMD` | `mise run format` |
| `$LINT_CMD` | `mise run lint` |
| `$BUILD_CMD` | `mise run build` |
| `$TEST_CMD` | `mise run test` |
| `$VERIFY_CMD` | `mise run verify` |

- **format:** `cargo fmt --all`. `format-check` runs it with `--check`.
- **lint:** `cargo clippy --workspace --all-targets --locked -- -D warnings`
  with `SQLX_OFFLINE=true`.
- **build:** `cargo build --release --locked --package mastofeed-server` with
  `SQLX_OFFLINE=true`.
- **test:** runs `scripts/db-lock-test.sh` (the lock test of
  `scripts/db.sh`; a temporary directory only, no container) and
  `scripts/db-service-test.sh` (the service start test of `scripts/db.sh`
  with a stub `container` program; no container). Then it starts
  a new test server and runs `cargo nextest run --workspace --locked` and
  `cargo test --doc --workspace --locked`.
- **verify:** format-check, lint, `sqlx:check`, `scan:secrets`, `scan:deps`,
  build, and test, in this order, on one test server. It stops at the first
  failed step.
- **Vulnerability check:** `mise run scan:deps` (`cargo deny --locked check`
  reads the RustSec advisories for `Cargo.lock`); `verify` runs it. Gap: no
  advisory check covers the mise tools, the Rust toolchain, the PostgreSQL
  image, or Railpack.
- **Fast check:** `mise run light`, for development (`DOCTRINE.md` P6). It
  runs format-check, lint, `scripts:check` (the Bash syntax check of
  `scripts/*.sh`, `scripts/db-lock-test.sh`, and
  `scripts/db-service-test.sh`), the nextest tests that need no database
  (the unit tests of the two crates and the `mastodon` tests of the
  `integration` test binary, which use a fake HTTP server on `127.0.0.1`),
  and the doc tests. It needs no network, no container, and no database.
  `scripts/db-lock-test.sh` needs `ps`, and the Claude Code sandbox blocks
  `ps`, so
  `scripts/db-lock-test.sh` fails inside the sandbox.
  `.claude/settings.json` lists `light` in `sandbox.excludedCommands`, so
  Claude Code runs a plain `mise run light` outside its sandbox. It does not replace `$VERIFY_CMD`.
- **Tests that CI does not run:** the repository has no CI pipeline, so
  every check is local. `mise run light` leaves out `sqlx:check`, every
  test of `crates/server/tests/integration/` except `mastodon.rs` (the
  database tests, which include the parity tests of `/feed.json`, and three
  tests of `lifecycle.rs` that need no database),
  `scan:secrets`, `scan:deps`, and the release build. Before review, the
  implementer runs the ones that the change touches: `mise run sqlx:check`
  for a query or a migration, and `mise run test` for the server, the feed
  output, the database, or `scripts/`. `mise run verify` runs every check
  except the Bash syntax check of `scripts/*.sh`; only `mise run light`
  runs that one. `DOCTRINE.md` P9 states who runs the full
  `mise run verify`.
- **Local services:** PostgreSQL in Apple `container` is the only local
  service. `setup`, `dev`, `migrate`, `test`, `sqlx:check`, `sqlx:prepare`,
  `verify`, `parity`, `pg:rehearse`, and the `db:` tasks first read
  `container system status`. When the service is stopped, `scripts/db.sh`
  starts it with `container system start --enable-kernel-install` and no
  question to the user; the service stays running after the task. Each
  task then starts its own server and waits until PostgreSQL answers
  ("Local PostgreSQL servers" below). Each worktree has its own dev server,
  and each test run its own test server. A task removes only the servers
  of this repository whose run ended. An agent sandbox blocks the service;
  the task then fails with "an agent sandbox blocks the Apple container
  service" and starts nothing. Run the task outside the sandbox
  ("Sandboxes" below).
- **Other tasks:** `sqlx:prepare` (regenerate `.sqlx` after a query or
  migration change), `dev` (migrate and run with `.env.local`, text logs,
  and the dev server; it stops the dev server at exit), `migrate` (migrate
  the dev server), `parity` (owner-run live check, §14), and `pg:rehearse
  <old tag> <new tag>` (PostgreSQL major upgrade rehearsal, §15). The `db:`
  tasks are optional tools: `db:start` / `db:stop` (keep the dev server
  running / stop it), `db:info`, `db:psql`, `db:dump`, `db:restore`,
  `db:clone`, `db:reset` (dev data), and `db:gc` (the clean-up now, and the
  kept test servers of this worktree).
- Agents use these tasks for every local database. Do not start, stop, or
  remove PostgreSQL containers or volumes with other commands.

**Dependency freshness check** (`DOCTRINE.md` P7). `DOCTRINE.md` P7 states
when it is due. Run it on the current `main`. Every step is read-only. The steps need
network access to crates.io, GitHub, the mise registries, and Railway. An
unavailable step is a recorded gap, not a pass.

1. `cargo update --dry-run --verbose`. It lists newer SemVer-compatible
   versions in `Cargo.lock`. The direct dependencies have exact `=` pins, so
   this step shows them as `Unchanged` with the available version.
2. Compare each entry of `[workspace.dependencies]` in `Cargo.toml` with the
   latest stable release on crates.io (`max_stable_version` of
   `https://crates.io/api/v1/crates/<name>`). This step also finds new
   SemVer-incompatible versions.
3. `mise outdated --bump --local`. It compares the pins in `mise.toml` with
   the latest releases that are older than `minimum_release_age` in
   `mise.toml`. It does not cover `MASTOFEED_PG_IMAGE`. Compare the tag of
   that image with the latest PostgreSQL release of the production major
   version (postgresql.org) and with the tags of the official `postgres`
   image (`https://hub.docker.com/v2/repositories/library/postgres/tags/<tag>`,
   field `tag_last_pushed`). The minimum release age (§15 Dependencies)
   counts from that push time, also for a new digest of the same tag. A
   newer major version is an infrastructure
   decision, not a tool update (§5). For an update, change the tag and the
   digest of the image index together; `container image inspect <tag>`
   prints the digest (field `descriptor.digest`).
4. `mise latest rust`. It applies the release age rule. Compare the result
   with `rust-toolchain.toml`. `rustup check` shows the newest stable Rust
   without the age rule.
5. Compare each infrastructure version in §15 Infrastructure with its latest
   stable release: the PostgreSQL major version of the Neon project
   `mastofeed` (`neon projects get old-dust-79605310`, field
   `pg_version`) with the latest PostgreSQL major version, and the
   Railpack version of the active `mastofeed` deployment with the latest
   release of `railwayapp/railpack`. Neon applies the minor updates, so
   the running production minor version is not checked (§15
   Infrastructure).

Record the result, the deps PR links, and each retained pin with its reason
and reassessment condition in the PR of the run.

**Local PostgreSQL servers.** `scripts/db.sh` runs every local server in an
Apple container of `MASTOFEED_PG_IMAGE` (`mise.toml`), the official
`postgres` image of the production major version, pinned by tag and digest.
The tasks start and remove the servers themselves, so a developer or an
agent runs only `dev`, `migrate`, `test`, `sqlx:*`, `verify`, or `parity`.

`scripts/db.sh`, `scripts/db-lock-test.sh`, and
`scripts/db-service-test.sh` are the same files in caltodo, mastofeed, and
spot-price; keep them byte-identical (docs/adr/0005). A lock
or a test server slot is a directory with an owner file. A process removes a
stale one only under a kernel lock (`flock`) on its `.guard` file, after a
second check. `scripts/db-project.sh` holds the
settings of this project: the names, the port range, and TLS.

| Server | Lifetime | Data | Database | Used by |
| --- | --- | --- | --- | --- |
| Dev | One per worktree. A command that needs it creates its container; the last such command of the worktree removes the container at exit. `db:start` keeps it running until `db:stop`. | Volume `mastofeed-dev-<worktree id>-pg<major>`, durable PostgreSQL defaults (`fsync` and `synchronous_commit` on) | `mastofeed` | `dev`, `migrate`, `db:psql`, `db:dump`, `db:restore`, `db:clone`, `db:reset` |
| Test | One per independent run. Removed at the end of the run. | tmpfs; `fsync`, `synchronous_commit`, and `full_page_writes` off | `mastofeed_dev`, migrated; `#[sqlx::test]` creates and drops one database per test | `test`, `sqlx:check`, `sqlx:prepare`, `verify`, `parity` |

A stop removes the container, because a stopped container keeps a copy of the image (about 750 MB). The data stays in the volume, and the next start creates the container again on a new port. The clean-up also removes stopped dev containers, for example of an earlier version of the script.

- **Identity.** The worktree id is the first 12 hex digits of the SHA-256
  of the absolute checkout path. Two worktrees never share a server, also on
  the same branch. A test server name adds a random run id:
  `mastofeed-test-<worktree id>-<run id>`. Two test runs in one worktree
  get two servers.
- **Network.** Each server publishes its port on `127.0.0.1` only, on a
  random host port from 30000 to 39999 (caltodo uses 20000–29999 and
  spot-price 40000–48999; all stay below the macOS ephemeral range).
  `container run` fails when the port
  is in use; the script then tries another port, at most 20 times. A
  dev server gets a new port at each start, because each start creates its
  container again; its data stays in the volume. `db:info` shows the port.
- **Authentication.** Every connection through the published port needs
  the password of the server (`scram-sha-256`). A check on 2026-11-15
  rejected a wrong and a missing password on `127.0.0.1`. The VM address
  of the container (`192.168.64.x`) did not accept a connection from the
  host, also with the right password. A test server gets a random
  password per run. The dev password is in `.tmp/db/dev-password`
  (git-ignored, mode 600); `db:start` applies it on each start. The tasks
  build `DATABASE_URL` with the password; tests that build a URL keep the
  credentials of `DATABASE_URL` (`lifecycle.rs`).
- **TLS.** The container command creates a self-signed X.509 v3
  certificate (`openssl req -x509`, RSA 2048) in the container, outside the
  data volume, owned by the `postgres` user with key mode 600. A key from a
  macOS bind mount would have the wrong owner and mode. Every server offers
  TLS, like production (§5), and also accepts connections without TLS.
- **Readiness.** The script waits until `pg_isready` answers on TCP in the
  container and the server answers a PostgreSQL SSLRequest through the
  published port. An open TCP port is not enough: after a change of the
  container network, the published port of an older container accepts
  connections but never answers. A running dev server whose port does not
  answer is created again; its data stays in the volume. The image runs a
  temporary server without TCP during the first initialization; it does not
  count. Then the test server is migrated with `sqlx migrate run`.
- **Isolation from other databases.** The test tasks set `DATABASE_URL` to
  their own test server, so a `DATABASE_URL` in the shell or in
  `.env.local` cannot reach them. `dev` and `migrate` use the dev server of
  the worktree and ignore the `DATABASE_URL` of `.env.local`. Only
  `MASTOFEED_DATABASE_URL`, set in the shell or in `.env.local`, selects
  another database. Do not set it to production: production migrates at
  start (§15).
- **Nesting.** `verify` runs its steps on one test server
  (`with-test-db --share`). Its nested `sqlx:check` and `test` tasks reuse
  that server because `MASTOFEED_DB_SHARE=1` and
  `MASTOFEED_TEST_DATABASE_URL` are set. Any other run, also beside a
  running `verify`, gets its own server. Do not set these two variables in
  a shell: then the test tasks use that URL and start no server.
- **Limits.** Each server is one lightweight VM with 2 CPUs and 1 GiB of
  memory (`MASTOFEED_DB_CPUS`, `MASTOFEED_DB_MEMORY`). At most 4 test
  servers run at the same time on the Mac, over all worktrees of this
  repository (`MASTOFEED_DB_MAX_TEST`). A run waits for a free slot. The
  slots are lock directories in `.git/mastofeed-db/slots`.
- **Locks.** macOS has no `flock(1)`, so the script uses lock directories with
  the owner PID and process start time; a lock of a dead owner is stale. A
  process removes a stale lock or slot only under a kernel lock (`flock`) on
  its `.guard` file, after a second check. Two processes never hold one lock
  when every worktree runs this version of `scripts/db.sh`. An owner counts as
  gone only when `ps` and `kill -0` both find no process with its PID, or `ps`
  finds another start time. An error of `ps` keeps the lock, the slot, and the
  test server of the owner.
  One lock protects the creation of the dev server of a worktree.
  One lock makes `sqlx:prepare` and `sqlx:check` of a worktree run one at a
  time: prepare rewrites `.sqlx`, both modes write `target/sqlx-tmp`, and
  check mode clears and writes `target/sqlx-prepare-check` (sqlx-cli 0.9.0,
  `prepare.rs`). Both modes also set the modification time of the
  workspace sources to force a recompile, so a parallel run in the same
  worktree can rebuild. Cargo locks `target/` for builds itself. Two
  parallel `verify` runs in one worktree passed. The HTTP tests bind port 0
  and use no work directory, so parallel test runs do not collide.
- **Clean-up.** A run removes only its own server, on exit and on SIGINT,
  SIGTERM, or SIGHUP. The command runs in its own process group in the
  background of the script, so a signal stops the command, cargo, and the
  test binaries, and removes the server at once. Every command that starts
  a server, `pg:rehearse`, and `db:gc` first remove: the stopped dev containers that no command is creating (under the dev lock of their worktree; their volumes stay); the test and rehearsal
  servers and volumes of this repository whose owner process is gone (label
  `mastofeed.owner`), and the dev server and dev volume of a worktree whose
  directory is gone (label `mastofeed.path`), when git no longer lists the
  worktree and its parent directory still exists. This deletes the dev data
  of that worktree: before you move a worktree, run `db:dump`. The script
  never runs a prune command.
- **Dev data.** `db:restore`, `db:clone`, and `db:reset` replace the dev
  database. They first write a non-empty database to `.tmp/db/backups/`.
  The next `dev` or `migrate` migrates the result. The data directory of one
  major version does not start on another, so the volume name holds the
  major version; move data with `db:dump` and `db:restore`. A volume
  without the suffix comes from the first version of the script and holds
  major version 18.
- **Debugging.** `MASTOFEED_DB_KEEP=failed` keeps the test server of a
  failed run, and `MASTOFEED_DB_KEEP=always` keeps it after every run. The
  script prints the `DATABASE_URL` and writes the server log to
  `.tmp/db/logs/`. `mise run db:gc` removes the kept servers of the
  worktree.
- **No dev data in tests.** Test servers start empty and get only the
  migrations and the test fixtures.

**No `.env` file.** The local settings of the service are in `.env.local`.
The SQLx query macros parse every `.env` file in the crate directory and its
parent directories at compile time, also with `SQLX_OFFLINE=true`. An
unquoted value with spaces, such as `CRON_SCHEDULE=*/5 * * * *`, stops the
build. sqlx-cli runs with `--no-dotenv`.

**Sandboxes.** The container tool talks to its system service over XPC. A
host sandbox that blocks XPC, such as the default Seatbelt sandbox of Claude
Code, makes every database task fail with "an agent sandbox blocks the
Apple container service"; the task starts nothing. `.claude/settings.json` lists the database tasks
in `sandbox.excludedCommands`, so Claude Code runs them outside its sandbox.
The entries match only a plain call such as `mise run verify`; a call with
`cd`, a pipe, or a redirect stays in the sandbox. A failure in a sandbox is a
missing environment, not a pass. The tests also bind `127.0.0.1` ports.

**Measurements** (2026-11-15, MacBook with 8 CPU cores, container 1.0.0,
image 18.7). The host had a load average of 60 to 95 from other projects
during most measurements, so the numbers vary much and are not budgets.

| Step | Result |
| --- | --- |
| First image fetch | not measured for the arm64-only fetch of `setup`; the first fetches fetched all platforms and took several minutes |
| New dev server to ready (with volume) | 4.7 s; an existing running server 1.3 s (`db:start`) |
| New test server to ready, migrated | 3.8 to 6.3 s |
| Nextest suite on a test server | 7.5 to 30 s (most runs 14 to 21 s) |
| Nextest suite on the former native server (conda 18.7, fsync off) | 6.7 s; cold start with `initdb` 2.4 s |
| Two test runs in parallel in one worktree, dev server running | both passed, 40 s wall time with a third run interrupted |
| Two `verify` runs in parallel in one worktree | both passed; the second waited for the SQLx lock |
| `mise run test` interrupted during nextest (SIGINT, SIGTERM) | exit 130 and 143; no process of the run left; server removed; the next run passed |
| Memory of the idle dev server | 144 MiB used of the 1 GiB VM limit |

The containers cost about 4 to 6 s per run for the server start and make
the suite slower than the former native server. They give each run its own
server without a PostgreSQL install.

---

## 4. Performance budgets

| Budget | Adopted value and conditions | Evidence |
| --- | --- | --- |
| Memory | Container limit 250 MB (existing Railway setting). No tighter budget is adopted. | Local macOS arm64 release build: 9.6 MiB RSS idle, 10.2 MiB after 200 feed requests (2026-10-14, before the feed cache). The cache holds one feed document: 350 KB for the 200 items of production on 2026-11-17. |
| Startup | Ready (first `/health` 200) within the Railway healthcheck timeout of 60 s, including migrations. | Local: 53 ms to ready, excluding migrations. |
| Feed latency | No budget. The feed reader polls a few times per hour. | Local, 6 items: p50 0.46 ms, p99 1.41 ms. |
| Image size | No budget. | Release binary 6.9 MB (macOS arm64). |

These are measurements, not gates. Do not raise a budget to fit a result.

---

## 5. Persistence shape

- **Storage:** Neon PostgreSQL 19 (project `mastofeed`, id
  `old-dust-79605310`, region `aws-eu-central-1`, database `neondb`, Free
  plan, compute size fixed at 0.25 CU), one table `mastodon_statuses` (primary
  key `id` text; index on `created_at`). The schema is the schema of the two
  Drizzle migrations of the TypeScript service.
- **`raw` column:** the unwrapped status object with masto.js camelCase keys
  (docs/adr/0001). The feed reads `account.avatar`, `account.avatarStatic`,
  and `mediaAttachments` from it. Interaction counts in `raw` are a snapshot
  of the last real change and go stale on purpose.
- **Change guard:** the upsert rewrites a row only when one of the typed
  columns (except `created_at`) or `raw -> 'mediaAttachments'`, `raw ->
  'account' -> 'avatar'`, or `raw -> 'account' -> 'avatarStatic'` differs
  (`IS DISTINCT FROM`, jsonb equality). The reasons are in `store.rs`.
- **Queries:** SQLx `query!` macros with committed `.sqlx` metadata.
  `sqlx.toml` maps `TIMESTAMPTZ` to `jiff_sqlx::Timestamp`.
- **Atomicity:** one transaction per sync. Competing writers (the old and the
  new deployment during a rollover) are safe: both write the same values,
  and the primary key resolves the race.
- **Migrations:** numbered SQLx files in `migrations/`. `0001_baseline.sql`
  is idempotent and changes nothing on the production schema. SQLx records
  it in `_sqlx_migrations`; the Drizzle records in the `drizzle` schema stay.
  The migration runs as a separate step before the server starts (§15).
  New migrations MUST stay compatible with the running release (expand and
  contract) and MUST NOT break the TypeScript revert path until the owner
  ends that path (docs/adr/0002).
- **Server version:** production runs Neon PostgreSQL 19 (19.0 on
  2026-11-29, `SELECT version()`). The local servers run 19.0 (§3). Neon
  fixes the major version when it creates a project, so a major upgrade
  needs a new Neon project and a data move (§15 Infrastructure). Keep the
  test server on the same major version. A newer stable major version
  follows the `DOCTRINE.md` P7 infrastructure rule.
- **Connection TLS:** SQLx has the feature `tls-rustls-aws-lc-rs`. It uses
  the aws-lc-rs provider of reqwest, so the binary has one rustls crypto
  provider (`cargo tree -i ring` prints nothing). The production
  `DATABASE_URL` sets `sslmode=verify-full`, so SQLx requires TLS and checks
  the certificate chain and the host name of the Neon endpoint. Neon
  rejects a connection without TLS (`sslmode=disable` fails, checked
  2026-11-15). The service reaches Neon over the public internet. The Neon
  proxy ends the TLS connection, so `pg_stat_ssl` on the server shows
  `ssl = false`. For that reason the `migrate` command logs `database
  connection does not use TLS` on Neon; the log line is a known false
  report, and `sslmode=verify-full` is the TLS control. The local default
  `sslmode=prefer` uses TLS when the server offers it and does not check the
  certificate chain. A failed TLS handshake fails the connection; there is
  no fallback to plain text. `PGSSLMODE` is not set on the service.
- **Endpoint:** the service uses the direct Neon endpoint (host without
  `-pooler`) for `migrate` and `serve`. The SQLx migrator takes a
  session-level advisory lock, and the pool sends `statement_timeout` as a
  startup parameter. The Neon pooler runs PgBouncer in transaction mode, and
  `migrate` through the pooler failed on 2026-11-15. The pool has at most 4
  connections, far below the Neon connection limit.
- **Limits:** pool of 4 connections, acquire timeout 5 s, `statement_timeout`
  15 s.
- **Neon Free plan:** the compute suspends after 5 minutes without queries
  and starts again on the next query, typically in a few hundred
  milliseconds. Neon closes idle connections when the compute suspends;
  SQLx tests each connection before use (`test_before_acquire`, the
  default) and opens a new one. The plan gives 100 CU-hours a month at a
  minimum compute size of 0.25 CU. When the project uses all CU-hours, Neon
  suspends the compute until the next month. The syncs then fail, and
  `/feed.json` shows the last document of the cache; after a restart of the
  service it answers 503 (VISION.md failure behaviour). Storage is limited to 1 GB; above it, Neon
  blocks writes, and syncs fail. The database used 110 MB on 2026-11-15.
- **Poll interval and compute time:** only a sync queries the database.
  `/feed.json` serves the document in memory that the poller renders after
  each sync (§9, docs/adr/0006), so a feed request does not start the
  compute. The default `CRON_SCHEDULE` of five minutes keeps the compute
  active all the time, which is about 180 CU-hours a month. Production
  therefore sets `CRON_SCHEDULE` to `*/30 * * * *` (owner decision
  2026-11-15). New statuses then reach the feed within 30 minutes plus one
  feed reader poll. The estimate is about 35 CU-hours in 30 days: 48 syncs
  a day, about 322 s of active compute for each start, and 0.274 CU on
  average (Neon project counters, 2026-11-15 to 2026-11-17). Before the
  cache, each feed request also started the compute: Feedbin requested the
  feed about 90 times a day, the compute was active 43 % of the time, and
  the projection was 85 to 95 CU-hours a month.
- **Recovery:** the Neon Free plan keeps a history window of 6 hours.
  Inside that window, the owner can restore the branch to an earlier point
  in the Neon Console. There is no backup older than 6 hours. The owner
  accepts the risk of data loss (2026-10-19). After a loss, the next sync
  stores only the newest page of the timeline (40 statuses); older statuses
  are lost.

---

## 6. Approved dependencies

Pinned exact versions are in `Cargo.toml`. Each line has a reason. The lead
approved the set on 2026-10-14 in the Rust port PR.

| Dependency | Version | Why it earns its place |
| --- | --- | --- |
| axum | 0.8.9 | HTTP routing and extraction (profile baseline) |
| tokio | 1.54.1 | Async runtime, timers, signals |
| tower-http | 0.6.11 | `ServeDir`, `CatchPanicLayer`, `SetResponseHeaderLayer`. 0.6, not the profile's 0.7: reqwest already depends on 0.6.11, so the graph has one copy. |
| tower (dev) | 0.5.3 | `ServiceExt::oneshot` in router tests |
| serde / serde_json | 1.0.229 / 1.0.154 | Wire types. `preserve_order` keeps Mastodon key order, so key collisions resolve like masto.js. |
| thiserror | 2.0.21 | Error enums with fixed text |
| jiff / jiff-sqlx | 1.0.3 / 1.0.0 | Time values and their SQLx encoding |
| croner | 5.0.1 | Cron parsing with Jiff types; the `std` feature keeps the `std` build of 4.x; accepts the five-field `*/5 * * * *` and an optional seconds field |
| sqlx | 0.9.1 | PostgreSQL, checked macros, migrations, `#[sqlx::test]`. TLS feature `tls-rustls-aws-lc-rs`, which adds webpki-roots (no build script) (§5). |
| reqwest | 0.13.5 | Mastodon request; rustls, gzip |
| futures-util | 0.3.34 | `catch_unwind` for the poller; already in the graph through Axum |
| tracing / tracing-subscriber | 0.1.44 / 0.3.23 | Structured logs; the formatter is first-party (§8) |

Removed with the TypeScript service: express, helmet, masto, drizzle-orm,
drizzle-kit, pg, node-cron, feed, zod, dotenv, tsx, typescript, prettier.

---

## 7. Stack-specific reject-list additions

The profile list applies. In addition:

- A change of the feed output, the item ids, or the item links without a
  matching golden file change and an owner decision.
- A change of the `raw` key format or the change guard columns without a
  data-compatibility review (docs/adr/0001).
- A migration that the TypeScript revert path cannot run on (docs/adr/0002).
- A log field that is not in `ALLOWED_FIELDS`, added only to see a value.
- A `DATABASE_URL` other than the test server of the run in a test task.

---

## 8. Logging & privacy

- `crates/server/src/observability.rs` writes one JSON object per line to
  standard output (`LOG_FORMAT=json`, the default) or readable text
  (`LOG_FORMAT=text`). Railway keeps the log.
- Only the fields in `ALLOWED_FIELDS` keep their values: `message`,
  `request_id`, `method`, `route`, `status`, `elapsed_ms`, `code`, `stage`,
  `bind`, `received`, `records`, `rejected`, `written`, `version`, and
  `location`. Other fields are dropped, and only their names appear in
  `dropped_fields`. Debug formatting runs only for allowed fields.
- Events of this service are logged at INFO and above; dependencies at WARN.
- One line per request: method, route template (`static` for files),
  status, and time. A request path is not logged.
- The request id is a process-local counter, so its creation cannot fail.
  The poller has no request id.
- The panic hook logs only the source location.
- `Config` debug output redacts `DATABASE_URL` and `MASTODON_ACCESS_TOKEN`.
  A configuration error names the setting, never the value.
- No crash reporter, analytics, or telemetry exporter.

---

## 9. Background & lifecycle

- **Poller:** one Tokio task owned by `lifecycle::serve`. It runs a sync at
  start and then at each `CRON_SCHEDULE` time in UTC. A sync that runs past
  a schedule time skips it, so syncs never overlap. Each sync has a 240 s
  deadline for all its pages and the database work (§2.3). A failure or panic is logged; the next
  schedule time runs.
- **Feed cache:** `FeedCache` (`feed_cache.rs`) holds one rendered feed
  document and its `ETag` in memory. After each sync, also a failed one, the
  poller reads the newest statuses and replaces the document (`refresh`,
  20 s deadline). `/feed.json` serves that document without a database
  query. The poller is the only writer of the table and the service has one
  replica, so the document is equal to the table after each sync. During a
  deployment, the old and the new instance can both sync; the feed of an
  instance can then lag the table until its next sync. A failed refresh is
  logged (`the feed refresh failed`), and the previous document stays.
  While the cache is empty, from the start of the process to the end of the
  first successful refresh, the handler reads the database for each request and does
  not fill the cache. A restart loses the cache; the sync at start fills it
  again.
- **Shutdown:** SIGTERM or SIGINT stops accepting connections and signals the
  poller. Active requests get 10 s. The poller gets 5 s, then it is aborted;
  an interrupted sync rolls back. The pool gets 5 s to close. The runtime
  gets 5 s for blocking tasks. Railway waits 30 s before SIGKILL.
- **Signals:** if a signal handler cannot be installed, the service logs it
  and still stops on the other signal.
- **Durable work:** none. A restart loses nothing: the next sync fetches the
  timeline again.

---

## 10. Time & timezones

- Instants are `jiff::Timestamp`; PostgreSQL `timestamptz`.
- Timeline times are truncated to milliseconds, because the TypeScript
  service stored JavaScript `Date` values. The feed writes `toISOString`
  form: UTC, three fraction digits, `Z`.
- A missing `createdAt` becomes the poll time (the TypeScript rule). An
  invalid `createdAt` or `editedAt` rejects the entry; the TypeScript service
  failed the whole sync in that case.
- The cron schedule is evaluated in UTC. The time zone database is not used.
- Tests pass fixed times (`FixedClock`, explicit `now`).

---

## 11. Design guidelines & UX thresholds

The only page is `public/index.html`, unchanged from the TypeScript service.
It has native HTML semantics and one link. The feed reader is the real user
interface; its contract is §2.1. HTTP tests check the page, the favicon,
their media types, and the Helmet 8 security headers on every response.

---

## 12. Best practices source

- [Axum 0.8](https://docs.rs/axum/0.8.9/), [tower-http 0.6](https://docs.rs/tower-http/0.6.11/), [Tokio shutdown](https://tokio.rs/tokio/topics/shutdown)
- [SQLx 0.9](https://docs.rs/sqlx/0.9.1/) (including `sqlx.toml` type overrides), [jiff-sqlx](https://docs.rs/jiff-sqlx/1.0.0/), [PostgreSQL 19](https://www.postgresql.org/docs/19/)
- Neon: [compute lifecycle](https://neon.com/docs/introduction/compute-lifecycle), [connection pooling](https://neon.com/docs/connect/connection-pooling), [migrate with pg_dump](https://neon.com/docs/import/migrate-from-postgres), [plans](https://neon.com/pricing), [version policy](https://neon.com/docs/postgresql/postgres-version-policy)
- [Jiff](https://docs.rs/jiff/1.0.3/), [croner 5](https://docs.rs/croner/5.0.1/), [reqwest 0.13](https://docs.rs/reqwest/0.13.5/)
- [JSON Feed 1](https://www.jsonfeed.org/version/1/), [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457), [RFC 9110 §13.1.2](https://www.rfc-editor.org/rfc/rfc9110#section-13.1.2)
- [Mastodon timelines API](https://docs.joinmastodon.org/methods/timelines/#home)
- [Railpack Rust](https://railpack.com/languages/rust/), [Railpack config file](https://railpack.com/config/file/), Railway [healthchecks](https://docs.railway.com/deployments/healthchecks), [deployment teardown](https://docs.railway.com/deployments/deployment-teardown), [deployment actions](https://docs.railway.com/deployments/deployment-actions)

---

## 13. Scoped exceptions

| Rule / scope | Reason and consequences | Compensating evidence | Lead / reviewer / approval | Expiry or reassessment |
| --- | --- | --- | --- | --- |
| Profile §15 "dependency-aware readiness": `/health` is liveness only | The start command runs `migrate` first, which needs the database; a deploy with a broken `DATABASE_URL` exits before it serves, so the healthcheck fails and the old deployment stays. A database check in `/health` would make a short database outage restart a healthy service. | `lifecycle::the_migrate_command_fails_without_a_database`; §15 healthcheck setting | Lead; independent reviewer of the port PR | When the service gets a second dependency that a deploy must check |
| Profile §15 build isolation: Railpack gives every Railway service variable, including `MASTODON_ACCESS_TOKEN` and `DATABASE_URL`, to every build command and dependency build script | Railpack 0.40.1 and 0.41.0 have no per-step variable filter (0.41.0 is the Railway default of the builds of 2026-10-18 and 2026-10-19). The release notes of 0.42.0, 0.43.0, and 0.44.0 add no such filter (0.44.0 is the Railway default of the deployment of 2026-11-29); `"secrets": []` limits only cache invalidation. The same applies to the owner's other Railpack services. | Committed `Cargo.lock` with `--locked`; `cargo deny` (sources, bans, advisories); a small dependency set with a reason each (§6); no new recipient of the values | Lead; independent reviewer of the port PR | When a dependency with a build script or proc macro is added or changes, or on a supply-chain advisory |
| Profile §14 format check for all files | Without Node there is no Prettier. Markdown, JSON, SQL, and HTML files have no formatting check. | Review | Owner decision 2026-10-14 (remove Node) | When a Rust-native formatter covers these files |

---

## 14. Applicability and evidence

`DOCTRINE.md` P6 and P9 state the checks of each role: the fast check and
the tests of the changed parts during development (§3), and the full
`mise run verify` once for each version to be merged, integrated with the
current `main`, by the party that P9 names. Missing or failed mandatory
local evidence blocks merge. There is no CI.

| Doctrine / applicability | Required evidence | Environment / gap |
| --- | --- | --- |
| P1, P6: each task | Criteria, failures, assumptions, check mapping in the PR | Lead records; independent review as P9 requires |
| P2–P4: types and dependencies | Clippy, cargo-deny, cargo-shear; dependency reasons (§6); crate boundary | Purity inside the domain crate is review-only |
| P3, P5: feed contract | `parity.rs` against the golden files; `feed.rs` unit tests; `paging.rs` for a gap of more than 40 statuses (the intentional difference of §2.1) | Golden files come from one synthetic timeline with one newer status |
| P5: data meaning | Normalization and key conversion tests; stored `raw` and columns equal to the TypeScript rows (jsonb equality) | JavaScript writes `60.0` as `60`; jsonb treats both as equal |
| P5–P7: storage | `sqlx:check`; migration tests (empty, Drizzle schema, repeat); change guard tests (`xmin`); atomic failure test; TLS tests of the `migrate` command (`prefer`, `require`, `disable`) | A test server of the run: PostgreSQL 19.0 in an Apple container, with TLS and a password (§3); production runs Neon PostgreSQL 19 with `sslmode=verify-full` (§5) |
| P3, P7: security | Gitleaks (history, staged, unstaged tracked files); redaction tests; no-redirect test | `.env.local` and untracked files are not scanned |
| P7: dependency freshness | The §3 freshness check result, deps PR links, and retained pins with reasons, in the PR of each run that P7 requires | mise applies the minimum release age to tools with release dates, including Rust. Crates, PostgreSQL, and Railpack need a manual date check (§15 Dependencies) |
| P7: release | Before merge: Railpack plan, target build, healthcheck setting. After release: §15 checks | A local macOS build is not the Linux artifact |
| P9: material change | Independent review; for a change with a high-class part, the reviewer runs the one full `mise run verify` | Separate reviewer context |

### Check configuration

| Check | Tool | Acceptance condition |
| --- | --- | --- |
| Format | rustfmt | No difference |
| Types / lint | Clippy (`-D warnings`) | No error |
| Dead dependencies | cargo-shear 1.14.1 | No finding |
| Query metadata | `cargo sqlx prepare --workspace --check` | `.sqlx` matches the queries and the migrated schema of a test server |
| Secrets | Gitleaks 8.30.1, `.gitleaks.toml` (adds a Mastodon token rule) | No finding |
| Rust dependencies | cargo-deny 0.22.2, `deny.toml` | Advisories (including unmaintained and unsound), licences, bans, and sources pass |
| Behaviour | nextest 0.9.152, doc tests | All tests pass |

### Golden files

`crates/server/tests/fixtures/golden/README.md` records how the golden files
were produced from the TypeScript service. Regenerate them only from that
commit. A golden change is a feed contract change (§2.1).

### Live checks

`mise run parity` is owner-run, because it uses the owner's token from
`.env.local`. It polls the live timeline once with the TypeScript service of
`d17168d` and once with the Rust service, into one database on a test
server of the run (§3), and compares the two feeds item by item. It prints counts and status
ids only. Items that differ, or a difference in the feed-level fields, fail
the check. New statuses between the two polls are reported as expected.
The HTTP ports of both services are free ports of the run. The change to
container servers (2026-11-15) did not run the live check; its next run is
the first on containers.

---

## 15. Release, recovery, and maintenance

The release is one always-on Railway service (`mastofeed` in project
`calmdonut`, region `europe-west4`, 1 replica) built by Railpack from
`railpack.json`. Each merge to `main` deploys automatically. The database
is the Neon project `mastofeed` (§5).

### Build and start (in the repository)

| Item | Value |
| --- | --- |
| Builder | Railpack in the Railway default version, Rust provider. The version is not pinned (owner decision 2026-10-19). The builds of 2026-10-18 and 2026-10-19 used 0.41.0. The deployment of 2026-10-23 used 0.43.0. The deployment of 2026-11-29 used 0.44.0 (§15 Infrastructure). |
| Toolchain | Rust 1.100.1 from `rust-toolchain.toml` (plan: `idiomatic-version-file`) |
| Build | `SQLX_OFFLINE=true cargo build --release --locked --package mastofeed-server`, then copy the binary to `bin/` |
| Image content | `bin/mastofeed` and `public/` only |
| Start | `./bin/mastofeed migrate && exec ./bin/mastofeed serve`. Railpack 0.40.1 and 0.41.0 set the entrypoint `/bin/bash -c` (`buildkit/convert.go`), so `&&` and `exec` work; after `exec`, the service is PID 1 and receives SIGTERM. |
| Build context | Without `mise.toml` (local tools only) |

`SQLX_OFFLINE=true` is required: Railpack gives the build the service
variable `DATABASE_URL`, and the SQLx macros would otherwise try to connect
to the production database during the build. Railpack 0.40.1 and 0.41.0
cannot read inherited package fields in the binary crate, so
`crates/server/Cargo.toml` repeats them. Check `railpack info --show-plan .` after a change to a
manifest or to `railpack.json`.

`sqlx::migrate!` embeds the migrations at compile time. On stable Rust, a
new migration file alone does not rebuild the crate, so a cached build can
miss the migration. `crates/server/build.rs` prints
`cargo:rerun-if-changed=../../migrations`, as the documentation of
`sqlx::migrate!` recommends (issue #12). The build script reads no
environment variable and no file. Manual check after a change to the build
script:

1. `SQLX_OFFLINE=true cargo build --locked -p mastofeed-server`.
2. Add an empty file to `migrations/`, then run the same command with `-v`.
   The output shows `Dirty mastofeed-server ... the file
   crates/server/../../migrations has changed`.
3. Remove the file. The next build is `Dirty` again; a build after that is
   `Fresh`.

### Service settings (in Railway)

The lead applied the healthcheck and draining settings on 2026-10-14,
before the merge, with owner approval. The TypeScript service
also serves `/health`, so the settings are safe for a revert.

| Setting | Value | Reason |
| --- | --- | --- |
| Healthcheck path | `/health` | Railway switches traffic only after a 2xx answer, so a release that fails at start leaves the old deployment active |
| Healthcheck timeout | 60 s (service setting) | Migrations and start take well under a second |
| Draining time | 30 s (service setting) | The shutdown needs at most about 25 s (§9) |
| Railpack version | Railway default, not pinned | Owner decision 2026-10-19 (§15 Infrastructure) |
| Restart policy | Railway default | |
| Memory limit | 250 MB | Existing setting |
| Custom domain | `mastodon.calmdonut.com` (port 8080) | Existing setting; Railway sets `PORT` |

### Runtime variables (names only)

- Required: `DATABASE_URL`, `MASTODON_BASE_URL`, `MASTODON_ACCESS_TOKEN`,
  `HOME_PAGE_URL`.
- Optional: `CRON_SCHEDULE` (default `*/5 * * * *`), `FEED_LIMIT` (1–1000,
  default 200), `FEED_TITLE`, `FEED_DESCRIPTION`, `LOG_FORMAT`, `PUBLIC_DIR`.
- Platform: `PORT` and `RAILWAY_GIT_COMMIT_SHA` (set by Railway).
- Production values that are not secret: `DATABASE_URL` is the direct Neon
  endpoint (no `-pooler` in the host) of database `neondb` with role
  `neondb_owner` and only the parameter `sslmode=verify-full` (§5).
  `neon connection-string --project-id old-dust-79605310 --database-name
  neondb --role-name neondb_owner` prints the direct URL; replace its query
  with `?sslmode=verify-full`. `CRON_SCHEDULE` is `*/30 * * * *` (§5).
- An invalid value stops the start with exit code 2. The message names the
  setting, never its value.

### Release procedure

1. Before merge: record the SHA of the active deployment as the known-good
   version. Save the public `/feed.json` for the comparison in step 4.
2. Merge. Watch the build log: the Railpack version of the last plan
   evidence (§15 Infrastructure), Rust 1.100.1, the offline build, and a
   passing healthcheck. If the Railpack version is new, compare the plans
   of the old and the new version.
3. Confirm that the active deployment shows the merged commit and that
   `/health` returns that `version`.
4. Run the post-release checks.

### Post-release checks

- `GET https://mastodon.calmdonut.com/health` gives 200 with the merged SHA.
- `GET /feed.json` gives 200 with `application/feed+json; charset=utf-8`
  and an `ETag`; a repeat with `If-None-Match` gives 304.
- A `GET /feed.json` more than 6 minutes after a sync starts no compute:
  `neon operations list --project-id old-dust-79605310` shows no
  `start_compute` at the time of the request (§9 Feed cache).
- The items of the saved feed and the new feed are equal by id, except new
  statuses.
- The log shows `migrations are up to date`, `database connection does not
  use TLS` (the known false report on Neon, §5), `service started`, and
  `timeline sync finished` with `written` near 0 on the first sync. It has
  no token, URL query, or status content.

### Rollback and recovery

- **Owner decision (2026-10-19):** fix a bad release with a new PR: a
  revert PR (`git revert -m 1 <merge commit>` on a branch) or a fix PR, on
  the normal acceptance path. Do not use the Railway rollback after a
  release that ran a migration. The Railway rollback restores the old image
  and variables, but not the database, so the old image would run on a
  schema that it does not know.
- **Code:** a revert of the Rust port (PR #3) removes `railpack.json`, so
  Railpack detects Node again.
- **Data:** a revert to the TypeScript service needs no data change. The
  schema is the same, `raw` uses the same keys, and the Drizzle records are
  intact. Evidence: the PR runs the TypeScript migrator, two TypeScript
  polls, and the TypeScript feed on a database that the Rust service wrote;
  the polls rewrote 0 rows and the feed bytes were equal (docs/adr/0002).
  The extra `_sqlx_migrations` table is harmless to the TypeScript service.
  On PostgreSQL 19, `mise run pg:rehearse 18.7 19.0` repeats this check
  after `pg_upgrade`: the TypeScript migrator, poll, and feed work, and the
  feed bytes are equal to the Rust feed.
- **Database loss:** inside the Neon history window of 6 hours, restore the
  branch in the Neon Console (§5). Otherwise there is no backup. The service
  migrates an empty database at start and stores the newest page of the
  timeline on the next sync. The older statuses are lost.
- **Away from Neon:** the owner removed the Railway service `Postgres
  mastofeed` and its volume on 2026-11-15, so no rollback database exists.
  To leave Neon, create a new PostgreSQL database and set `DATABASE_URL` to
  it. When Neon is available, copy the data first with the data move
  procedure (§15 Infrastructure). Otherwise the service migrates the empty
  database at start, and the next sync stores the newest page of the
  timeline. Then run the post-release checks.

### Infrastructure

| Component | Production | Test and local | How to read the version |
| --- | --- | --- | --- |
| PostgreSQL | Neon project `mastofeed` (`old-dust-79605310`), major version 19, 19.0 on 2026-11-29. Neon applies minor updates. The owner had the previous project `mastofeed` (`muddy-pine-49161976`, PostgreSQL 18) removed on 2026-11-29, after the switch, and the new project took over its name (first created as `mastofeed-19`); no rollback database exists. | `MASTOFEED_PG_IMAGE` in `mise.toml`: `postgres:19.0`, pinned by digest, in Apple containers (`scripts/db.sh`, §3) | Neon: `neon projects get old-dust-79605310` (field `pg_version`); the minor version with `SELECT version()`, which needs the database credential. Local: `mise run db:info`. |
| Local container tool | None | Apple `container` 1.7.1 on 2026-11-29 (shared by all projects of the Mac; not pinned by the repository) | `container --version`; `mise run setup` requires 1.0.0 or later |
| Build platform | Railpack 0.44.0, the Railway default (deployment `d755a3de`, 2026-11-29, the merge of PR #30; deployment metadata: `railpackInfo.railpackVersion` 0.44.0) | The same version through `mise x github:railwayapp/railpack@<version> -- railpack info --show-plan .` | Railway: the `railpackVersion` of the active deployment (`railway status --json` in a linked checkout, or `railway deployment list -p calmdonut -e production -s mastofeed --json`) or the line `Railpack <version>` in its build log |
| Runtime image | `ghcr.io/railwayapp/railpack-runtime:mise-2026.11.12` (the Railpack 0.44.0 plan) | None. A local macOS build is not the Linux artifact (§1). | The Railway build log |
| Rust toolchain | 1.100.1 (`rust-toolchain.toml`, through the Railpack plan) | 1.100.1 (`rust-toolchain.toml`) | `rustc --version`; the Railpack plan |
| Deployment platform | Railway (managed service, no version) | None | Not applicable |

Keep PostgreSQL on the same major version in test and production. The
owner decides a major upgrade (`DOCTRINE.md` P7: downtime). Neon fixes the
major version of a project, so an upgrade is a data move to a new Neon
project. The move of 2026-11-15 from Railway to Neon used the same steps.
Procedure:

1. Rehearse: `mise run pg:rehearse <old tag> <new tag>`
   (`scripts/pg-upgrade-rehearsal.sh`), with tags of the official
   `postgres` image. It fills a cluster of the old version with the
   TypeScript service of the revert path and the Rust service, runs
   `pg_upgrade`, and checks that the data and all feeds stay equal and that
   no poll rewrites a row (Rust `written=0`, unchanged `xmin`). It needs no
   credential. It checks the schema and the revert path on the new version;
   it does not exercise the data move. The servers and `pg_upgrade` run in
   Apple containers: the script copies the old binaries from the old image
   into a container of the new image, so both images must have the same
   Debian release (the script checks it). A pass on 2026-11-15:
   `17.11 18.7`, 33 s with the images and the release build present (19
   min on the first run with the build and the image fetches). A pass on
   2026-11-29: `18.7 19.0`, 71 s.
2. Change the tag and the digest of `MASTOFEED_PG_IMAGE` in `mise.toml` and
   the versions in this file in one PR. Run `mise run verify` on the new
   version.
3. The owner creates a Neon project with the new major version in region
   `aws-eu-central-1`, or lets the lead create it for that upgrade. On
   2026-11-29 the owner let the lead create the project:
   `neon projects create --org-id <org> --name <name> --region-id
   aws-eu-central-1 --pg-version <major> --output json < /dev/null`.
   Without `--org-id`, the command waits for an organisation choice.
   The JSON output contains the connection URI with the password; print
   only the fields that you need.
4. Before the move: save the public `/feed.json`.
5. Copy the data with the client tools of the newer major version of the
   source and the target: the image of `MASTOFEED_PG_IMAGE` after step 2.
   PostgreSQL recommends the newer `pg_dump` for a dump into a newer
   server. Use the direct endpoints, never the pooler. Keep the credentials
   in shell variables; do not print them. Build each URL from `neon
   connection-string` without its query, plus
   `?sslmode=verify-full&sslrootcert=/hostssl/cert.pem`. The `postgres`
   image has no CA store, so `sslrootcert=system` fails; the container
   reads the CA file of macOS. Run each command below in a container that
   inherits the variables and writes the dump to the git-ignored `.tmp/`:
   `mise exec -- sh -c 'container run --rm --env SOURCE_URL --env
   TARGET_URL --volume /private/etc/ssl:/hostssl:ro --volume
   "$PWD/.tmp:/dump" --workdir /dump "$MASTOFEED_PG_IMAGE" sh -c ...'`.
   The move of 2026-11-29 used this form. Before the image change of
   step 2, write the local dev data with `mise run db:dump`: the tasks
   cannot start the dev volume of the old major version.
   - `pg_dump -Fc -O -x --lock-wait-timeout=20s -d "$SOURCE_URL" -f
     mastofeed.dump`. Dump all schemas: the `drizzle` schema is part of the
     TypeScript revert path (docs/adr/0002).
   - `pg_restore -O -x --single-transaction -d "$TARGET_URL"
     mastofeed.dump`. Add `--clean --if-exists` when the target already has
     an earlier copy.
   - Compare `count(*)` and `max(created_at)` of `mastodon_statuses`, and the
     rows of `_sqlx_migrations` and `drizzle.__drizzle_migrations`, in the
     source and the target.
   - Delete the dump file. It contains timeline content.
   On 2026-11-15, the restore of 30 775 statuses (179 MB on Railway, 110 MB
   on Neon) took 6.5 s and reported no error.
   On 2026-11-29, the copy of 32 070 statuses from Neon PostgreSQL 18 to
   19 (a dump of 27 MB) took 107 s for dump, restore, and comparison, and
   reported no error.
6. Set `DATABASE_URL` of the service to the new direct endpoint with
   `?sslmode=verify-full`. Railway redeploys the service. Statuses that the
   service stores between the dump and the switch are not in the target;
   the next sync stores them again.
7. After the switch: the post-release checks of the feed (§15 Post-release
   checks) and the PostgreSQL version of the new project.
8. Merge the PR. Keep the old database until the owner removes it.

The data restoration of a move relies on the old database, which the move
does not change. Inside 6 hours, the Neon history window can also restore
the new branch (§5).

The Railpack version is the Railway default and is never pinned (owner
decision 2026-10-19). The repository has no `build.railpackVersion` and no
mise pin for Railpack. The service must not have a `RAILPACK_VERSION`
variable.
The default can be older than the latest Railpack release: the builds of
2026-10-18 (deployment `8e29e2af`) and 2026-10-19 (deployment `8409bd40`)
used `railpack-frontend` v0.41.0, although Railpack 0.42.0 was released on
2026-10-15. The lead set a
`RAILPACK_VERSION` service variable on 2026-10-14. That variable had no
observed effect: the deployments of 2026-10-14, 2026-10-15, 2026-10-18,
and 2026-10-19 used 0.41.0. The lead did not read the variable list, because it contains
secrets. The variable was removed on 2026-10-19 with owner approval. The
first build after the removal (deployment `b8bd9999`, the merge of PR #14)
used `railpack-v0.41.0`, so the Railway default is 0.41.0.
The deployment of 2026-10-23 (`38d6264b`, the merge of PR #15) used
Railpack 0.43.0, the latest release. The dependency freshness check of
2026-11-15 found that version and compared the plans.
The deployment of 2026-11-29 (`d755a3de`, the merge of PR #30) used
Railpack 0.44.0, the latest release. PR #30 compared the plans.
Treat the Railpack version as a platform update:

- The freshness check reads the version of the active deployment.
- When a release uses a new Railpack version, compare
  `railpack info --show-plan .` of the old and the new version and record
  the difference in the PR. A plan difference other than the image tags
  is a material change for review.
- Railpack 0.43.0 and 0.44.0 differ only in the builder and runtime image
  tags (`mise-2026.10.14` and `mise-2026.11.12`) and the `RAILPACK_VERSION`
  value.
- Railpack 0.41.0 and 0.43.0 differ in the builder and runtime image tags
  (`mise-2026.10.8` and `mise-2026.10.14`), the `RAILPACK_VERSION` value,
  and the text of the warning about the `railpack.json` format.
- Railpack 0.40.1 and 0.41.0 differ only in the builder and runtime image
  tags (`mise-2026.9.15` and `mise-2026.10.8`).

### Dependencies

- **Policy:** `DOCTRINE.md` P7. Run the dependency freshness check (§3).
- **Minimum release age:** 24 hours after publication, for crates, tools,
  Rust, Railpack, and PostgreSQL releases. A security fix can skip the wait.
  - `minimum_release_age = "24h"` in `mise.toml` applies the rule to
    `mise outdated`, `mise latest`, and `mise upgrade` for tools whose
    backend reports release dates, including `rust`. Exact pins install as
    written. For a security fix, pass `--minimum-release-age 0s`. mise does
    not manage `MASTOFEED_PG_IMAGE`; the lead checks the image date by
    hand (§3, step 3).
  - The lead checks the publication date by hand for crates (crates.io;
    stable Cargo has only the unstable `-Z min-publish-age`), for
    PostgreSQL releases (postgresql.org release notes), and for Railpack
    releases (GitHub release date). Railpack follows the Railway default,
    so the rule cannot hold Railpack back.
- **Upgrade together:**
  - `sqlx`, `jiff-sqlx`, and `cargo:sqlx-cli` in `mise.toml`. Keep the
    sqlx-cli options equal to the pin of the owner's other projects
    (`mise.toml` comment).
  - `tower-http` follows the version that `reqwest` uses, so the graph has
    one copy (§6).
  - `MASTOFEED_PG_IMAGE` follows the production major version (§5).
  - A new Rust version changes `rust-toolchain.toml`, `rust-version` in
    `Cargo.toml` and in `crates/server/Cargo.toml`, and §1. Check the
    Railpack plan.
- **Evidence:** the full `mise run verify`, including the parity tests. A
  change of a crate with a build script or proc macro reassesses the build
  isolation exception (§13).

### Maintenance

Review toolchain and dependency upgrades with the same evidence. After a
SQLx, jiff-sqlx, or migration change, run `mise run sqlx:prepare` and commit
`.sqlx`. After a Railpack change, compare the plan again. Keep the TypeScript
revert path (docs/adr/0002). By owner decision 2026-10-19, no work tracks
the end of the revert path.
