# Adaptation Analysis: Scaling to All Three APIs

This document maps the differences between the three provided services and
explains every configuration change required to run the same onboarding pipeline
against each one. This is the kind of analysis a CSE would produce at the end of
Day 1 and hand off to the platform team by Day 7.

---

## Baseline — Payment Refund API (implemented in full)

| Dimension | Value |
|---|---|
| Infrastructure | AWS Lambda / API Gateway |
| CI/CD | GitHub Actions (this repo) |
| Auth (external) | OAuth2 client-credentials |
| Auth (internal) | JWT Bearer |
| Environments | prod, uat, qa, dev |
| Breaking-change tracking | Yes (`previous-spec` mode) |
| Mock server | Postman public mock |

This is the reference implementation in `.github/workflows/onboard-payment-refund-api.yml`.

---

## Adaptation 1 — Loan Origination API (ECS/ALB, mTLS)

**Infrastructure delta:** ECS + Application Load Balancer instead of Lambda/API Gateway.
From a Postman workflow perspective the change is in the transport layer, not the
Postman assets. All workspace/spec/collection steps are identical.

| What changes | Why | How |
|---|---|---|
| Auth: mTLS | Service-to-service calls require mutual TLS client certificates | Store base64-encoded PEM cert and key as `LENDING_API_TLS_CLIENT_CERT` / `LENDING_API_TLS_CLIENT_KEY` GitHub Secrets. Pass to `ssl-client-cert` / `ssl-client-key` action inputs. The action threads them into the generated CI workflow. |
| Auth: JWT (no OAuth2) | Internal gateway issues JWTs, not OAuth2 tokens | Mint JWT inside the deferred-tests job (`skip-built-in-tests: 'true'`) using the mTLS client cert, then pass as `--env-var bearerToken=...` |
| Environments | 3 instead of 4 (prod/staging/dev, no UAT/QA) | `environments-json: '["prod","staging","dev"]'` |
| `multipart/form-data` | Document upload endpoint (`POST /applications/{id}/documents`) | No special action config needed; Postman generates a correct multipart request from the spec. Validate the generated form-data request body before go-live. |
| Breaking-change baseline | Same | `breaking-change-mode: previous-spec` |

**Effort:** ~30 minutes once TLS secrets are created. No structural pipeline changes.

**Risk:** mTLS certificate rotation. When the cert expires, the pipeline will fail at
the deferred-test stage. Mitigation: set a calendar reminder to rotate 30 days before
the cert expiry date, and store the expiry date as a GitHub variable.

**Workflow:** `.github/workflows/onboard-loan-origination-api.yml` (implemented in this repo).

---

## Adaptation 2 — Claims Processing API (GitLab CI, Mixed Lambda/ECS)

This is the highest-complexity adaptation. The service team uses **GitLab CI** — not
GitHub Actions — and the spec note explicitly calls this out:
> "CI/CD integration patterns differ from the Payments and Lending domains."

### Why this cannot just reuse the GitHub Actions workflow

The `postman-cs/postman-api-onboarding-action` is a GitHub Actions composite action.
It cannot run directly inside a `.gitlab-ci.yml` pipeline.

### Three viable approaches (choose based on customer constraints)

#### Option A — Postman CLI wrapper in GitLab CI (recommended for fast delivery)

Replace the action with direct Postman CLI calls. The action is a convenience
wrapper; everything it does can be replicated with:

```yaml
# .gitlab-ci.yml
onboard-claims-api:
  image: ubuntu:22.04
  variables:
    POSTMAN_API_KEY: $POSTMAN_API_KEY          # GitLab CI/CD variable
    POSTMAN_ACCESS_TOKEN: $POSTMAN_ACCESS_TOKEN
    SPEC_URL: "https://raw.githubusercontent.com/..."
  script:
    - curl -fsSL https://dl-cli.pstmn.io/install/unix.sh | sh
    - postman login --with-api-key "$POSTMAN_API_KEY"
    - postman api create --name "claims-processing-api" --spec-file specs/claims-processing-api-openapi.yaml
    - postman collection run "$SMOKE_UID" -e "$MOCK_ENV_UID" --reporters cli,junit
  artifacts:
    reports:
      junit: results.xml
  only:
    changes:
      - specs/claims-processing-api-openapi.yaml
```

**Trade-off:** More Postman CLI invocations to replicate what the action handles
in one step (workspace creation, spec upload, collection generation, environment
materialisation). Acceptable for one service; becomes maintenance burden at 10+.

#### Option B — GitHub Actions bridge triggered from GitLab CI (recommended for scale)

Keep the full GitHub Actions onboarding pipeline and trigger it via the GitHub
API from GitLab CI when the spec changes:

```yaml
# .gitlab-ci.yml
trigger-postman-onboard:
  script:
    - |
      curl -fsSL -X POST \
        -H "Authorization: Bearer $GITHUB_PAT" \
        -H "Accept: application/vnd.github+json" \
        https://api.github.com/repos/ORG/REPO/actions/workflows/onboard-claims-processing-api.yml/dispatches \
        --data-raw '{"ref":"main","inputs":{}}'
  only:
    changes:
      - specs/claims-processing-api-openapi.yaml
```

**Trade-off:** Requires a GitHub PAT stored as a GitLab CI variable. Adds
~15 seconds of network hop latency. The GitLab CI job completes immediately —
the GitHub Actions run happens asynchronously. Use the GitHub API to poll for
completion if the GitLab pipeline needs the Postman output (workspace ID, etc.).

#### Option C — Spec file mirror + push-based trigger (recommended for org with many GitLab teams)

Set up a scheduled GitHub Actions workflow that mirrors the claims spec from the
GitLab repository. When the mirrored spec changes, the existing onboarding workflow
fires automatically:

```yaml
# .github/workflows/mirror-claims-spec.yml
on:
  schedule:
    - cron: '0 */4 * * *'   # every 4 hours
  workflow_dispatch:

jobs:
  mirror:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Fetch spec from GitLab
        env:
          GITLAB_TOKEN: ${{ secrets.GITLAB_READ_API_TOKEN }}
        run: |
          curl -fsSL \
            -H "PRIVATE-TOKEN: $GITLAB_TOKEN" \
            "https://gitlab.example.com/api/v4/projects/PROJ_ID/repository/files/specs%2Fclaims-processing-api-openapi.yaml/raw" \
            -o specs/claims-processing-api-openapi.yaml
      - name: Commit if changed
        run: |
          git config user.name "Postman Sync"
          git config user.email "support@postman.com"
          git add specs/claims-processing-api-openapi.yaml
          git diff --cached --quiet || git commit -m "chore: sync claims spec from GitLab"
          git push
```

**Trade-off:** Introduces polling lag (spec must change, CI must run, mirror must run,
onboarding must run). Acceptable for discovery-phase governance. Upgrade to Option B
when the team needs faster feedback.

### Auth delta for Claims Processing API

| Auth type | Action input / CLI flag |
|---|---|
| OAuth2 (`claims:read`, `claims:write`, `settlements:process`) | Mint token from `https://auth.example.com/oauth/token` using client_credentials. Pass as `--env-var bearerToken=...` |
| API key (`X-API-Key`) for internal services | Store as GitHub/GitLab secret. Pass as `--env-var apiKey=...` |

### Infrastructure delta

The claims service runs on **mixed Lambda (triage) + ECS (adjudication/settlement)**.
Both are behind the same `claims-api.example.com` hostname so the Postman
collection does not need to change. The difference matters for:

- **Cold-start latency**: Lambda cold starts can cause the first `/claims POST` in a
  smoke run to time out. Increase the Postman request timeout to 30 s or add a
  `/health` warm-up request at the top of the smoke flow.
- **ECS service discovery**: If the ECS service is behind an internal ALB (not
  exposed via API Gateway), the Postman mock server bypasses this for CI and
  manual validation proceeds through the mock. Real ECS runs require the runner
  to be on the same VPC or use an mTLS-authenticated internal endpoint.

---

## Day 90 Handoff Pattern (applicable to all three services)

Once the pipeline is stable for all three APIs, the platform team can self-serve
new services by running the generic `starter-assets/workflows/onboard-service.yml`
workflow with these five inputs:

| Input | Example |
|---|---|
| `project_name` | `fraud-detection-api` |
| `spec_url` | raw GitHub URL to the OpenAPI spec |
| `spec_path` | `specs/fraud-detection-api-openapi.yaml` |
| `domain` | `risk` |
| `environments` | `["prod","staging","dev"]` |

The workflow creates the Postman workspace, uploads the spec, generates
Baseline/Smoke/Contract collections, creates a mock server, and commits
`.postman/resources.yaml` back to the repository. The platform team pushes the
spec; Postman provisions everything else.

Target: **< 5 minutes per new service, zero CSE involvement**.
