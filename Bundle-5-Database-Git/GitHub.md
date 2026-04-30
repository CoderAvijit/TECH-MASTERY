# GitHub

---

## 1. Pull Requests & Code Review

### 📖 Definition
A Pull Request (PR) is a GitHub mechanism for proposing changes — it shows a diff, enables discussion, runs CI checks, and provides a formal review/approval workflow before code is merged into a protected branch.

### 💡 Why it exists
Direct commits to main bypass review, break the build, and introduce bugs that reach production. PRs enforce peer review, automated testing, and audit trails before any change lands in the shared codebase.

### 🌍 Real-world analogy
A PR is a legal contract amendment process: the author proposes changes with explanation, reviewers scrutinize and request adjustments, approvers sign off, then it's formally merged into the official document.

### 🔍 Deep explanation
**PR lifecycle:**
1. Branch created from `main`
2. Commits pushed to feature branch
3. PR opened with title, description, reviewers, labels, milestone
4. CI/CD checks run automatically (GitHub Actions)
5. Reviewers leave comments, request changes, or approve
6. Author addresses feedback with new commits
7. Required approvals obtained, checks pass
8. Merged via squash/merge/rebase
9. Branch automatically deleted

**Branch protection rules:**
- Require pull request before merging
- Require N approving reviews
- Require status checks to pass (CI, coverage, security scan)
- Require branches to be up to date
- Restrict who can push to the branch
- Require signed commits (GPG)
- Require linear history (prevents merge commits on main)

**Review types:**
- `Comment` — general feedback, no blocking
- `Approve` — ready to merge (counts toward required approvals)
- `Request changes` — blocks merge until author addresses feedback and reviewer re-reviews

### ❌ Bad code
```markdown
<!-- Bad PR description -->
Title: fix stuff
Description: (empty)
```

### ✅ Good code
```markdown
## feat(order): add pagination to order list API

### Summary
Adds cursor-based pagination to `GET /orders` using keyset pagination
instead of OFFSET to support large datasets without performance degradation.

### Changes
- `OrderController`: add `cursor` and `limit` query params
- `OrderRepository`: add keyset query with index hint
- `OrderPageResponse`: new DTO wrapping page data + next cursor
- Added integration tests with 1000-item dataset

### Why keyset over OFFSET
OFFSET = O(n) — DB must skip rows. Keyset = O(1) — uses indexed seek.
See: [Keyset Pagination](https://use-the-index-luke.com/no-offset)

### Test plan
- [x] Unit tests: `OrderServiceTest` — all 12 new tests pass
- [x] Integration test with Testcontainers: `OrderPaginationIT`
- [x] Manual test: `GET /orders?limit=20` returns correct page
- [x] Manual test: cursor from response used in next request works

### Breaking changes
None — cursor param is optional, defaults to first page.

Closes #456
```

### 💻 Complete working code

**PR creation via GitHub CLI**
```bash
# Create PR with gh CLI
gh pr create \
  --title "feat(order): add cursor-based pagination" \
  --body-file .github/PR_TEMPLATE.md \
  --reviewer alice,bob \
  --label "enhancement,needs-review" \
  --milestone "Q1 2024" \
  --draft  # create as draft while WIP

# Convert draft to ready for review
gh pr ready

# Check PR status
gh pr status
gh pr checks  # show CI check results

# View open PRs
gh pr list --author "@me"
gh pr list --label "needs-review"

# Review someone else's PR
gh pr checkout 456       # checkout PR branch locally
gh pr review 456 --approve --body "LGTM! Great implementation."
gh pr review 456 --request-changes --body "Please add tests for empty cursor case."
gh pr review 456 --comment --body "Nit: consider extracting CursorEncoder to a utility class."

# Merge
gh pr merge 456 --squash --delete-branch --auto  # merge when checks pass
```

**PR template (.github/pull_request_template.md)**
```markdown
## Summary
<!-- What does this PR do? -->

## Motivation
<!-- Why is this change needed? Link to issue/ticket. -->
Closes #

## Changes
<!-- List key changes. -->
-

## Testing
<!-- How did you test this? -->
- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual testing steps:

## Screenshots (if UI changes)

## Breaking changes
<!-- Any breaking API/behavior changes? Migration steps? -->
None

## Checklist
- [ ] Tests added for new functionality
- [ ] Documentation updated (if applicable)
- [ ] No secrets committed
- [ ] Breaking changes documented above
```

**Code review best practices in comments**
```markdown
<!-- Blocking issue — must fix -->
> **[blocking]** This will cause N+1 queries in production.
> Replace with `@EntityGraph` or `JOIN FETCH`.

<!-- Suggestion — non-blocking -->
> **[suggestion]** Consider extracting this magic number to a constant:
> ```java
> private static final int DEFAULT_PAGE_SIZE = 20;
> ```

<!-- Question — seeking understanding -->
> **[question]** Why is `SKIP LOCKED` needed here instead of a regular lock?
> Is there a specific concurrency scenario this handles?

<!-- Praise — acknowledge good work -->
> **[praise]** Clever use of keyset pagination here — this will scale well.

<!-- Nit — trivial, doesn't block -->
> **[nit]** Typo: "recieve" → "receive"
```

**Branch protection rules (API)**
```bash
# Set up branch protection via GitHub CLI
gh api repos/:owner/:repo/branches/main/protection \
  --method PUT \
  --field required_status_checks='{"strict":true,"contexts":["ci/test","ci/build"]}' \
  --field enforce_admins=true \
  --field required_pull_request_reviews='{"required_approving_review_count":2,"dismiss_stale_reviews":true}' \
  --field restrictions=null
```

### ⚠️ Common mistakes
- **PRs with 50+ files changed** — unreviable; no reviewer will carefully read 2000 line diffs; split into smaller, focused PRs
- **Merging without green CI** — "it works on my machine" is not a deployment strategy
- **Ignoring code review feedback** — dismissing review without addressing or explaining
- **No PR description** — reviewers have no context; waste time asking what/why in comments
- **Long-lived PRs** — PRs open > 1 week accumulate conflicts and lose context; merge frequently

### 🎯 Best practices
- Keep PRs under 400 lines changed (reviewable in one sitting)
- Write PR description for the reviewer, not yourself — assume no context
- Respond to all review comments (Resolve or reply explaining why not)
- Use Draft PRs for early feedback on direction before implementation is final
- Enable "auto-merge" for PRs that are approved but waiting for CI

### ❓ Interview Q&A
**Q: How do you handle a disagreement with a code reviewer?**
A: First, assume good intent — the reviewer may see something you missed. Ask clarifying questions to understand their concern. If you disagree technically, provide data/benchmarks/references. If it's a style preference, defer to team conventions. If still stuck, escalate to a third team member's opinion. Document the decision in the PR so the reasoning is preserved in history. Never just click "Resolve" without addressing the underlying concern.

---

## 2. GitHub Actions

### 📖 Definition
GitHub Actions is a CI/CD automation platform built into GitHub. Workflows are YAML files in `.github/workflows/` that trigger on GitHub events (push, PR, schedule, etc.) and run jobs on GitHub-hosted or self-hosted runners.

### 💡 Why it exists
Every code push should be automatically tested, built, and (optionally) deployed. Manual CI/CD requires human coordination, is error-prone, and doesn't scale. GitHub Actions makes automation first-class in the repository.

### 🌍 Real-world analogy
GitHub Actions is an automatic assembly line — every time a new part (commit) arrives, robots (runners) automatically test it, assemble it into a product (container image), and ship it to the warehouse (registry/deployment).

### 🔍 Deep explanation
**Core concepts:**
- `Workflow` — YAML file defining automation; multiple per repo
- `Event` — trigger: `push`, `pull_request`, `schedule`, `workflow_dispatch`, `release`
- `Job` — unit of work running on a runner; jobs run in parallel by default
- `Step` — individual command or action within a job; sequential
- `Action` — reusable step from GitHub Marketplace or local composite action
- `Runner` — compute environment: `ubuntu-latest`, `windows-latest`, `self-hosted`
- `Secret` — encrypted environment variables configured in repo/org settings
- `Environment` — named deployment target with protection rules and secrets

**Job parallelism and dependencies:**
- By default, jobs run in parallel
- `needs: [job1, job2]` makes a job wait for dependencies
- Enables fan-out (parallel test + lint + security) then fan-in (deploy only if all pass)

### 💻 Complete working code

**Spring Boot CI pipeline**
```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true  # cancel old runs when new commit pushed

jobs:
  # ─── Build & Test ──────────────────────────────────
  test:
    name: Build & Test
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U testuser -d testdb"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: maven

      - name: Cache Maven packages
        uses: actions/cache@v4
        with:
          path: ~/.m2/repository
          key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
          restore-keys: ${{ runner.os }}-maven-

      - name: Build and test
        run: mvn -B verify --no-transfer-progress
        env:
          SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/testdb
          SPRING_DATASOURCE_USERNAME: testuser
          SPRING_DATASOURCE_PASSWORD: testpass

      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()  # upload even on failure
        with:
          name: test-results
          path: target/surefire-reports/

      - name: Publish test report
        uses: mikepenz/action-junit-report@v4
        if: always()
        with:
          report_paths: '**/target/surefire-reports/TEST-*.xml'

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
          file: target/site/jacoco/jacoco.xml

  # ─── Code Quality ──────────────────────────────────
  quality:
    name: Code Quality
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # needed for Sonar blame info
      
      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: maven

      - name: SonarCloud analysis
        run: mvn -B sonar:sonar
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  # ─── Security Scan ─────────────────────────────────
  security:
    name: Security Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: OWASP Dependency Check
        run: mvn dependency-check:check
        
      - name: Trivy scan (SBOM + CVEs)
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          security-checks: 'vuln,secret'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'

  # ─── Docker Build ──────────────────────────────────
  docker:
    name: Build & Push Image
    runs-on: ubuntu-latest
    needs: [test, quality, security]  # only after all checks pass
    if: github.ref == 'refs/heads/main' || startsWith(github.ref, 'refs/tags/')
    
    permissions:
      contents: read
      packages: write  # needed for GHCR
      id-token: write  # needed for OIDC
    
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Docker meta (tags + labels)
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}/order-service
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix={{branch}}-
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64  # multi-arch
          build-args: |
            APP_VERSION=${{ github.ref_name }}

      - name: Sign image with Cosign (supply chain security)
        uses: sigstore/cosign-installer@v3
        
      - run: |
          cosign sign --yes ghcr.io/${{ github.repository }}/order-service@${{ steps.build.outputs.digest }}
```

**CD pipeline — deploy to Kubernetes**
```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  workflow_run:
    workflows: [CI]
    types: [completed]
    branches: [main]

jobs:
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    environment:
      name: staging
      url: https://staging.example.com
    
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials (OIDC — no long-lived keys)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789:role/github-actions-deploy
          aws-region: us-east-1

      - name: Update kubeconfig
        run: aws eks update-kubeconfig --name my-cluster --region us-east-1

      - name: Deploy to staging
        run: |
          helm upgrade --install order-service ./helm/order-service \
            --namespace staging \
            --set image.tag=${{ github.sha }} \
            --set ingress.host=staging.example.com \
            --wait --timeout 5m

      - name: Run smoke tests
        run: |
          sleep 10
          curl -f https://staging.example.com/actuator/health

  deploy-production:
    name: Deploy to Production
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment:
      name: production  # requires manual approval in GitHub Environments settings
      url: https://example.com
    
    steps:
      - uses: actions/checkout@v4
      
      # ... same deploy steps with production values
```

**Reusable workflow**
```yaml
# .github/workflows/reusable-test.yml
name: Reusable Test Workflow

on:
  workflow_call:
    inputs:
      java-version:
        type: string
        default: '21'
    secrets:
      SONAR_TOKEN:
        required: true

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: ${{ inputs.java-version }}
          distribution: temurin
      - run: mvn -B verify

# Usage in another workflow:
# jobs:
#   call-test:
#     uses: ./.github/workflows/reusable-test.yml
#     with:
#       java-version: '21'
#     secrets: inherit
```

**Matrix strategy — test across versions**
```yaml
jobs:
  test:
    strategy:
      fail-fast: false  # run all combinations even if one fails
      matrix:
        java: ['17', '21']
        db: ['postgres:15', 'postgres:16']
    
    services:
      postgres:
        image: ${{ matrix.db }}
        # ...
    
    steps:
      - uses: actions/setup-java@v4
        with:
          java-version: ${{ matrix.java }}
```

### ⚠️ Common mistakes
- **Storing secrets in workflow YAML** — use `${{ secrets.MY_SECRET }}`, never hardcode
- **Using `pull_request_target` without care** — runs with write permissions; dangerous for forks
- **No concurrency group** — multiple pushes queue up 10 CI runs; use `concurrency` to cancel stale runs
- **Long-lived AWS keys in secrets** — use OIDC (`id-token: write` + role assumption) instead
- **Not pinning action versions** — `uses: actions/checkout@main` can break; pin to `@v4` or commit SHA

### 🎯 Best practices
- Pin all action versions to exact tags or SHA (`actions/checkout@v4`)
- Use OIDC for cloud provider authentication — no long-lived credentials
- Use `concurrency` groups to cancel stale PR runs
- Use `environments` with required reviewers for production deployments
- Cache dependencies (`actions/cache` or `setup-java cache:maven`) to speed up builds
- Use matrix builds to test across Java/DB/OS version combinations

### ❓ Interview Q&A
**Q: How do you securely deploy to AWS from GitHub Actions without storing AWS credentials?**
A: Use OpenID Connect (OIDC). GitHub Actions generates a short-lived JWT token for each workflow run. Configure an AWS IAM identity provider to trust GitHub's OIDC issuer, create an IAM role that trust the GitHub repo (e.g., `repo:org/repo:ref:refs/heads/main`), and use `aws-actions/configure-aws-credentials` with `role-to-assume`. No long-lived access keys stored anywhere — the JWT is valid for the duration of the job.

---

## 3. GitHub Issues & Project Management

### 📖 Definition
GitHub Issues is a lightweight issue tracker integrated with the codebase. GitHub Projects provides Kanban/table views for organizing issues, PRs, and custom work items across repositories.

### 💻 Complete working code

**Issue template (.github/ISSUE_TEMPLATE/bug_report.yml)**
```yaml
name: Bug Report
description: Report a bug
labels: ["bug", "needs-triage"]
assignees: []

body:
  - type: markdown
    attributes:
      value: "## Bug Report"

  - type: textarea
    id: description
    attributes:
      label: Describe the bug
      description: A clear description of what the bug is.
    validations:
      required: true

  - type: textarea
    id: reproduction
    attributes:
      label: Steps to reproduce
      description: How can we reproduce this?
      placeholder: |
        1. Call GET /orders?limit=0
        2. Observe 500 error
    validations:
      required: true

  - type: textarea
    id: expected
    attributes:
      label: Expected behavior
    validations:
      required: true

  - type: dropdown
    id: severity
    attributes:
      label: Severity
      options:
        - Critical (production down)
        - High (feature broken)
        - Medium (workaround exists)
        - Low (cosmetic)
    validations:
      required: true
```

**GitHub CLI — issue management**
```bash
# Create issue
gh issue create \
  --title "OrderService: N+1 query on order list endpoint" \
  --body "Observed 150 SQL queries for 10 orders. Needs @EntityGraph." \
  --label "performance,backend" \
  --assignee alice \
  --milestone "Q1 2024"

# List issues
gh issue list --label "bug" --state open
gh issue list --assignee "@me"

# Close issue (from commit message with "Closes #123")
gh issue close 123 --comment "Fixed in PR #456"

# Link PR to issue
gh pr create --title "fix: N+1 query" --body "Closes #123"
```

### ❓ Interview Q&A
**Q: How do you automate release notes generation?**
A: Use Conventional Commits + `semantic-release` or GitHub's built-in release notes generator. `semantic-release` reads commit messages since the last tag, determines version bump (feat→minor, fix→patch, BREAKING CHANGE→major), creates a git tag, generates changelog from commits, publishes GitHub release with notes. GitHub's auto-release-notes groups PRs by label into sections automatically.
