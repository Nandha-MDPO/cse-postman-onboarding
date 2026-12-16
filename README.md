# Postman API Onboarding — CSE Exercise

End-to-end implementation of the [postman-cs/cse-case-study-exercise](https://github.com/postman-cs/cse-case-study-exercise).

## What this repo does

Automates the onboarding of three financial services APIs into a Postman Enterprise
workspace using GitHub Actions. Each workflow run:

1. Uploads the OpenAPI spec to Postman Spec Hub
2. Generates three collections: Baseline, Smoke, Contract
3. Creates environment configs (prod/uat/qa/dev per service)
4. Provisions a **Postman mock server** so tests run before real backends are reachable
5. Runs smoke and contract suites against the mock and uploads JUnit results

## Repository layout

```
.github/workflows/
  onboard-payment-refund-api.yml     ← primary (Lambda/API Gateway, OAuth2)
  onboard-loan-origination-api.yml   ← adaptation 1 (ECS/ALB, mTLS)
specs/
  payment-refund-api-openapi.yaml
  loan-origination-api-openapi.yaml
  claims-processing-api-openapi.yaml
starter-assets/
  actions/onboard-service/action.yml ← fixed composite action (spec-url bug resolved)
  workflows/onboard-service.yml      ← generic workflow for self-service onboarding
docs/
  adaptation-analysis.md             ← analysis for loan origination + claims processing
```

## Prerequisites

| Secret | Where to get it |
|---|---|
| `POSTMAN_API_KEY` | Postman → Account Settings → API Keys → Generate PMAK |
| `POSTMAN_ACCESS_TOKEN` | `postman login`, then `cat ~/.postman/postmanrc \| jq -r '.login._profiles[].accessToken'` |

Postman Enterprise trial required (free plan lacks Spec Hub and workspace governance).

Add both secrets to the repository under **Settings → Secrets and variables → Actions**.

## Running the demo

Trigger `onboard-payment-refund-api` via **Actions → Run workflow** (no inputs
needed; it uses `workflow_dispatch` defaults and picks up the spec from `main`).

The workflow will:
- Create a Postman workspace named `payment-refund-api`
- Upload the spec and generate three collections
- Spin up a public Postman mock server
- Run smoke and contract tests against that mock
- Commit `.postman/resources.yaml` back to this branch with workspace/collection IDs

Watch the **job summary** tab for the workspace URL and mock URL.

## The baseURL problem — why mocks matter

All three specs use `example.com` placeholder URLs. These simulate the customer's
private internal AWS endpoints which are not reachable from CI.

The `mock-environment-enabled: 'true'` flag on the action creates a real
Postman mock server and a dedicated environment pointing at it. The smoke/contract
collections run against this mock in CI — no VPN, no AWS credentials needed.

When the real backends become accessible from CI (VPN tunnel, IAM role, or public
endpoint), swap `MOCK_ENV_UID` for the `prod` or `staging` environment UID in the
workflow's smoke-test job.

## Known bug in the upstream starter (fixed here)

`starter-assets/actions/onboard-service/action.yml` in the original exercise repo
contains this bug:

```yaml
# Original — WRONG: passes the local file path as the spec URL
spec-url: ${{ inputs.spec-path }}
```

This causes Spec Hub upload to fail (a local path is not a fetchable HTTPS URL).
Fixed in this repo:

```yaml
# Fixed — passes the actual raw HTTPS URL
spec-url: ${{ inputs.spec-url }}
```

## Scaling to 50 services

See [docs/adaptation-analysis.md](docs/adaptation-analysis.md) for the full
per-service adaptation map, the GitLab CI bridging strategy for the claims API,
and the Day 90 handoff pattern that lets the platform team self-serve new APIs
in under 5 minutes without CSE involvement.
