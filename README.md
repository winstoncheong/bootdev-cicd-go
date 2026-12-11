# learn-cicd-starter (Notely)

![CI badge](https://github.com/winstoncheong/bootdev-cicd-go/actions/workflows/ci.yml/badge.svg)
![CD badge](https://github.com/winstoncheong/bootdev-cicd-go/actions/workflows/cd.yml/badge.svg)

Notely is a minimal full-stack notes app built for the
[Boot.dev](https://boot.dev) *Learn CI/CD with GitHub Actions, Docker and Go*
course: a Go server (chi router, embedded HTML/JS frontend) exposing a small
JSON API (`/v1/users`, `/v1/notes`, `/v1/healthz`) with API-key auth and
SQLite-schema storage on Turso (libSQL) via goose migrations.

## Pipeline

- **CI** (`.github/workflows/ci.yml`, on PRs to `main`): unit tests,
  `gofmt` check, `gosec`, `staticcheck`.
- **CD** (`.github/workflows/cd.yml`, on push to `main`): build the binary →
  authenticate to GCP via **Workload Identity Federation** (`id-token: write`;
  no stored GCP keys) → build & push the Docker image to **Artifact
  Registry** → run goose migrations against Turso (`DATABASE_URL` from
  GitHub secrets) → deploy a new **Cloud Run** revision whose runtime
  `DATABASE_URL` comes from **Secret Manager**.

## Documentation

- **[Course summary](docs/course-summary.md)** — chapter-by-chapter outline
  of all 38 Boot.dev lessons (what each teaches and what it builds), mapped
  to the artefacts in this repo.
- **[Launch from scratch](docs/from-scratch.md)** — every command, in order:
  GCP project/APIs, Turso DB + migrations, Artifact Registry + Cloud Build
  permissions, deployer service account + Workload Identity Federation,
  GitHub workflows + secrets, first Cloud Run deploy, Secret Manager wiring,
  and end-to-end verification (including the failures we actually hit).
- **[Tear everything down](docs/teardown.md)** — inventory checks, the exact
  full-teardown sequence (Turso DB → GitHub secret → local `.env` → GCP
  project shutdown), a selective-teardown variant, and post-checks.
- **[CLI reference: gh / gcloud / turso](docs/cli-reference.md)** — cheat
  sheets for the commands used in this course, with links to the official
  documentation for each CLI.

## Local Development

Make sure you're on Go version 1.27+.

Create a `.env` file in the root of the project (gitignored — never commit
it):

```bash
PORT="8080"
# Optional, enables the /v1 CRUD endpoints against Turso:
# DATABASE_URL="libsql://notely-db-<you>.<region>.turso.io?authToken=<token>"
```

Run the server:

```bash
go build -o notely && ./notely
```

Without `DATABASE_URL` this starts the server in non-database mode: it
serves the webpage at `http://localhost:8080` and `/v1/healthz` returns ok,
but user/note routes are not registered. With it set (see
[from-scratch.md](docs/from-scratch.md) §3), the full app runs locally.

Winston's version of Boot.dev's Notely app.
