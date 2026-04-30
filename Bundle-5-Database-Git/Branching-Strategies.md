# Branching Strategies

---

## 1. Git Flow

### 📖 Definition
Git Flow is a branching model using two permanent branches (`main`/`develop`) and three types of temporary branches (`feature`, `release`, `hotfix`). It structures parallel development, release preparation, and emergency production fixes.

### 💡 Why it exists
Teams with scheduled releases need parallel workstreams: new features in development, a current release being stabilized, and the ability to patch production without deploying unfinished features.

### 🌍 Real-world analogy
Git Flow is like a manufacturing pipeline: the factory floor (`develop`) assembles new products; a quality lab (`release`) tests and polishes a batch before shipping; the `main` branch is the shipped product on store shelves; a `hotfix` is a recall-and-patch without restarting production.

### 🔍 Deep explanation
**Branch structure:**
```
main ─────────────────────────────────────────────●──────────
         ↑                                         ↑
      tag v1.0                                  tag v1.1
         |                        hotfix/v1.1-fix ↗
develop ─●──────────────────────────────────────●────────────
          \                      ↗              ↑
    feature/A ─────────────────●           release/1.1 ─────●
                \                                  ↗
          feature/B ─────────────────────────────●
```

**Branch purposes:**
| Branch | Purpose | Merges to | Merges from |
|--------|---------|-----------|-------------|
| `main` | Production code | — | release, hotfix |
| `develop` | Integration branch | — | feature, release |
| `feature/*` | New features | develop | develop |
| `release/*` | Release prep (only bugfixes) | main + develop | develop |
| `hotfix/*` | Emergency production fixes | main + develop | main |

**Process:**
1. Feature branches off `develop`, merged back to `develop`
2. When ready to release: branch `release/x.x` from `develop`
3. Only bug fixes in release branch; merge to `main` + back to `develop`
4. Tag release on `main`
5. Hotfix branches off `main`, merges to `main` + `develop`

### ❌ Bad code
```bash
# Wrong: feature directly to main
git checkout main
git merge feature/payment

# Wrong: hotfix merged only to main, not develop
git merge hotfix/fix-auth  # only into main
# develop now doesn't have the fix!
```

### ✅ Good code
```bash
# Proper Git Flow
# 1. Start feature
git checkout develop
git checkout -b feature/order-pagination
# ... work ...
git checkout develop
git merge --no-ff feature/order-pagination

# 2. Create release
git checkout develop
git checkout -b release/1.2.0
# Only bug fixes here
git checkout main
git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Release 1.2.0"
git checkout develop
git merge --no-ff release/1.2.0  # merge back

# 3. Hotfix
git checkout main
git checkout -b hotfix/1.2.1-auth-fix
# fix the bug
git checkout main
git merge --no-ff hotfix/1.2.1-auth-fix
git tag -a v1.2.1
git checkout develop
git merge --no-ff hotfix/1.2.1-auth-fix  # fix in develop too!
```

### 💻 Complete working code

**Using git-flow CLI tool**
```bash
# Install
brew install git-flow-avh  # macOS
apt-get install git-flow    # Ubuntu

# Initialize
git flow init
# Sets up default branch names

# Feature
git flow feature start order-pagination
# ... work ...
git flow feature finish order-pagination  # merges to develop, deletes branch

# Release
git flow release start 1.2.0
# Only bug fix commits
git flow release finish 1.2.0  # merges to main + develop, tags

# Hotfix
git flow hotfix start 1.2.1
# Fix critical bug
git flow hotfix finish 1.2.1   # merges to main + develop, tags
```

**GitHub Actions for Git Flow**
```yaml
name: Git Flow CI

on:
  push:
    branches:
      - main
      - develop
      - 'feature/**'
      - 'release/**'
      - 'hotfix/**'

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: {java-version: '21', distribution: temurin}
      - run: mvn -B test

  deploy-staging:
    if: github.ref == 'refs/heads/develop'
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy develop to staging
        run: echo "Deploy to staging"

  deploy-uat:
    if: startsWith(github.ref, 'refs/heads/release/')
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy release branch to UAT
        run: echo "Deploy to UAT"

  deploy-production:
    if: github.ref == 'refs/heads/main'
    needs: test
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy main to production
        run: echo "Deploy to production"
```

### ⚠️ Common mistakes
- **Long-lived feature branches** — features taking > 2 weeks create massive merge conflicts with develop
- **Forgetting to merge release/hotfix back to develop** — critical fixes disappear from develop; next release doesn't include them
- **Multiple release branches simultaneously** — complex; Git Flow assumes one release preparation at a time
- **Using Git Flow for microservices** — each service needs independent releases; Git Flow doesn't scale well across 50 repos

### 🎯 Best practices
- Use git-flow CLI to enforce proper branch naming and merge sequences
- Set branch protection: `main` and `develop` require PRs + CI
- Automate version bumping in release branch: `mvn versions:set`
- Keep feature branches under 1 week — smaller, more frequent merges

### ❓ Interview Q&A
**Q: When would you NOT use Git Flow?**
A: Git Flow is designed for versioned releases (mobile apps, libraries, SaaS with scheduled releases). It's overkill for: continuous delivery (deploy on every commit), microservices (each service has its own repo and independent releases), or small teams doing trunk-based development. Its complexity (5 branch types, strict merge order) creates ceremony that slows teams practicing continuous deployment.

---

## 2. GitHub Flow

### 📖 Definition
GitHub Flow is a simplified branching strategy with only two concepts: the `main` branch (always deployable) and short-lived feature branches. Every feature branch merges directly to `main` via PR, and `main` is continuously deployed.

### 💡 Why it exists
Git Flow's complexity is unnecessary for teams doing continuous deployment. GitHub Flow enforces a simple rule: `main` is always production-ready, and every change is a PR review + merge.

### 🌍 Real-world analogy
GitHub Flow is an agile sprint: each ticket is a small branch (1-3 days), reviewed and merged immediately, and automatically deployed. No waiting for a "release batch" — every merge is a release.

### 🔍 Deep explanation
**The 6-step process:**
1. Create a branch from `main` (descriptive name: `feature/order-pagination`, `fix/null-pointer-auth`)
2. Commit work — small, focused commits
3. Open a PR — even in WIP state for early feedback
4. Discuss and review — CI must pass
5. Merge to `main`
6. Deploy immediately (CI/CD pipeline triggers)

**Why this works:**
- `main` is always deployable — no "integration hell"
- Small branches = small PRs = fast reviews
- Deploy every merge = fast feedback from production
- No merge freeze needed — features behind feature flags if not ready

### 💻 Complete working code

**GitHub Flow CI/CD pipeline**
```yaml
# .github/workflows/github-flow.yml
name: GitHub Flow

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: {java-version: '21', distribution: temurin, cache: maven}
      - run: mvn -B verify

  deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    needs: test
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy to production
        uses: azure/k8s-deploy@v4
        with:
          manifests: k8s/
          images: |
            ghcr.io/myorg/order-service:${{ github.sha }}
```

**Feature flag for incomplete features**
```java
// Feature behind a flag — can merge to main safely even if not ready for all users
@RestController
public class OrderController {

    @Autowired
    private FeatureFlagService featureFlags;

    @GetMapping("/orders")
    public ResponseEntity<OrderListResponse> listOrders(
            @RequestParam(defaultValue = "20") int limit,
            @RequestParam(required = false) String cursor) {

        if (featureFlags.isEnabled("cursor-pagination", getCurrentUser())) {
            return ResponseEntity.ok(orderService.listWithCursor(cursor, limit));
        }
        // Old offset-based pagination
        return ResponseEntity.ok(orderService.listWithOffset(limit));
    }
}
```

### ⚠️ Common mistakes
- **`main` not always deployable** — someone merged broken code; CI must be mandatory; never merge without green checks
- **Long-lived branches** — a "feature/big-refactor" branch open for 2 weeks defeats GitHub Flow's benefits
- **No feature flags** — merging half-done features without flags exposes incomplete UI to users

### 🎯 Best practices
- `main` branch protection: require 1+ approvals + all CI checks pass
- Deploy `main` automatically to production via CD pipeline
- Use feature flags for gradual rollout of large features
- Branch names: `type/description` (`feat/order-export`, `fix/payment-timeout`)
- PR lifetime target: < 24 hours open

### ❓ Interview Q&A
**Q: How do you handle versioned API releases with GitHub Flow (e.g., need v1 and v2 in production)?**
A: Use URL versioning (`/v1/orders`, `/v2/orders`) in the same codebase, maintained in `main`. Both versions coexist until v1 is deprecated and removed. This avoids long-lived branches entirely. Alternatively, use separate services for v2 or separate Kubernetes namespaces with different deployments, both served from `main`.

---

## 3. Trunk-Based Development

### 📖 Definition
Trunk-Based Development (TBD) is a branching strategy where all developers commit to a single shared branch (`main`/`trunk`) at least once per day. Feature branches, if used, are extremely short-lived (< 1 day).

### 💡 Why it exists
Long-lived branches cause integration problems that compound over time. TBD forces continuous integration by making the integration step happen multiple times per day — eliminating "merge hell" entirely.

### 🌍 Real-world analogy
TBD is a live cooking show: every chef adds ingredients to the same pot continuously. Problems are discovered immediately when someone adds too much salt. Feature branches are like cooking in separate kitchens and only combining at the end — by then, the dishes don't mix well.

### 🔍 Deep explanation
**TBD variants:**
1. **Pure TBD** — everyone commits directly to `main`; requires extremely high CI confidence and feature flags
2. **TBD with short-lived branches** — branches < 1 day; PR review must happen same day; common in practice
3. **Scaled TBD** — TBD per team; cross-team integration via monorepo or service contracts

**TBD requirements:**
- Comprehensive fast CI (< 5 minutes)
- Feature flags for every incomplete feature
- Branch-by-abstraction for large refactors
- High test coverage and confidence
- Small commits that don't break anything

**Branch-by-abstraction pattern** for large refactors:
1. Create abstraction (interface) over old implementation
2. Route some traffic to new implementation
3. Move more traffic as confidence grows
4. Remove old implementation
5. Remove abstraction

### 💻 Complete working code

**TBD workflow with feature flags**
```bash
# Morning: start from latest main
git checkout main && git pull

# Work directly on main or very short branch
git checkout -b feat/add-order-filter  # if branch, same-day merge target

# Small commits throughout the day
git add -p && git commit -m "feat: add filter DTO with validation"
git add -p && git commit -m "feat: add repository method for filter query"
git add -p && git commit -m "feat: wire up filter in controller (behind flag)"
git add -p && git commit -m "test: add unit tests for order filter"

# Push and create PR by end of day
git push -u origin feat/add-order-filter
gh pr create --title "feat: add order filter (flagged)" --body "..."

# PR should be reviewed and merged today
```

**Feature flag infrastructure**
```java
// Simple feature flag service
@Service
public class FeatureFlagService {

    private final Map<String, Boolean> flags;

    public FeatureFlagService(@Value("${feature.flags}") String flagsJson) {
        // Loaded from config server or environment — changeable without deploy
        this.flags = parseFlags(flagsJson);
    }

    public boolean isEnabled(String flagName) {
        return flags.getOrDefault(flagName, false);
    }
}

// Or use LaunchDarkly / Unleash for production-grade feature flags
@Service
public class LaunchDarklyFeatureFlags {

    private final LDClient ldClient;

    public boolean isEnabled(String flagKey, String userId) {
        LDUser user = new LDUser.Builder(userId).build();
        return ldClient.boolVariation(flagKey, user, false);
    }
}
```

**Branch-by-abstraction example**
```java
// Step 1: Create abstraction
public interface OrderRepository {
    List<Order> findByCustomerId(UUID customerId);
}

// Step 2: Old implementation
@Repository
public class JdbcOrderRepository implements OrderRepository { ... }

// Step 3: New implementation (added behind flag)
@Repository
@ConditionalOnProperty("features.jpa-orders", havingValue = "true")
public class JpaOrderRepository implements OrderRepository { ... }

// Step 4: Route traffic (gradually)
@Service
public class OrderService {
    @Autowired List<OrderRepository> repositories;

    private OrderRepository getRepository() {
        return featureFlags.isEnabled("jpa-orders")
            ? jpaRepo : jdbcRepo;
    }
}

// Step 5: Remove old + abstraction once fully migrated
```

### ⚠️ Common mistakes
- **TBD without feature flags** — incomplete features reach production users
- **Slow CI** — if CI takes 20 minutes, developers batch commits (defeats TBD purpose); optimize CI to < 5 minutes
- **Large commits** — TBD requires commit discipline; big commits break TBD flow
- **No test coverage** — multiple people committing to main needs high confidence that CI catches regressions

### 🎯 Best practices
- Every incomplete feature is behind a feature flag — non-negotiable
- CI must run in < 5 minutes — critical path test suites only
- Commit and push at minimum once per day per developer
- Use DORA metrics to measure improvement: deployment frequency, lead time, change failure rate, MTTR

### ❓ Interview Q&A
**Q: How do you handle database migrations in Trunk-Based Development?**
A: Use backward-compatible migrations (expand-and-contract pattern): 1) Add new column/table (old code ignores it — backward compatible), 2) Deploy new code that reads from both old and new, 3) Backfill data into new column, 4) Remove old column/code in a later deploy. Tools like Flyway/Liquibase with `spring.flyway.baseline-on-migrate` handle the migration tracking. Never drop a column in the same deploy that removes the code reading it.

---

## 4. Choosing the Right Strategy

### 📖 Definition
Branching strategy selection depends on release cadence, team size, deployment model, and regulatory requirements. There's no universal best — each strategy optimizes for different constraints.

### 💻 Decision framework

```
┌─────────────────────────────────────────────────────────────┐
│               Branching Strategy Decision Tree               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Continuous Deployment?                                     │
│  ├── Yes → Trunk-Based Development (or GitHub Flow)         │
│  └── No ─→ Scheduled releases?                              │
│            ├── Yes + complex releases → Git Flow            │
│            └── Yes + simple releases → GitHub Flow          │
│                                                             │
│  Team size?                                                 │
│  ├── 1-5 devs → GitHub Flow or TBD                         │
│  ├── 5-20 devs → GitHub Flow with feature flags            │
│  └── 20+ devs → TBD with feature flags or Git Flow         │
│                                                             │
│  Compliance/audit requirements?                             │
│  ├── SOX, PCI → Git Flow (clear release versioning)        │
│  └── None → GitHub Flow or TBD                             │
│                                                             │
│  Mobile app?                                                │
│  ├── Yes (app store release cycle) → Git Flow              │
│  └── No (web app, microservice) → GitHub Flow or TBD       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Comparison table**
```
┌──────────────────┬────────────┬──────────────┬──────────────────┐
│ Criteria         │ Git Flow   │ GitHub Flow  │ Trunk-Based Dev  │
├──────────────────┼────────────┼──────────────┼──────────────────┤
│ Complexity       │ High       │ Low          │ Medium           │
│ Deploy frequency │ Low        │ High         │ Very High        │
│ Merge conflicts  │ High       │ Low          │ Very Low         │
│ Release control  │ High       │ Low          │ Via feature flags│
│ Hotfix ability   │ Structured │ Any PR       │ Immediate        │
│ Team size        │ Any        │ Small-Medium │ Any (w/ CI)      │
│ CI requirements  │ Medium     │ Medium       │ Very High        │
│ Feature flags    │ Optional   │ Recommended  │ Required         │
└──────────────────┴────────────┴──────────────┴──────────────────┘
```

### ❓ Interview Q&A
**Q: Your team is doing continuous delivery with daily deploys. Which branching strategy would you recommend and why?**
A: GitHub Flow or Trunk-Based Development. For daily deploys, Git Flow adds unnecessary ceremony (release branches, develop branch, strict merge sequences). GitHub Flow: one `main` branch always deployable, short-lived feature branches merged via PR, every merge auto-deployed. For even higher frequency (multiple deploys per day), TBD with feature flags — commit directly to main, use flags to protect incomplete features. Both eliminate the "integration big bang" that Git Flow's long-lived branches create.
