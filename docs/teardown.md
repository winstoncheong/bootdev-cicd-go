# Tearing Notely down

Two scopes are documented:

1. **Full teardown (what was executed for this course instance)** — destroy
   the Turso database, delete the GitHub secret and local `.env`, and shut
   down the GCP project. This is the course's own cleanup advice.
2. **Selective teardown** — remove individual resources but keep the GCP
   project (and the repo) for reuse/re-launch via [from-scratch.md](from-scratch.md).

> ⚠️ Destructive operations. Double-check every name/ID before running.
> In particular you often have *other* Turso databases and GCP projects —
> only the `notely-db` / `notely-…` resources below are course resources.

## 0. Inventory first (read-only)

```bash
export PROJECT_ID="notely-517315"     # ← confirm this exact ID
export GITHUB_REPO="winstoncheong/bootdev-cicd-go"
export REGION="us-central1"

gcloud config get-value project
gcloud projects describe "$PROJECT_ID" --format='value(projectId,projectNumber,lifecycleState)'
gcloud run services list --region="$REGION" --project="$PROJECT_ID"
gcloud secrets list --project="$PROJECT_ID"
gcloud artifacts repositories list --project="$PROJECT_ID"
turso db list                              # note every DB; destroy only notely-db
gh secret list -R "$GITHUB_REPO"           # expect DATABASE_URL
```

## 1. Full teardown (executed order)

Order matters for two reasons: (a) the app keeps serving from GCP until the
project goes away, and (b) **do not push to `main` after this** — the CD
workflow's migration step needs the Turso DB + `DATABASE_URL` secret, so
post-teardown pushes to `main` will run red by design. Land any final docs
changes *before* starting steps 3–4.

```bash
# 1) Turso database (other databases in the account are untouched)
turso db destroy notely-db -y
turso db list                               # verify: no notely-db row

# 2) GitHub Actions secret (now worthless: its DB is gone)
gh secret delete DATABASE_URL -R "$GITHUB_REPO"     # answer the prompt if asked
gh secret list -R "$GITHUB_REPO"                    # verify: empty

# 3) Local credential copy
rm -f .env /tmp/notely-db-url.txt
#    (unset DATABASE_URL in any shell where you sourced it; other shells
#     you opened yourself keep their own copy until closed)

# 4) GCP project shutdown — deletes Cloud Run service, Secret Manager
#    secret, Artifact Registry repo/images, Cloud Build buckets/builds,
#    the deployer service account, WIF pool/provider, and IAM grants.
#    GCP keeps shutdown projects recoverable for 30 days.
gcloud projects delete "$PROJECT_ID" --quiet
gcloud projects describe "$PROJECT_ID" \
  --format='value(lifecycleState)'          # expect DELETE_REQUESTED
# Undo within 30 days if ever needed:
# gcloud projects undelete "$PROJECT_ID"

# 5) Stop pointing your default gcloud config at a dying project
gcloud config unset project
gcloud projects list                        # notely project should be gone
curl -s -o /dev/null -w '%{http_code}\n' https://notely-<hash>-uc.a.run.app/  # eventually 404/connection failure
```

Scripted variant for step 2 if your shell has no TTY for gh's prompt
(uses the same GitHub API the CLI wraps):

```bash
gh api -X DELETE "repos/$GITHUB_REPO/actions/secrets/DATABASE_URL"
```

### What full teardown does *not* remove

- This **code repo** (history, branches, workflows). The final `cd.yml` stays
  as the permanent record of the pipeline; it will fail if run again until
  the stack is re-launched (see [from-scratch.md](from-scratch.md)).
- **Locally installed CLIs** (gcloud, turso, goose, gh) and caches. Optional,
  only if you also want them gone (removes the PATH lines they added):
  ```bash
  # Turso + its config/token:
  rm -rf ~/.turso ~/.config/turso ~/.local/bin/turso
  # Google Cloud SDK (user-local install used here):
  rm -rf ~/google-cloud-sdk
  # goose binary (Go bin dir):
  rm -f "$(go env GOPATH)/bin/goose"
  ```
- Your **other** Turso databases and other GCP projects.
- The local `notely` build artifact in the repo root (gitignored binary):
  `rm -f ./notely` if you want it gone.

## 2. Selective teardown (keep the project)

Run in dependency order. All commands take the usual wide flags
(`--project`, `--region`, `--quiet`) to skip prompts.

```bash
# Cloud Run service (also drops its secret reference + runtime SA)
gcloud run services delete notely --region="$REGION" --project="$PROJECT_ID"

# Runtime credential in Secret Manager
gcloud secrets delete notely_db_password --project="$PROJECT_ID"

# Turso + GitHub secret + local .env   (same as full teardown steps 1–3)
turso db destroy notely-db -y
gh secret delete DATABASE_URL -R "$GITHUB_REPO"
rm -f .env

# Artifact Registry repository (images go with it)
gcloud artifacts repositories delete notely-ar-repo \
  --location="$REGION" --project="$PROJECT_ID"

# Workload Identity Federation: provider first, then the pool
gcloud iam workload-identity-pools providers delete my-repo \
  --location="global" --workload-identity-pool="github" --project="$PROJECT_ID"
gcloud iam workload-identity-pools delete github \
  --location="global" --project="$PROJECT_ID"

# Deployer service account (grants die with it; remove the SA's own
# impersonation policy first if delete complains)
gcloud iam service-accounts delete "$SA_EMAIL" --project="$PROJECT_ID"

# Optional: remove the extra grants given to the default Compute SA in
# from-scratch §4, and disable APIs you no longer use:
# gcloud projects remove-iam-policy-binding "$PROJECT_ID" \
#   --member="serviceAccount:$PROJECT_NUMBER-compute@developer.gserviceaccount.com" \
#   --role="roles/<role>"   # repeat per role
# gcloud services disable run.googleapis.com secretmanager.googleapis.com …
```

Cloud Build staging buckets (`<PROJECT_ID>_cloudbuild`) and build history
persist with the project; they cost nothing at rest in practice and vanish
with project deletion. Verify afterwards with the §0 inventory commands —
everything course-related should list empty.
