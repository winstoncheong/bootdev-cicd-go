# Launching Notely from scratch

This is the complete, ordered runbook for recreating the stack built in the
Boot.dev course *Learn CI/CD with GitHub Actions, Docker and Go*:

- Go server (`main.go`) serving an embedded HTML/JS frontend + JSON API
- SQLite schema managed by **goose** migrations, hosted on **Turso** (libSQL)
- Docker image built by **Google Cloud Build**, stored in **Artifact Registry**
- Deployed to **Cloud Run** (`us-central1`)
- GitHub Actions **CI** on PRs (tests, format, gosec, staticcheck) and **CD** on
  push to `main` (build → push image → migrate DB → deploy), authenticating to
  GCP via **Workload Identity Federation** (no long-lived GCP keys)
- Runtime `DATABASE_URL` supplied to Cloud Run from **Secret Manager**

> Shell snippets assume bash/zsh on Linux or macOS. Commands that produce
> secrets print **no secret values** — keep it that way (never commit `.env`,
> paste tokens into chat/docs/screenshots, or echo connection strings).

## 0. Variables used throughout

```bash
export PROJECT_ID="notely-123456"        # globally unique, pick your own
export REGION="us-central1"              # course choice (image + service region)
export GITHUB_REPO="OWNER/REPO"         # e.g. winstoncheong/bootdev-cicd-go
export IMAGE="$REGION-docker.pkg.dev/$PROJECT_ID/notely-ar-repo/notely:latest"

PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')
SA_EMAIL="cloud-run-deployer@$PROJECT_ID.iam.gserviceaccount.com"
PROVIDER_ID="projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/providers/my-repo"
```

(Our course instance: project `notely-517315`, number `1018737589379`.)

## 1. Accounts and CLI tools

Accounts needed: a **GitHub** account (repo + Actions), a **Google** account
with a **billing account** (Cloud Run/Artifact Registry require billing to be
linked, even within free-tier limits), and a **Turso** account.

Install the CLIs (see [cli-reference.md](cli-reference.md) for usage docs):

```bash
# GitHub CLI — install instructions: https://cli.github.com/ (manual: https://cli.github.com/manual/)
#   Arch/Omarchy:  sudo pacman -S github-cli
#   macOS:         brew install gh
#   Debian/Ubuntu: see the official install page linked above
gh auth login            # browser flow; then: gh auth status

# Google Cloud CLI — official user-local install (no sudo):
curl -fL -o /tmp/google-cloud-cli.tar.gz \
  https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-linux-x86_64.tar.gz
tar -xzf /tmp/google-cloud-cli.tar.gz -C ~
~/google-cloud-sdk/install.sh --quiet --usage-reporting=false --path-update=true --bash-completion=true
ln -sf ~/google-cloud-sdk/bin/gcloud ~/.local/bin/gcloud   # optional, instant PATH
# Official alternatives (apt/rpm/Homebrew): https://cloud.google.com/sdk/docs/install

# Turso CLI:
curl -sSfL https://get.tur.so/install.sh | bash
# installer writes ~/.turso/turso and adds ~/.turso to PATH in your rc file;
# open a new shell afterwards. Fallback: ln -sf ~/.turso/turso ~/.local/bin/turso

# goose (migrations) + Go >= 1.27:
go install github.com/pressly/goose/v3/cmd/goose@latest
goose -version           # v3.18.0 or newer (course used v3.30.2)
```

Clone/fork the repo and work from its root for everything below:

```bash
git clone https://github.com/OWNER/REPO.git && cd REPO
```

## 2. GCP project, billing, and APIs

```bash
gcloud auth login
gcloud projects create "$PROJECT_ID" --name=notely   # skip if reusing a project
gcloud config set project "$PROJECT_ID"
gcloud config list                                    # verify project + account

# Link billing if the project has none (check the console or):
gcloud billing accounts list
gcloud billing projects link "$PROJECT_ID" --billing-account=ACCOUNT_ID

# APIs: Cloud Build, Artifact Registry, IAM (SA/WIF), Resource Manager,
# SA Credentials + STS (WIF token exchange), Cloud Run, Secret Manager
gcloud services enable \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  iam.googleapis.com \
  cloudresourcemanager.googleapis.com \
  iamcredentials.googleapis.com \
  sts.googleapis.com \
  run.googleapis.com \
  secretmanager.googleapis.com
gcloud services list --enabled   # confirm
```

Refresh the derived variables from §0 now (`PROJECT_NUMBER` above).

## 3. Turso database and migrations

```bash
turso auth signup   #_OR_ turso auth login    # browser flow, your credentials
turso auth whoami       # prints your username once logged in
turso db create notely-db
turso db list
turso db show notely-db        # copy the URL: line, e.g.
                               # libsql://notely-db-<you>.<region>.turso.io
```

Create `.env` (already gitignored — verify that!) with a fresh DB token.
The token is captured in a variable and written to the file, never printed:

```bash
DB_URL="libsql://notely-db-..."                 # from `turso db show`
TOKEN=$(turso db tokens create notely-db)
printf 'DATABASE_URL=%s?authToken=%s\n' "$DB_URL" "$TOKEN" > .env
unset TOKEN DB_URL
chmod 600 .env
git check-ignore -v .env     # must show a .gitignore rule; stop if it doesn't
```

Apply the goose migrations in `sql/schema/` and verify:

```bash
./scripts/migrateup.sh       # "successfully migrated database to version: 2"
turso db shell notely-db "PRAGMA table_info(users);"
turso db shell notely-db "PRAGMA table_info(notes);"
turso db shell notely-db "SELECT sqlite_version();"   # optional sanity check
```

## 4. Artifact Registry + a manual first image

**Gotcha (new projects):** Cloud Build's default runtime identity on projects
created after ~July 2024 is the *Compute Engine default SA*, which no longer
receives storage/registry roles automatically. Without this grant, the first
`gcloud builds submit` fails with
`…-compute@developer.gserviceaccount.com does not have storage.objects.get…`.
Grant the build roles up front:

```bash
gcloud builds get-default-service-account        # prints the SA email
CSA="$PROJECT_NUMBER-compute@developer.gserviceaccount.com"
for R in roles/cloudbuild.builds.builder roles/storage.objectViewer \
         roles/artifactregistry.writer roles/logging.logWriter; do
  gcloud projects add-iam-policy-binding "$PROJECT_ID" \
    --member="serviceAccount:$CSA" --role="$R" --quiet
done

gcloud artifacts repositories create notely-ar-repo \
  --repository-format=docker --location="$REGION" \
  --mode=standard-repository --disable-vulnerability-scanning
# (no --kms-key ⇒ Google-managed encryption, as in the course)

./scripts/buildprod.sh     # builds ./notely binary (Dockerfile ADDs it)
gcloud builds submit --tag "$IMAGE" .
gcloud artifacts docker images list \
  us-central1-docker.pkg.dev/$PROJECT_ID/notely-ar-repo --include-tags
```

## 5. Deployer service account + Workload Identity Federation

GitHub Actions must impersonate a GCP service account *without* stored keys:
GitHub mints a short-lived OIDC token, GCP verifies it against the provider,
and only tokens from **your** repo may impersonate the deployer SA.

```bash
# Service account (CLI equivalent of the console wizard):
gcloud iam service-accounts create cloud-run-deployer \
  --display-name="Cloud Run Deployer" --project="$PROJECT_ID"

# Project roles: Cloud Build Editor, Cloud Build Service Account ("builder"),
# Cloud Run Admin, Service Account User, Viewer:
for R in roles/cloudbuild.builds.editor roles/cloudbuild.builds.builder \
         roles/run.admin roles/iam.serviceAccountUser roles/viewer; do
  gcloud projects add-iam-policy-binding "$PROJECT_ID" \
    --member="serviceAccount:$SA_EMAIL" --role="$R" --quiet
done

# Pool + GitHub OIDC provider, restricted to this repo's attribute:
gcloud iam workload-identity-pools create "github" \
  --location="global" --display-name="GitHub Actions Pool"

GITHUB_REPO="$(git remote get-url origin | sed -E 's#.*github.com[:/]##; s#\.git$##')"
gcloud iam workload-identity-pools providers create-oidc "my-repo" \
  --location="global" --workload-identity-pool="github" \
  --display-name="My GitHub repo Provider" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository == '${GITHUB_REPO}'" \
  --issuer-uri="https://token.actions.githubusercontent.com"

WORKLOAD_IDENTITY_POOL=$(gcloud iam workload-identity-pools describe "github" \
  --location="global" --format="value(name)")
gcloud iam service-accounts add-iam-policy-binding "$SA_EMAIL" \
  --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/${WORKLOAD_IDENTITY_POOL}/attribute.repository/${GITHUB_REPO}"

gcloud iam workload-identity-pools providers describe "my-repo" \
  --location="global" --workload-identity-pool="github" --format="value(name)"
# → the PROVIDER_ID value used in cd.yml below
```

## 6. GitHub Actions workflows

The starter repo already has `ci.yml` (on PRs to `main`: `go test`,
`go fmt` check, `gosec`, `staticcheck`). The CD workflow (`.github/workflows/cd.yml`)
should end up as:

```yaml
name: cd
on:
  push:
    branches: [main]
jobs:
  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    env:
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
    permissions:
      contents: read
      id-token: write          # required to mint the GitHub OIDC token
    steps:
      - name: Check out code
        uses: actions/checkout@v6
      - name: Set up Go
        uses: actions/setup-go@v6
        with:
          go-version: "1.27.1"
      - name: Install goose
        run: go install github.com/pressly/goose/v3/cmd/goose@latest
      - name: Build
        run: ./scripts/buildprod.sh
      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github/providers/my-repo
          service_account: cloud-run-deployer@<PROJECT_ID>.iam.gserviceaccount.com
      - name: Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v3
        with:
          project_id: <PROJECT_ID>
      - name: Build and push Docker image
        run: gcloud builds submit --tag us-central1-docker.pkg.dev/<PROJECT_ID>/notely-ar-repo/notely:latest .
      - name: Run database migrations
        run: ./scripts/migrateup.sh
      - name: Deploy to Cloud Run
        run: gcloud run deploy notely --image us-central1-docker.pkg.dev/<PROJECT_ID>/notely-ar-repo/notely:latest --region us-central1 --allow-unauthenticated --project <PROJECT_ID> --max-instances=4
```

Notes: `id-token: write` is what lets GitHub issue the OIDC token WIF needs;
migrations run *after* a successful image build and *before* deploy, and are
idempotent (`goose up` on an up-to-date DB is a no-op success). The
`DATABASE_URL` env at job level feeds `migrateup.sh` (the script sources
`.env` only if present — CI has no `.env` file).

Store the DB connection string as a repo secret (piped from `.env`, never
typed into a browser/chat/screenshot):

```bash
set -a; source .env; set +a
printf %s "$DATABASE_URL" | gh secret set DATABASE_URL -R "$GITHUB_REPO"
gh secret list -R "$GITHUB_REPO"        # names only — expect DATABASE_URL
```

Develop on branches, land via PR (this is also what triggers CI):

```bash
git checkout -b my-change
# ...edit code...
git diff            # credential-leak scan before committing — must be clean
git add -A && git commit -m "…"
git push -u origin my-change
gh pr create -R "$GITHUB_REPO" --base main --head my-change --title "…" --body "…"
gh run list -R "$GITHUB_REPO" --limit=3        # find the CI run id
gh run watch <CI_RUN_ID> -R "$GITHUB_REPO" --exit-status
gh pr merge <PR_NUMBER> -R "$GITHUB_REPO" --merge
gh run list -R "$GITHUB_REPO" --workflow=cd.yml --limit=3   # CD run id
gh run watch <CD_RUN_ID> -R "$GITHUB_REPO" --exit-status
```

## 7. Cloud Run service (first manual deploy)

```bash
gcloud run deploy notely \
  --image="$IMAGE" \
  --region="$REGION" \
  --allow-unauthenticated \
  --ingress=all \
  --max-instances=4 \
  --cpu-throttling        # console name: "Request-based" billing

gcloud run services describe notely --region="$REGION" \
  --format='value(status.url)'
```

Port: leave the default **8080**. Cloud Run injects `PORT=8080`, and Notely
*requires* `PORT` (`log.Fatal` if unset). (Only the throwaway sample service
in the course used port 80.) The app runs **without CRUD** until §8:
`GET /` and `GET /v1/healthz` work; user/note routes return 404, and logs say
`Running without CRUD endpoints`.

## 8. Runtime DB credential via Secret Manager

Store the same connection string in Secret Manager and reference it from the
service. Grant access **before** deploying (see the failure note below):

```bash
set -a; source .env; set +a
umask 077; printf %s "$DATABASE_URL" > /tmp/notely-db-url.txt; unset DATABASE_URL
gcloud secrets create notely_db_password \
  --project="$PROJECT_ID" --replication-policy=automatic
gcloud secrets versions add notely_db_password \
  --project="$PROJECT_ID" --data-file=/tmp/notely-db-url.txt
rm -f /tmp/notely-db-url.txt

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:$SA_EMAIL" \
  --role="roles/secretmanager.secretAccessor" --quiet

gcloud run deploy notely \
  --image="$IMAGE" --region="$REGION" \
  --update-secrets=DATABASE_URL=notely_db_password:latest \
  --service-account="$SA_EMAIL" \
  --allow-unauthenticated --max-instances=4
```

> Course-order note: if you deploy the secret reference *before* granting
> the role / switching the runtime SA, you get the (intentional) error
> `Permission denied on secret … for Revision service account
> …-compute@developer.gserviceaccount.com`. The failed revision (`…-00004-…`
> in our run) never takes traffic; fixing IAM + runtime SA and redeploying
> is the lesson's sequence. The order above reaches the same end state
> without the dead revision.

## 9. Verify end to end

```bash
URL=$(gcloud run services describe notely --region="$REGION" \
        --format='value(status.url)')
curl -s -o /dev/null -w '%{http_code}\n' "$URL/"            # 200
curl -s "$URL/v1/healthz"                                  # {"status":"ok"}
gcloud logging read \
  'resource.type="cloud_run_revision" AND resource.labels.service_name="notely"' \
  --freshness=10m --limit=15 --format='value(textPayload)' # …Connected to database!

# Create a user — expect 201. WARNING: the response contains the new user's
# api_key. Treat it like a password: don't paste it anywhere.
curl -s -X POST "$URL/v1/users" -H 'Content-Type: application/json' \
  -d '{"name":"John Doe"}' -w '\nHTTP:%{http_code}\n'
```

Then prove CD: make a trivial change on a branch (e.g. homepage heading),
PR → CI green → merge → watch CD (build → migrate → deploy). The ready
revision name increments (`notely-0000N-…`) and the change appears at `$URL`.
Subsequent CD deploys reuse the service's stored spec, so the secret
reference and runtime SA persist.

## Troubleshooting (symptoms actually hit in the course)

| Symptom | Cause / fix |
|---|---|
| `gcloud builds submit` → `…-compute@… does not have storage.objects.get` | New-project default SA lacks build roles → §4 grants. |
| `Artifact Registry API has not been used / not enabled` right after enabling | Propagation lag — wait ~1 min and retry. |
| `POST /v1/users` → 404, page ok | No `DATABASE_URL` at runtime → §8 (or local non-DB mode). Check logs for `Running without CRUD endpoints`. |
| Deploy → `Permission denied on secret … for Revision service account …` | Runtime SA lacks `secretmanager.secretAccessor` → §8 grant + `--service-account`. |
| Goose in CI: `no migrations to run. current version: 2` | **Normal success** — DB already migrated; proves the secret works. |
| `turso auth login --headless` exits after printing a URL | Headless expects a pasted token via a TTY; on a machine with a browser use plain `turso auth login` (localhost callback). |
