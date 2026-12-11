# Course summary — Learn CI/CD with GitHub Actions, Docker and Go

A chapter-by-chapter summary of the Boot.dev course
[*Learn CI/CD with GitHub Actions, Docker and Go*](https://www.boot.dev/courses/learn-ci-cd-github-docker-golang)
(8 chapters, 38 lessons, expert, ~20 hours), as completed in this repo
(`winstoncheong/bootdev-cicd-go`, the fork of `bootdotdev/learn-cicd-starter`
that the course starts from).

Boot.dev publishes the syllabus — chapter titles, a one-line description per
chapter, and lesson counts — but no single summary document. This file fills
that gap: a short paraphrase of every lesson, taken from the lesson readmes
(public Boot.dev API, checked 2026-12-11; course `lastUpdated` 2026-12-10,
`lastMajorUpdateAt` 2025-07-02). It summarises *what each lesson teaches and
what it has you build*; for the runnable end-to-end version see
[from-scratch.md](from-scratch.md), for teardown see
[teardown.md](teardown.md), and for the CLI cheat sheet see
[cli-reference.md](cli-reference.md).

## What you build

The starter app is **Notely**, a small Go notes app (chi router, embedded
HTML/JS frontend, JSON API under `/v1/...`). By the end of the course it has:

- a **CI** pipeline (`.github/workflows/ci.yml`, on PRs to `main`) running
  unit tests (+ coverage printout), a `gofmt` check, `staticcheck` linting,
  and `gosec` security checks;
- a **CD** pipeline (`.github/workflows/cd.yml`, on push to `main`) that
  builds a Linux binary (`scripts/buildprod.sh`), builds/pushes a Docker
  image to GCP Artifact Registry authenticated via Workload Identity
  Federation (no stored GCP keys), runs goose migrations against Turso, and
  deploys a new Cloud Run revision whose `DATABASE_URL` comes from Secret
  Manager;
- a **managed Turso** (libSQL/SQLite) database holding users/notes.

## Chapter map

| # | Chapter | Lessons | One-line syllabus description |
|---|---|---|---|
| 1 | Continuous Integration | 7 | Learn the basics of CI with GitHub Actions |
| 2 | Tests | 4 | Learn how to write and run tests both locally and with GitHub Actions |
| 3 | Formatting | 3 | Learn how to run automated code format checks in the cloud |
| 4 | Linting | 3 | Learn how to run automated code linting checks and learn about the difference between linting and formatting |
| 5 | Security | 4 | Learn about automatic security checks and how to set them up in a Go project |
| 6 | Build | 7 | Learn how to build a Go project in the cloud and Dockerize it in GitHub Actions |
| 7 | Deploy | 5 | Learn how to deploy a Go project to the public internet using GCP and Cloud Run |
| 8 | Database | 5 | Learn how to connect your public Go service to a managed Turso database. Run migrations in continuous delivery pipelines |

---

## 1. Continuous Integration (7 lessons)

Sets up the fork-and-branch workflow and gets a first, deliberately trivial
GitHub Actions workflow running on a pull request, then explains what every
line of that YAML means.

- **Welcome to 'Learn CI/CD'** — Framing: automate building, testing and
  deploying, and ship a production web app using modern best practices.
  Notes that Windows users should use WSL 2. Assignment: fork
  `bootdotdev/learn-cicd-starter` into your own GitHub account and submit the
  fork URL — every later lesson works in that fork.
- **Run Notely** — Clone *your fork* (not Boot.dev's repo — that causes
  errors), read its README, run the app locally and open it in a browser.
  This repo is used for the rest of the course.
- **Branches** — Why pushing straight to `main` breaks down in a team
  (colliding changes, no review, parallel features) and how a branch — an
  isolatable copy of the codebase that `main` can merge later — solves it;
  `main` should always reflect deployable production state. Assignment:
  create branch `addtests` (`git switch -c addtests`) and push it upstream.
- **Pull Requests** — A PR proposes merging a branch into `main` so changes
  can be reviewed (and, later, CI-checked) before landing. Assignment: make
  a token README change on `addtests` ("\<your name\>'s version of Boot.dev's
  Notely app"), push, and open a PR against `main` — and leave it open,
  because the next lessons push to it.
- **Continuous Integration** — CI defined: regularly push to a central repo
  and have automated builds/tests (unit, integration, style, lint, security)
  run; any failure marks the build broken and notifies the developer. Exit
  code `0` = pass, non-zero = fail is the convention everything builds on.
  Assignment: create `.github/workflows/ci.yml` triggered on PRs to `main`
  with a `Tests` job (`actions/checkout`, `actions/setup-go`, then a forced
  `(exit 1)` step) and confirm the PR check goes red — proving the harness
  actually reports failure.
- **Breakdown of GitHub Actions** — The vocabulary: a *workflow* runs on an
  *event*; a workflow contains *jobs*, each a set of *steps* on one runner
  (VM); steps run commands or reusable *actions*. Assignment: replace the
  forced failure with `go version` and watch the same PR go green (pushing to
  the PR branch re-runs the workflow).
- **GitHub Actions** — Line-by-line anatomy of `ci.yml`: `name`, the `on:`
  trigger, `jobs`/`runs-on: ubuntu-latest`, and `uses:` (pre-built actions
  like `actions/checkout@v6` and `actions/setup-go@v6`, with `with:` inputs)
  vs `run:` (arbitrary shell commands). Mostly a reference lesson — the file
  you have by now is the object being dissected.

## 2. Tests (4 lessons)

Gives Notely its first real unit tests, runs them in CI the same way as
locally, proves CI catches failures, and surfaces results via coverage
output and a README badge.

- **Running Tests** — A good pipeline includes unit/integration tests,
  styling, linting and security checks, and fails the build if any fail.
  Assignment: write the repo's first unit tests — table-style tests for
  `GetAPIKey` in a new `internal/auth/get_api_key_test.go` — and run them
  locally with `go test ./...` (`./...` = this dir and all subdirs).
- **Tests on CI** — Replace the placeholder `go version` step with
  `go test ./...` in the workflow, *exactly* as run locally. The point of
  the lesson is negative testing: deliberately break the code, push, and
  watch CI fail (companies routinely think CI checks things it doesn't),
  then fix and watch it pass again.
- **Code Coverage** — Coverage = covered lines / total lines × 100, and why
  it's controversial: 100% coverage can still have bugs and 0% can be
  bug-free; some code (e.g. DB access) is better covered by integration
  tests than mocks; as a junior, know the metric and follow your team's
  policy. Assignment is deliberately light: add `-cover` to the CI test
  command so coverage prints in the Actions logs — CI does *not* gate on a
  threshold.
- **README Badge for Tests** — GitHub generates a dynamic workflow-status
  badge (`…/actions/workflows/<file>/badge.svg`); adding it as a Markdown
  image at the top of `README.md` shows green/red without opening the
  Actions tab. Assignment: add the badge, push, merge the PR, and check the
  badge renders on `main`.

## 3. Formatting (3 lessons)

Adds an automated `gofmt` gate, including the shell trick needed because
`go fmt` itself never fails.

- **Formatting** — Formatting (whitespace, indentation, line breaks) is about
  appearance and ending style bikeshedding; `go fmt` is built into the Go
  toolchain. Assignment: deliberately un-format a function in Notely, then
  run `go fmt ./...` and watch it rewrite the file (save without your
  editor's auto-format fighting you).
- **Check Formatting** — `go fmt` always exits `0`, so a check must test its
  *output*: `test -z $(go fmt ./...)` passes only if no file needed fixing
  (`test -z` = "is empty"; `$()` = command substitution). Assignment: break
  formatting, run the check, confirm `$?` is `1` (and that it fixed the
  file), run again, confirm `0`.
- **Formatting CI** — Add the format check to `ci.yml` as its own parallel
  `Style` **job** rather than a step in `Tests`: independent checks should
  run concurrently, at the cost of duplicating checkout/setup-Go in the new
  job (jobs share nothing). Assignment: open a fresh PR (CI only triggers on
  PRs to `main`) and verify both jobs pass.

## 4. Linting (3 lessons)

Formatting checks how code *looks*; linting statically analyses it for
functional problems. Adds `staticcheck` locally, then to CI.

- **Linting** — Introduces `staticcheck` (sane defaults, effectively the
  successor to `golint`): install with `go install …/staticcheck@latest`
  (or Homebrew), run `staticcheck ./...`, and prove it works by adding an
  unused function and getting a `U1000` unused error. (Also covers the
  classic `command not found` → `GOPATH/bin` not on `PATH` fix.)
- **CI Linting** — Runners don't come with `staticcheck`, so CI must install
  it first (`go install` step) before running it; the official Staticcheck
  GitHub Action is the alternative. Assignment: add install + `staticcheck`
  steps to the existing `Style` job after the `gofmt` check, push the
  broken `unused` function to watch CI fail, remove it, and watch it pass.
- **Linting Review** — A tour of representative `staticcheck` checks:
  `U1000` unused code; `SA5009` invalid `Printf` format calls; `SA9001`
  `defer` inside a range loop (defers may not run when you expect);
  `S1001` hand-written copy loops that should be `copy(dst, src)`. Points at
  the full check list for reference.

## 5. Security (4 lessons)

Adds static security scanning with `gosec`: run it locally, wire it into CI
where it (correctly) fails, then fix the findings in the app code.

- **Security Checks** — CI can also run static security analysis to find
  vulnerabilities before merge; the course uses the popular open-source
  `gosec`. Assignment: install it (`go install …/gosec/v2/cmd/gosec@latest`)
  and run `gosec ./...` locally — expect findings (unhandled errors) and
  explicitly *don't* fix them yet.
- **CI Security** — Like `staticcheck`, `gosec` isn't on the runner by
  default, so CI installs it first. Because security isn't a style concern,
  the steps go in the `Tests` job after `go test`. Assignment: add
  install + check steps and push — the first run *should* fail on the known
  findings from the previous lesson.
- **Fix Security Issues** — Now fix the actual code so `gosec` passes
  without breaking functionality (the intended way in: read each finding in
  the failed run's `gosec` step logs). One behavioural note: a missing
  `.env` should warn and continue, not crash, so the app still starts
  cleanly in environments without one. Push and confirm CI goes green.
- **Security Review** — Perspective lesson: passing tests, linters and
  security scans only eliminates the most obvious ~80% of bugs, style
  problems and vulnerabilities. Green CI ≠ good code — you still have to
  write good, secure code and think.

## 6. Build (7 lessons)

Pivots from CI to CD: Dockerize Notely, stand up a GCP project, and make
GitHub Actions build and push the image to Artifact Registry — authenticated
with Workload Identity Federation instead of stored keys.

- **Docker** — Prerequisite check (`docker --version` ≥ 20.10.21; take
  Boot.dev's Docker course first if needed), since Docker is how Notely
  reaches Cloud Run. Assignment: build a Linux binary with
  `./scripts/buildprod.sh`, `docker build` it locally, `docker run` it on
  port 8080 and open `http://localhost:8080`. Covers the macOS `GOOS`/
  `GOARCH`/`--platform linux/arm64` exec-format gotcha, and warns that user
  creation won't work yet — there's no database.
- **Continuous Deployment** — CD defined: automatically deploy to production
  after build+test succeed. Assignment: create a second workflow,
  `.github/workflows/cd.yml`, triggered on *push* to `main` (i.e. when a PR
  merges — contrast CI, which triggers when a PR opens), with one `Deploy`
  job that checks out, sets up Go and runs `scripts/buildprod.sh`; verify by
  merging the PR.
- **Google Cloud Platform** — Why GCP (one of AWS/Azure/GCP): everything in
  the course fits the free tier (but signup needs a card, so mind the
  limits), and grouping all resources in one project makes cleanup a single
  delete at the end. Assignment: create a GCP account, a project named
  `notely`, and a linked billing account.
- **Google Cloud SDK** — For automation you need the `gcloud` CLI, since the
  console can't run inside GitHub Actions. Assignment: install it, run
  `gcloud init` (WSL: `--console-only`), sign in with the project account,
  select the `notely` project, and verify with `gcloud config list`.
- **Google Artifact Registry** — Private, GCP-hosted Docker registry (the
  Docker Hub analogue). Assignment: enable the Cloud Build and Artifact
  Registry APIs, grant the Cloud Build service account its role, create a
  Docker repository `notely-ar-repo` in `us-central1` (Standard mode,
  Google-managed encryption, skip paid vulnerability scanning), then build
  and push the first image with
  `gcloud builds submit --tag us-central1-docker.pkg.dev/<PROJECT>/notely-ar-repo/notely:latest .`
- **Workload Identity Federation** — The security centrepiece for CD:
  `gcloud` on your laptop uses *your* identity, but Actions needs one too.
  WIF uses GitHub's short-lived OIDC token instead of long-lived secrets
  that must be stored and rotated: GitHub mints a signed token describing
  the workflow/repo/branch, `google-github-actions/auth` presents it, and
  GCP returns short-lived service-account credentials *if* the token's
  repo matches your policy. Assignment: create a "Cloud Run Deployer"
  service account (Cloud Build Editor, Cloud Build Service Account,
  Cloud Run Admin, Service Account User, Viewer), enable the IAM / Resource
  Manager / IAM Credentials / STS APIs, then create a workload identity
  pool (`github`) and an OIDC provider (`my-repo`) whose attribute condition
  only accepts tokens from *your* repo, and finally allow that repo's
  identities to impersonate the service account
  (`roles/iam.workloadIdentityUser` on a `principalSet` matching the repo).
- **Automate Builds** — Wire WIF into `cd.yml` so every push to `main`
  builds and pushes the image without a human: add the `setup-gcloud`/
  `auth` steps with `workload_identity_provider` (the provider's full ID)
  and `service_account` (the deployer's email), plus the workflow
  `permissions` the OIDC flow needs (`id-token: write`), then a
  `gcloud builds submit` step mirroring the manual push. Verify end-to-end
  via a merged PR.

## 7. Deploy (5 lessons)

First deploy a throwaway sample service to learn Cloud Run, delete it, then
deploy Notely itself — manually once, then automatically from CD.

- **Google Cloud Run** — Cloud Run is a serverless container host: hand it a
  Docker image and it handles load balancing, DNS, HTTPS and autoscaling;
  a *Service* (responds to web requests — what Notely is) vs a *Job* (runs
  to completion). Assignment: deploy a test service from the sample
  `bootdotdev/getting-started` image (public access, `us-central1`, max 4
  instances, port 80) and open its URL.
- **Cloud Run Review** — Reflection: the console-click deploy hides the
  load balancing/DNS/autoscaling/HTTPS a 2000s sysadmin did by hand, and
  real companies' pipelines vary wildly (separate Jenkins/Rundeck-style
  CI/CD vs one bundled job) while the principle stays "on PR: test +
  static analysis; on merge: build + deploy". Defines a *good* pipeline:
  deterministic builds, fast builds, portable (prefer plain bash scripts
  you can run locally), fully automated (no manual migrations or button
  clicks).
- **Delete the Test** — Hygiene lesson in one paragraph: unused cloud
  resources are expensive, confusing and a security risk, so delete the
  sample test service immediately.
- **Cloud Run Custom** — Deploy the real thing: create a `notely` service
  from your Artifact Registry image (public access, request-based
  billing, autoscaling capped at 4 instances, ingress "All",
  `us-central1`) and open its public URL.
- **Cloud Run Updates** — Automate that last step: add a `Deploy to Cloud
  Run` step (`gcloud run deploy … --allow-unauthenticated
  --max-instances=4 …`) to the CD job so every push to `main` ships a new
  revision. Assignment includes an end-to-end proof: tweak the homepage
  heading in `static/index.html`, push, and watch CD roll out the change.

## 8. Database (5 lessons)

Give the deployed app persistent state: a Turso database, goose schema
migrations run automatically in CD, and the connection string delivered to
Cloud Run via Secret Manager.

- **Turso** — Turso hosts serverless SQLite-compatible (libSQL) databases
  with a generous free tier. Assignment: create an account and `notely-db`,
  install/login to the Turso CLI, and poke the DB from its SQL shell
  (create/show/drop a toy `test` table) — the manual-debugging tool you'll
  use throughout, while the server talks to it programmatically.
- **Migrations** — Notely manages schema with `goose` (≥ v3.18). Assignment:
  get a Turso auth token, put the full connection string
  (`libsql://notely-db-<you>.<region>.turso.io?authToken=…`) in a
  gitignored `.env` as `DATABASE_URL`, run `./scripts/migrateup.sh`, and
  verify the `users`/`notes` tables exist with `PRAGMA table_info(...)`.
- **Migrate Automatically** — Run migrations as part of CD (teams differ:
  manual, in-deploy, or with downward migrations for rollback; the course
  upgrades to latest on every deploy). Trade-off to understand: a
  backward-incompatible migration (e.g. dropping a table) breaks the
  *currently running* version until the new code lands, so drop old schema
  only in the deploy *after* code stops using it. Assignment: store
  `DATABASE_URL` as a GitHub Actions secret (unquoted — quotes break it),
  expose it as the `cd.yml` job env, install `goose` in the runner, and run
  `migrateup.sh` after the Docker build but before the Cloud Run deploy
  (so a failed build never migrates, and the new schema is live before the
  new code). Also: `git diff` before committing to catch leaked credentials.
- **Using the DB** — Point the running service at Turso: store the
  connection string as a GCP Secret Manager secret, reference it as the
  `DATABASE_URL` env var in a new Cloud Run revision, and *expect the first
  deploy to fail* — then fix the two missing grants (Secret Manager
  Secret Accessor role for the deployer service account, and running the
  service as that service account) and redeploy. Done when creating users
  and notes works and persists across refreshes.
- **CI/CD Review** — Final recap + cleanup: CI gates PRs on tests,
  formatting, linting and security; CD on merge builds the binary and
  image, pushes to Artifact Registry, migrates Turso, and deploys a new
  Cloud Run revision. Cleanup is the two deletes (shut down the GCP
  `notely` project; `turso db destroy notely-db`) — see
  [teardown.md](teardown.md) for the careful version. Closing caveats:
  GCP has AWS/Azure peers, Cloud Run hides DNS/SSL/load-balancing/scaling
  work that's still worth learning, Turso is one of many DB hosts, and
  essentially every tool in the course has viable alternatives — you need
  *some* of them, not all of them.

---

## Where each chapter lands in this repo

| Chapter(s) | Artefact in this repo |
|---|---|
| 1–2 | `.github/workflows/ci.yml` (`tests` job), `internal/auth/*_test.go`, README CI badge |
| 3–5 | `ci.yml` (`style` job: `gofmt` check + `staticcheck`; `gosec` in `tests` job) |
| 6 | `scripts/buildprod.sh`, `Dockerfile`, `.github/workflows/cd.yml` (build + `gcloud builds submit` via WIF) |
| 7 | `cd.yml` "Deploy to Cloud Run" step (`gcloud run deploy`), Cloud Run service `notely` |
| 8 | `sql/schema/*` (goose migrations), `scripts/migrateup.sh`, `DATABASE_URL` GitHub secret + Secret Manager wiring in `cd.yml` |

See [from-scratch.md](from-scratch.md) to recreate the whole stack from
zero, and [cli-reference.md](cli-reference.md) for the `gh` / `gcloud` /
`turso` commands used throughout.
