# CLI reference — gh, gcloud, turso

The three CLIs used throughout this course, the exact commands we used, and
where to learn more. General rules for all three:

- **Every command documents itself:** `<cli> <command> --help` (gcloud's are
  long and worth reading; gh/turso `--help` is shorter and links out).
- **Machine-readable output:** pipe-friendly flags beat parsing text —
  gcloud `--format='value(x)'` / `--format=json`, gh `--json … --jq …`,
  turso `--format json` where supported.
- **`-R` / `--repo` on gh** pins the target repo explicitly. On a fork this
  matters: without it, gh may resolve to the parent repo.
- Never print secrets to a terminal log: tokens/keys go into files or
  secret stores via variables/pipes, as in [from-scratch.md](from-scratch.md).

## GitHub CLI (`gh`)

Official docs: [cli.github.com/manual](https://cli.github.com/manual/) ·
[gh manual](https://cli.github.com/manual/) ·
per-command pages (linked per row below).

| Command | What it does | Course usage |
|---|---|---|
| `gh auth status` / `gh auth login` | Show / start GitHub authentication | Verified the `winstoncheong` login + `repo`/`workflow` scopes before using `gh` against the API. Docs: [gh_auth_status](https://cli.github.com/manual/gh_auth_status) |
| `gh repo view -R OWNER/REPO` | Repo metadata | Always passed `-R winstoncheong/bootdev-cicd-go` explicitly (fork gotcha above). |
| `gh secret set NAME -R OWNER/REPO` | Create/update an Actions secret | `printf %s "$DATABASE_URL" \| gh secret set DATABASE_URL -R …` (value via stdin, never echoed). Docs: [gh_secret_set](https://cli.github.com/manual/gh_secret_set) |
| `gh secret list -R OWNER/REPO` | List secret **names** | Post-write verification (values are write-only). |
| `gh secret delete NAME -R OWNER/REPO` | Delete a secret | Teardown (see [teardown.md](teardown.md)); falls back to `gh api -X DELETE repos/OWNER/REPO/actions/secrets/NAME` when scripted. Docs: [gh_secret_delete](https://cli.github.com/manual/gh_secret_delete) |
| `gh pr create -R … --base main --head BRANCH --title … --body …` | Open a pull request | Every change landed via PR (`#4` Automate Builds, `#5` Deploy, `#6` Migrations). Docs: [gh_pr_create](https://cli.github.com/manual/gh_pr_create) |
| `gh pr view N -R … --json …` / `gh pr checks N` | PR state / check status | Occasional orchestration issues (GraphQL hiccup) — retry/view JSON. |
| `gh pr merge N -R … --merge` | Merge a PR (merge commit) | Merging to `main` is what triggers the CD workflow. Docs: [gh_pr_merge](https://cli.github.com/manual/gh_pr_merge) |
| `gh run list -R … [--workflow=cd.yml] [--branch B]` | List workflow runs | Finding run IDs before watching. |
| `gh run watch <ID> -R … --exit-status` | Follow a run to completion; exit code = run result | Watched CI (PR) and CD (post-merge) runs end-to-end. Docs: [gh_run_watch](https://cli.github.com/manual/gh_run_watch) |
| `gh run view <ID> --log` | Full logs of a finished run | Grepped Deploy-job logs for `gcloud builds submit`, `gcloud run deploy`, `migrateup.sh` (GitHub masks secret values in logs). |
| `gh api …` | Raw REST/GraphQL escape hatch | Fallback in teardown above; also `--jq` filtering. Start with `gh api --help`. |

## Google Cloud CLI (`gcloud`)

Official docs: [gcloud reference](https://cloud.google.com/sdk/gcloud/reference) ·
[install guide](https://cloud.google.com/sdk/docs/install) ·
[quickstarts](https://cloud.google.com/sdk/docs/quickstarts).
Subcommand help is exhaustive: `gcloud <group> <command> --help`.

### Configuration and projects

| Command | What it does | Course usage |
|---|---|---|
| `gcloud config list` / `set` / `get-value` / `unset` | Default project/account/region config (`~/.config/gcloud/configurations/`) | `config list` (lesson tests), `set project`, `get-value project` → `notely-517315` |
| `gcloud auth list` | Credentialed accounts | Verified `artemisfowl3rd@gmail.com` active |
| `gcloud projects list` / `describe` | Inventory + metadata | Found `notely`, read its `projectNumber` (needed for SA emails/provider IDs) with `--format='value(projectNumber)'` |
| `gcloud projects create PROJECT_ID --name=…` | Create a project | From-scratch launch. Docs: [projects/create](https://cloud.google.com/sdk/gcloud/reference/projects/create) |
| `gcloud projects delete PROJECT_ID` | Shut a project down (30-day recovery window) | Teardown. Docs: [projects/delete](https://cloud.google.com/sdk/gcloud/reference/projects/delete) · undo: `gcloud projects undelete PROJECT_ID` |
| `gcloud services enable a.googleapis.com …` | Enable APIs (required before first use) | cloudbuild, artifactregistry, iam/sts/iamcredentials/cloudresourcemanager, run, secretmanager. Docs: [services/enable](https://cloud.google.com/sdk/gcloud/reference/services/enable) |
| `gcloud services list --enabled` | What's on | Verified AR/Cloud Build/WIF APIs |
| `gcloud billing accounts list` / `billing projects link … --billing-account=…` | Billing setup | Prerequisite check/link when creating a project from scratch |

### Artifact Registry & Cloud Build

| Command | What it does | Course usage |
|---|---|---|
| `gcloud artifacts repositories create notely-ar-repo --repository-format=docker --location=us-central1 --mode=standard-repository --disable-vulnerability-scanning` | Create the Docker repo | Exactly the course parameters. Docs: [repositories/create](https://cloud.google.com/sdk/gcloud/reference/artifacts/repositories/create) |
| `gcloud artifacts repositories list` / `describe …` | Inventory / details | The Artifact Registry lesson test; confirmed encryption/mode/scanning state |
| `gcloud artifacts docker images list REPO --include-tags` / `images describe …:latest` | Images, tags, digests | Verified each push (manual, CI-built, CD-built) |
| `gcloud builds submit --tag us-central1-docker.pkg.dev/PROJECT/REPO/notely:latest .` | Upload source, build the `Dockerfile`, push the image | First manual push, then the CD step. Docs: [builds/submit](https://cloud.google.com/sdk/gcloud/reference/builds/submit) |
| `gcloud builds get-default-service-account` | Which SA runs builds by default | Diagnosed the new-project `storage.objects.get` 403 (Compute SA) |
| `gcloud storage buckets get-iam-policy gs://PROJECT_cloudbuild` | Staging-bucket IAM | Diagnosis aid for that same 403 |

### Identity: service accounts, project IAM, WIF

| Command | What it does | Course usage |
|---|---|---|
| `gcloud iam service-accounts create cloud-run-deployer --display-name="Cloud Run Deployer"` | Create a SA; email is `<id>@<project>.iam.gserviceaccount.com` | The CD identity (via WIF) and later the Cloud Run runtime SA |
| `gcloud iam service-accounts list` | Inventory | Lesson test (`Cloud Run Deployer` row) |
| `gcloud projects add-iam-policy-binding PROJECT --member=serviceAccount:… --role=roles/…` | Grant a project-level role | Deployer: `cloudbuild.builds.editor`, `cloudbuild.builds.builder`, `run.admin`, `iam.serviceAccountUser`, `viewer`; + `secretmanager.secretAccessor` later. Compute SA: builder/objectViewer/AR-writer/logWriter (§4 of from-scratch) |
| `gcloud projects get-iam-policy PROJECT --flatten="bindings[].members" --filter=…` | Read policy, flattened for grepping | Verified every grant (and the pre-existing Cloud Build SA bindings) |
| `gcloud iam workload-identity-pools create github --location=global` | WIF pool grouping external identities | `github` pool / "GitHub Actions Pool" |
| `gcloud iam workload-identity-pools providers create-oidc my-repo … --issuer-uri=https://token.actions.githubusercontent.com --attribute-condition="assertion.repository == 'OWNER/REPO'" …` | GitHub OIDC provider restricted to one repo | The trust anchor for Actions → GCP. Docs: [providers/create-oidc](https://cloud.google.com/sdk/gcloud/reference/iam/workload-identity-pools/providers/create-oidc) |
| `gcloud iam workload-identity-pools describe/list …`, `providers list/describe` | Inventory | Lesson tests; `describe … --format='value(name)'` produced the `workload_identity_provider` string for `cd.yml` |
| `gcloud iam service-accounts add-iam-policy-binding SA --role=roles/iam.workloadIdentityUser --member="principalSet://iam.googleapis.com/<pool>/attribute.repository/<repo>"` | Let that repo's identities impersonate the SA | SA-level policy (resource = the SA itself), distinct from project bindings above |

### Cloud Run & Secret Manager

| Command | What it does | Course usage |
|---|---|---|
| `gcloud run deploy NAME --image=… --region=… --allow-unauthenticated --ingress=all --max-instances=4 [--cpu-throttling] [--port=…] [--service-account=…] [--update-secrets=ENV=secret:latest]` | Create/update a service revision | Test service (`bootdotdev/getting-started`, port 80), Notely service, CD deploy step, secret-wired final deploy. Docs: [run/deploy](https://cloud.google.com/sdk/gcloud/reference/run/deploy) |
| `gcloud run services list/describe --region=…` | Inventory / spec+status | `describe --format='value(status.url)'` and `--format=json` (image, port, `maxScale`, secret env ref, runtime SA) drove all verification |
| `gcloud run services get-iam-policy NAME` | Who may invoke | Confirmed `allUsers` → `roles/run.invoker` (public access) |
| `gcloud run services delete NAME --region=…` | Delete a service | The “Delete the Test” lesson |
| `gcloud secrets create notely_db_password --replication-policy=automatic` + `secrets versions add … --data-file=FILE` | Secret + version from a file | Runtime `DATABASE_URL`, written from a `0600` temp file, deleted after upload. Docs: [versions/add](https://cloud.google.com/sdk/gcloud/reference/secrets/versions/add) |
| `gcloud secrets describe/list` (metadata only) | Inventory without values | Verified secret/version state without printing the payload |
| `gcloud logging read 'resource.type="cloud_run_revision" AND …' --freshness=10m` | Container logs | `Connected to database!` vs `Running without CRUD endpoints` diagnosis |

## Turso CLI (`turso`)

Official docs: [docs.turso.tech/cli](https://docs.turso.tech/cli) ·
[Authentication](https://docs.turso.tech/cli/authentication) ·
[Quickstart](https://docs.turso.tech/quickstart). Install:
`curl -sSfL https://get.tur.so/install.sh | bash` (writes `~/.turso/`).

| Command | What it does | Course usage |
|---|---|---|
| `turso auth signup` / `turso auth login` | Create account / browser login | Login opens the browser; the site redirects to a **localhost callback port** the CLI is listening on, which stores the token (`~/.config/turso`). On WSL/SSH/CI use `--headless` (prints a URL; newer builds accept a pasted token) or a platform API token. Sessions need re-auth after ~a week. Docs: [Authentication](https://docs.turso.tech/cli/authentication) |
| `turso auth whoami` | Logged-in username | `winstoncheong` |
| `turso auth token` / `turso auth api-tokens …` | Show/mint platform API tokens | For scripts/CI set `TURSO_API_TOKEN` instead of interactive login. **Treat output like a password.** |
| `turso db create notely-db` | Create a database (group/region defaults) | Created in `aws-us-east-1` (account default group) |
| `turso db list` | Inventory | The Turso lesson test; also shows your *other* DBs — destroy only `notely-db` |
| `turso db show notely-db` | URL, ID, locations, size | Source of the `libsql://…` URL for `.env` |
| `turso db shell notely-db ["SQL…"]` | Interactive REPL, or one-shot when SQL is passed as an argument | `sqlite_version()`, create/list/drop a test table, `PRAGMA table_info(users/notes)`. Docs: [db/shell](https://docs.turso.tech/cli/db/shell) |
| `turso db tokens create notely-db` | Mint a DB auth token (printed once — capture to a file/var, don't echo) | Appended as `?authToken=…` in `.env` / GitHub secret / Secret Manager |
| `turso db destroy notely-db -y` | Destroy all locations of a database (`-y` confirms) | Teardown. Docs: [db/destroy](https://docs.turso.tech/cli/db/destroy) |
| `turso --version` / `turso update` | Version / self-update | v1.0.34 installed for the course |

### Learning paths

- **gh:** start at the [manual](https://cli.github.com/manual/), then work
  from `gh <command> --help` "learn more" links; `gh extension` ecosystem is
  worth a look once the basics stick.
- **gcloud:** the [reference](https://cloud.google.com/sdk/gcloud/reference)
  is generated from the same help text — pick a group (`run`, `iam`,
  `artifacts`, `secrets`…) and read top-down; `--format=json` + `jq` turns
  any command into a scripting API.
- **Turso:** [Quickstart](https://docs.turso.tech/quickstart) → CLI command
  pages under `/cli/db/…` → then the libSQL/SQLite SQL reference for what
  the server-side driver (`libsql-client-go`, used by goose and the app)
  expects.
