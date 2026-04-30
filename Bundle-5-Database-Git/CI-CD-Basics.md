# CI/CD Basics

---

## 1. Continuous Integration

### 📖 Definition
Continuous Integration (CI) is the practice of developers merging code changes into a shared repository multiple times per day, with each integration automatically verified by building and testing the code.

### 💡 Why it exists
Without CI, developers integrate code at the end of a sprint, discovering merge conflicts and broken tests in bulk ("integration hell"). CI shifts this pain left — each commit is verified immediately when fixing issues is cheapest.

### 🌍 Real-world analogy
CI is like spell-checking every sentence as you type, rather than proofreading the whole document at the end. Errors are caught at the moment they're introduced — easy to fix — not weeks later when you've forgotten the context.

### 🔍 Deep explanation
**CI pipeline stages:**
1. **Trigger** — push or PR event
2. **Checkout** — clone code at specific commit SHA
3. **Build** — compile, resolve dependencies
4. **Unit tests** — fast, isolated tests (< 1 minute)
5. **Integration tests** — tests with real DB/services (1-3 minutes)
6. **Code quality** — linting, coverage check, static analysis
7. **Security scan** — dependency CVEs, secret detection
8. **Artifact creation** — JAR/Docker image
9. **Publish artifact** — push to registry/repository

**The CI contract:**
- `main` is always green (builds pass, tests pass)
- No broken build survives > 10 minutes
- Every developer fixes their own broken build before doing anything else
- CI run must complete in < 10 minutes (> 10 min = developers stop waiting)

**Key CI metrics:**
- Build success rate (target: > 95%)
- Build duration (target: < 5-10 minutes)
- Mean time to fix broken build (target: < 30 minutes)
- Test flakiness rate (target: < 1%)

### ❌ Bad code
```yaml
# Bad: single sequential job, no caching, runs on every branch
name: CI
on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run everything
        run: |
          mvn clean install  # re-downloads all deps every run
          # No separate stages, no parallel execution
          # 25-minute builds
```

### ✅ Good code
```yaml
# Good: parallel jobs, caching, relevant triggers only
name: CI

on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md']  # skip for doc-only changes
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: {java-version: '21', distribution: temurin, cache: maven}
      - run: mvn -B test -T 2C  # parallel test execution
  
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: mvn -B checkstyle:check pmd:check
  
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: mvn -B dependency-check:check
```

### 💻 Complete working code

**Complete Spring Boot CI pipeline**
```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
    paths-ignore:
      - '**.md'
      - 'docs/**'
      - '.github/ISSUE_TEMPLATE/**'
  pull_request:
    branches: [main, develop]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

env:
  JAVA_VERSION: '21'
  MAVEN_OPTS: '-Xmx2g -XX:+TieredCompilation -XX:TieredStopAtLevel=1'

jobs:
  # ─── Fast unit tests (no external dependencies) ────────────
  unit-test:
    name: Unit Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: temurin
          cache: maven

      - name: Run unit tests
        run: mvn -B test -pl "!integration-tests" --no-transfer-progress

      - name: Publish unit test results
        uses: EnricoMi/publish-unit-test-result-action@v2
        if: always()
        with:
          files: '**/target/surefire-reports/TEST-*.xml'

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: target/site/jacoco/

  # ─── Integration tests (with real Postgres + Kafka) ─────────
  integration-test:
    name: Integration Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: temurin
          cache: maven

      - name: Run integration tests (Testcontainers)
        run: mvn -B verify -pl integration-tests --no-transfer-progress
        env:
          # Testcontainers reuses Docker — no service declarations needed
          TESTCONTAINERS_REUSE_ENABLE: true

      - name: Publish integration test results
        uses: EnricoMi/publish-unit-test-result-action@v2
        if: always()
        with:
          files: '**/target/failsafe-reports/TEST-*.xml'

  # ─── Code quality (parallel with tests) ─────────────────────
  code-quality:
    name: Code Quality
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # needed for Sonar

      - uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: temurin
          cache: maven

      - name: Checkstyle
        run: mvn -B checkstyle:check --no-transfer-progress

      - name: SpotBugs
        run: mvn -B spotbugs:check --no-transfer-progress

      - name: SonarCloud
        if: github.actor != 'dependabot[bot]'
        run: |
          mvn -B sonar:sonar \
            -Dsonar.projectKey=myorg_order-service \
            -Dsonar.organization=myorg \
            -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  # ─── Security scan ───────────────────────────────────────────
  security:
    name: Security Scan
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4

      - name: OWASP Dependency Check
        uses: dependency-check/Dependency-Check_Action@main
        with:
          project: 'order-service'
          path: '.'
          format: 'SARIF'
          args: '--failOnCVSS 7'

      - name: Upload SARIF results
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: reports/dependency-check-report.sarif

      - name: Secret scanning (gitleaks)
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  # ─── Build artifact (after all checks pass) ──────────────────
  build:
    name: Build Artifact
    needs: [unit-test, integration-test, code-quality, security]
    runs-on: ubuntu-latest
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
    
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: temurin
          cache: maven

      - name: Build JAR (skip tests — already ran)
        run: mvn -B package -DskipTests --no-transfer-progress

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push Docker image
        id: build
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.ref == 'refs/heads/main' }}
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**pom.xml CI configuration**
```xml
<build>
    <plugins>
        <!-- Surefire — unit tests -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <configuration>
                <excludes>
                    <exclude>**/*IT.java</exclude>
                    <exclude>**/*IntegrationTest.java</exclude>
                </excludes>
                <parallel>classes</parallel>
                <useUnlimitedThreads>true</useUnlimitedThreads>
            </configuration>
        </plugin>

        <!-- Failsafe — integration tests -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-failsafe-plugin</artifactId>
            <executions>
                <execution>
                    <goals>
                        <goal>integration-test</goal>
                        <goal>verify</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>

        <!-- JaCoCo — code coverage -->
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <executions>
                <execution>
                    <id>prepare-agent</id>
                    <goals><goal>prepare-agent</goal></goals>
                </execution>
                <execution>
                    <id>report</id>
                    <phase>test</phase>
                    <goals><goal>report</goal></goals>
                </execution>
                <execution>
                    <id>check</id>
                    <goals><goal>check</goal></goals>
                    <configuration>
                        <rules>
                            <rule>
                                <element>BUNDLE</element>
                                <limits>
                                    <limit>
                                        <counter>LINE</counter>
                                        <value>COVEREDRATIO</value>
                                        <minimum>0.80</minimum>  <!-- 80% minimum -->
                                    </limit>
                                </limits>
                            </rule>
                        </rules>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### ⚠️ Common mistakes
- **CI passes but tests are flaky** — intermittently failing tests erode trust in CI; fix or quarantine flaky tests immediately
- **No test categorization** — unit tests mixed with integration tests; 10-minute builds instead of 1-minute fast feedback
- **CI only on main, not PRs** — PRs should run CI first; catching issues before merge is the entire point
- **No build caching** — re-downloading 500MB of Maven deps every run; adds 5+ minutes unnecessarily
- **Ignoring CI failures** — "it'll fix itself" culture; broken main demotivates the whole team

### 🔄 Version evolution
| Era | CI Tool |
|-----|---------|
| 2000s | Ant + manual builds |
| 2010 | Jenkins (self-hosted) |
| 2013 | Travis CI (SaaS, free for OSS) |
| 2015 | CircleCI, Bitbucket Pipelines |
| 2018 | GitHub Actions (integrated with VCS) |
| 2021 | Dagger (portable CI pipelines), Earthly |

### 🎯 Best practices
- Keep CI pipeline under 10 minutes — developer feedback loop is the priority
- Run unit tests in parallel (`-T 2C` for Maven parallel build)
- Cache Maven/Gradle dependencies between runs
- Separate `unit-test` (< 2 min) and `integration-test` (2-5 min) jobs
- Use Testcontainers with `@ServiceConnection` — no external dependencies needed

### ❓ Interview Q&A
**Q: How do you handle flaky tests in CI?**
A: 1) Identify flaky tests with retry statistics (`maven-surefire-plugin` with `rerunFailingTestsCount=2`). 2) Quarantine them (move to a "known-flaky" category, run separately, don't block CI). 3) Fix root causes: add `Awaitility` for timing issues, use fixed seeds for random data, ensure test isolation (no shared state between tests). 4) Track flakiness trend — if quarantine grows > 5% of tests, it's a systemic problem. Never ignore flaky tests.

---

## 2. Continuous Delivery & Deployment

### 📖 Definition
**Continuous Delivery (CD)** — every commit that passes CI is automatically deployable to production (but deployment is triggered manually). **Continuous Deployment** — every commit that passes CI is automatically deployed to production without human intervention.

### 💡 Why it exists
Manual deployments are slow, risky, and error-prone. Automated CD ensures that deployment is a boring, repeatable, low-risk operation — not a high-stakes manual event that happens quarterly.

### 🌍 Real-world analogy
Continuous Delivery = a car always ready to race, engine running, driver just needs to press the gas pedal. Continuous Deployment = self-driving car that accelerates automatically when the light turns green.

### 🔍 Deep explanation
**Deployment strategies:**
| Strategy | Description | Downtime | Rollback |
|----------|-------------|----------|---------|
| Recreate | Stop all old, start all new | Yes | Re-deploy old |
| Rolling update | Replace pods gradually | No | Roll back pods |
| Blue-Green | Two identical envs; switch traffic | No | Switch back |
| Canary | Route % traffic to new version | No | Reduce % to 0 |
| Feature flag | Code deployed, feature toggled | No | Toggle off |

**DORA Metrics (DevOps Research and Assessment):**
| Metric | Elite | High | Medium | Low |
|--------|-------|------|--------|-----|
| Deployment frequency | Multiple/day | 1/day-1/week | 1/week-1/month | < 1/month |
| Lead time for changes | < 1 hour | 1 day-1 week | 1 week-1 month | > 1 month |
| Change failure rate | 0-15% | 0-15% | 16-30% | 46-60% |
| MTTR | < 1 hour | < 1 day | 1 day-1 week | > 6 months |

### 💻 Complete working code

**Full CD pipeline with environments**
```yaml
# .github/workflows/cd.yml
name: CD

on:
  push:
    branches: [main]

jobs:
  # ─── Deploy to Staging (automatic) ──────────────────────────
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.com

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: us-east-1

      - name: Update kubeconfig
        run: aws eks update-kubeconfig --name my-eks-cluster

      - name: Deploy to staging
        run: |
          helm upgrade --install order-service ./helm/order-service \
            --namespace staging \
            --set image.repository=ghcr.io/${{ github.repository }} \
            --set image.tag=${{ github.sha }} \
            --set replicaCount=2 \
            --set ingress.host=staging.example.com \
            --wait --timeout 10m \
            --atomic  # rollback automatically on failure

      - name: Smoke test staging
        run: |
          sleep 15  # wait for pod readiness
          STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://staging.example.com/actuator/health)
          if [ "$STATUS" != "200" ]; then
            echo "Smoke test failed: HTTP $STATUS"
            exit 1
          fi

  # ─── Integration tests against staging ─────────────────────
  staging-integration:
    name: Staging Integration Tests
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: {java-version: '21', distribution: temurin, cache: maven}
      - name: Run integration tests against staging
        run: mvn -B test -pl e2e-tests
        env:
          BASE_URL: https://staging.example.com
          API_KEY: ${{ secrets.STAGING_API_KEY }}

  # ─── Deploy to Production (manual approval) ─────────────────
  deploy-production:
    name: Deploy to Production
    needs: staging-integration
    runs-on: ubuntu-latest
    environment:
      name: production    # GitHub Environments required reviewer = manual approval gate
      url: https://example.com

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_PROD_DEPLOY_ROLE_ARN }}
          aws-region: us-east-1

      - name: Update kubeconfig
        run: aws eks update-kubeconfig --name prod-eks-cluster

      - name: Canary deploy (10% traffic)
        run: |
          helm upgrade order-service-canary ./helm/order-service \
            --namespace production \
            --set image.tag=${{ github.sha }} \
            --set replicaCount=1 \
            --set canary=true \
            --wait

      - name: Monitor canary (5 minutes)
        run: |
          echo "Monitoring canary for 5 minutes..."
          sleep 300
          # Check error rate in Prometheus/Datadog
          ERROR_RATE=$(curl -s "${{ secrets.PROMETHEUS_URL }}/api/v1/query" \
            --data-urlencode 'query=rate(http_server_requests_seconds_count{status=~"5..",version="canary"}[5m]) / rate(http_server_requests_seconds_count{version="canary"}[5m])' \
            | jq '.data.result[0].value[1]' -r)
          if (( $(echo "$ERROR_RATE > 0.01" | bc -l) )); then
            echo "Canary error rate $ERROR_RATE > 1% threshold — rolling back"
            helm rollback order-service-canary
            exit 1
          fi

      - name: Full production rollout
        run: |
          helm upgrade --install order-service ./helm/order-service \
            --namespace production \
            --set image.tag=${{ github.sha }} \
            --set replicaCount=5 \
            --wait --atomic

          # Remove canary
          helm uninstall order-service-canary --namespace production

      - name: Notify Slack
        if: always()
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "${{ job.status == 'success' && '✅' || '❌' }} Production deploy ${{ job.status }}: ${{ github.sha }} by ${{ github.actor }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_DEPLOY_WEBHOOK }}
```

**Rollback strategy**
```bash
# Helm rollback (automatic with --atomic, or manual)
helm rollback order-service 1  # roll back to revision 1

# List revisions
helm history order-service -n production

# Kubernetes rollout rollback
kubectl rollout undo deployment/order-service -n production
kubectl rollout status deployment/order-service -n production

# GitHub Actions manual rollback trigger
# In .github/workflows/rollback.yml:
on:
  workflow_dispatch:
    inputs:
      revision:
        description: 'Helm revision to roll back to'
        required: true
```

**Database migration in CD pipeline**
```yaml
- name: Run Flyway migrations
  run: |
    mvn -B flyway:migrate \
      -Dflyway.url=${{ secrets.PROD_DB_URL }} \
      -Dflyway.user=${{ secrets.PROD_DB_USER }} \
      -Dflyway.password=${{ secrets.PROD_DB_PASSWORD }} \
      --no-transfer-progress
  # Run BEFORE deploying new app version
  # Migrations must be backward compatible (old app must still work)
```

### ⚠️ Common mistakes
- **Deploying to production on Friday afternoon** — use deployment windows or block production deploys on weekends
- **No smoke tests after deploy** — deploying without verifying the service started correctly
- **Skipping staging** — "it works in CI, ship to prod" — staging catches environment-specific issues
- **Database migrations in the same deployment step** — if migration fails partway, app is partially upgraded; separate migration + deploy steps
- **No rollback plan** — every deploy needs a tested rollback path

### 🎯 Best practices
- Deploy small, deploy often — 1-10 lines changed is safer than 1000 lines
- Use `--atomic` Helm flag — automatic rollback on deployment failure
- Run smoke tests immediately post-deploy — not just "container started" but "API returns 200"
- Monitor error rates and latency for 5 minutes after deploy before marking success
- Implement automatic rollback on SLO breach (error rate > 1% triggers rollback)
- Keep production deploy history for audit — Helm history, GitHub deployment log

### ❓ Interview Q&A
**Q: What is the difference between Continuous Delivery and Continuous Deployment?**
A: Continuous Delivery means every commit is production-ready and CAN be deployed at any time, but deployment requires a human approval step (pushing a button, merging a release PR). Continuous Deployment means every commit that passes automated tests IS deployed to production automatically, with no human intervention. CD is safer for regulated industries (SOX, HIPAA need change management records). CDeployment is better for high-velocity web services where fast iteration is the priority.

**Q: How do you implement zero-downtime deployments for a Spring Boot application?**
A: 1) Enable graceful shutdown: `server.shutdown=graceful` + `spring.lifecycle.timeout-per-shutdown-phase=30s`. 2) Add `preStop` hook in K8s pod spec: `sleep 10` before SIGTERM to let load balancer drain connections. 3) Use rolling update strategy (not Recreate) in Deployment. 4) Set correct readiness probe — new pods only receive traffic when Spring context is fully loaded. 5) Ensure DB migrations are backward-compatible (old pods still work during rollout).
