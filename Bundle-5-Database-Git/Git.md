# Git

---

## 1. Git Internals

### 📖 Definition
Git is a distributed version control system that tracks changes to files using a directed acyclic graph (DAG) of immutable snapshot objects — blobs, trees, commits, and tags — stored in a content-addressable object store.

### 💡 Why it exists
Code changes need to be tracked, reversible, shareable, and mergeable across a distributed team. Git's distributed model means every clone is a full backup; its immutable object model means history can't be silently rewritten.

### 🌍 Real-world analogy
Git is a time machine with branches. Each commit is a photo of your project at that moment. Branches are alternate timelines. Merging is rejoining timelines. The remote (GitHub) is a shared cloud where everyone uploads their timeline photos.

### 🔍 Deep explanation
**Git object types (all stored in `.git/objects/`):**

| Object | Description | Contains |
|--------|-------------|----------|
| `blob` | File content (not filename!) | Raw file bytes |
| `tree` | Directory snapshot | Pointers to blobs + other trees with filenames |
| `commit` | Snapshot with metadata | Tree pointer, parent commit(s), author, message |
| `tag` | Named reference to commit | Commit pointer, tagger, message, optional GPG sig |

**Content-addressable storage** — object SHA-1 hash (40 hex chars) IS the content. Same content = same hash. Change one byte = completely different hash. This makes corruption detection free.

**HEAD, branches, tags** — these are just files containing SHA-1 hashes:
- `HEAD` — pointer to current branch or commit (detached HEAD)
- `.git/refs/heads/main` — contains SHA of latest commit on `main`
- `.git/refs/tags/v1.0` — contains SHA of tagged commit

**The three trees:**
- **Working directory** — actual files on disk
- **Index (staging area)** — snapshot of next commit (`.git/index`)
- **Repository** — committed history in `.git/objects/`

**Git data flow:**
```
Working Dir → git add → Index → git commit → Repository → git push → Remote
Remote → git fetch → Repository → git merge → Working Dir
```

### ❌ Bad code
```bash
# Committing everything including secrets
git add .
git commit -m "stuff"

# Vague commit messages
git commit -m "fix"
git commit -m "changes"
git commit -m "wip"

# Force pushing to shared branch
git push --force origin main
```

### ✅ Good code
```bash
# Selective staging
git add src/main/java/com/example/OrderService.java
git commit -m "feat(order): add inventory check before order placement

Reserve stock atomically to prevent overselling.
Closes #123"

# Force push only to personal branches, with lease
git push --force-with-lease origin feature/my-branch
```

### 💻 Complete working code

**Git internals exploration**
```bash
# Initialize and inspect object store
git init myrepo && cd myrepo
echo "Hello, Git!" > hello.txt
git add hello.txt

# Find the blob object
git ls-files --stage
# 100644 8ab686eafeb1f44702738c8b0f24f2567c36da6d 0	hello.txt

# Inspect the blob
git cat-file -t 8ab686e   # blob
git cat-file -p 8ab686e   # Hello, Git!

# Make a commit
git commit -m "Initial commit"

# Inspect commit object
git cat-file -p HEAD
# tree 4b825dc642cb6eb9a060e54bf8d69288fbee4904
# author Alice <alice@example.com> 1704067200 +0000
# committer Alice <alice@example.com> 1704067200 +0000
# Initial commit

# Inspect tree
git cat-file -p HEAD^{tree}
# 100644 blob 8ab686ea...  hello.txt

# Full object graph
git log --oneline --graph --all
```

**Common daily workflow**
```bash
# Start new feature
git checkout main && git pull
git checkout -b feature/order-pagination

# Work, stage selectively
git status
git diff                           # unstaged changes
git diff --staged                  # staged changes

git add -p                         # interactive staging — choose hunks
git add src/OrderService.java      # specific file

# Amend last commit (before push only!)
git commit -m "feat: add order pagination"
# Realized you forgot a file
git add src/OrderController.java
git commit --amend --no-edit       # adds to last commit

# Push feature branch
git push -u origin feature/order-pagination
```

**Stashing**
```bash
# Save work-in-progress without committing
git stash push -m "WIP: order filter UI"

# List stashes
git stash list
# stash@{0}: On feature/orders: WIP: order filter UI

# Apply and remove stash
git stash pop

# Apply without removing (keep stash)
git stash apply stash@{0}

# Stash specific files
git stash push -m "partial work" src/OrderFilter.java

# Stash including untracked files
git stash push -u -m "including new files"
```

**Rewriting history (local commits only!)**
```bash
# Interactive rebase — last 3 commits
git rebase -i HEAD~3
# Opens editor:
# pick abc123 feat: add order service
# pick def456 fix typo
# pick ghi789 add tests
#
# Change to:
# pick abc123 feat: add order service
# squash def456 fix typo    ← squash into previous
# reword ghi789 add tests   ← change commit message

# Fixup (squash without changing message)
git commit -m "fixup! feat: add order service"
git rebase -i --autosquash HEAD~3

# Reorder commits
# Change pick order in the rebase editor

# Split a commit
git rebase -i HEAD~1
# Change 'pick' to 'edit' for the commit to split
git reset HEAD~      # unstage the commit changes (working dir untouched)
git add -p           # stage first part
git commit -m "part 1"
git add -p           # stage second part  
git commit -m "part 2"
git rebase --continue
```

**Cherry-pick — apply specific commits**
```bash
# Apply a commit from another branch
git cherry-pick abc123

# Apply range
git cherry-pick abc123..def456

# Cherry-pick without committing (stage only)
git cherry-pick --no-commit abc123
```

**Reflog — recover lost commits**
```bash
# View all HEAD movements (local only, 90-day retention)
git reflog
# HEAD@{0}: commit: feat: add pagination
# HEAD@{1}: reset: moving to HEAD~1  ← "deleted" commit is here
# HEAD@{2}: commit: fix: correct status check

# Recover a "deleted" commit
git checkout HEAD@{1}   # go back to it
git checkout -b recovery/lost-commit  # save it on a branch

# Or directly restore
git reset --hard HEAD@{1}
```

**Bisect — find the commit that introduced a bug**
```bash
git bisect start
git bisect bad          # current commit has the bug
git bisect good v1.2.0  # this release was fine

# Git checks out a middle commit
# Test manually or automatically:
git bisect run mvn test -pl order-service -Dtest=OrderServiceTest

# Git narrows down to the bad commit:
# abc123def is the first bad commit
git bisect reset        # return to HEAD
```

**Git configuration**
```bash
# Global config
git config --global user.name "Alice Smith"
git config --global user.email "alice@example.com"
git config --global core.editor "code --wait"
git config --global merge.tool "code"
git config --global pull.rebase true       # rebase instead of merge on pull
git config --global push.default current   # push to same-name remote branch

# Useful aliases
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.st "status -sb"
git config --global alias.co "checkout"
git config --global alias.unstage "reset HEAD --"

# .gitignore
cat > .gitignore << 'EOF'
# Build outputs
target/
build/
*.class
*.jar
*.war

# IDE
.idea/
*.iml
.vscode/
.classpath
.project

# Environment
.env
*.env.local
application-local.yml

# OS
.DS_Store
Thumbs.db
EOF
```

### ⚠️ Common mistakes
- **Committing secrets** — API keys, passwords in `.env` or `application.yml`; use git-secrets or pre-commit hooks to prevent
- **`git add .` without reviewing** — accidentally commits build artifacts, IDE files, secrets; always `git status` and `git diff --staged` before commit
- **`git reset --hard` on shared branch** — permanently destroys commits for all collaborators
- **`git push --force` on main** — overwrites remote history; use `--force-with-lease` and only on personal branches
- **Gigantic commits** — 50-file commits are impossible to review and hard to bisect; commit one logical change at a time

### 🔄 Version evolution
| Feature | Version |
|---------|---------|
| Initial release (Linus Torvalds) | 2005 |
| Stash | 1.5.3 |
| Bisect run | 1.7.0 |
| `--force-with-lease` | 1.8.5 |
| `git worktree` | 2.5 |
| Partial clone | 2.22 |
| Sparse checkout | 2.25 |
| `git switch` / `git restore` | 2.23 |

### 🎯 Best practices
- Follow Conventional Commits: `feat(scope): message`, `fix(scope): message`, `chore:`, `docs:`, `refactor:`
- Make atomic commits — one logical change per commit (easier to revert, cherry-pick, bisect)
- Never force push to shared branches; use `--force-with-lease` on personal branches
- Set up pre-commit hooks for secret scanning, linting, test running
- Use `.gitattributes` for consistent line endings: `* text=auto eol=lf`

### ❓ Interview Q&A
**Q: What is the difference between `git merge` and `git rebase`?**
A: Both integrate changes from one branch into another. `git merge` creates a new merge commit preserving both branch histories — non-destructive, shows true history. `git rebase` moves your commits to the tip of the target branch, rewriting them as if they were always based there — creates linear history but rewrites SHAs (never rebase shared branches). Use merge for shared feature branches → main; use rebase to clean up local commits before pushing.

**Q: What is `git reset --soft` vs `--mixed` vs `--hard`?**
A: All three move HEAD to the target commit. `--soft` leaves index and working dir unchanged (all changes staged). `--mixed` (default) resets the index but leaves working dir (changes appear as unstaged). `--hard` resets both index and working dir — changes are GONE. Use `--soft` to undo a commit but keep changes staged for recommit. Use `--hard` only when you want to discard all changes since the target commit.

---

## 2. Merging & Rebasing

### 📖 Definition
Merging combines diverged branch histories into one. Rebasing rewrites commit history by replaying commits on top of a different base. Both integrate changes but produce different history shapes.

### 💡 Why it exists
Teams work on features in parallel. Merging/rebasing is how independent work is integrated back into the shared codebase while preserving or linearizing history.

### 🌍 Real-world analogy
Merging is like publishing both authors' chapters in parallel (chapter 5A and 5B coexist, with a note saying they were merged). Rebasing is like rewriting the second author's chapter so it appears written after the first, with no trace of the parallelism.

### 🔍 Deep explanation
**Merge strategies:**
- `Fast-forward` — if no divergence, simply move branch pointer forward (no merge commit)
- `Recursive` (now called `ort`) — 3-way merge using common ancestor; creates merge commit
- `Squash merge` — squashes all feature commits into one, fast-forwards main (no merge commit); loses individual commit history

**Rebase internals:**
1. Find common ancestor of current branch and target
2. Save current branch's commits as patches
3. Reset current branch to target
4. Apply saved patches one by one, creating new commits with new SHAs

**Merge conflicts:**
- Occur when same lines modified in both branches
- Conflict markers: `<<<<<<<`, `=======`, `>>>>>>>`
- Resolve by editing file, `git add`, then `git merge --continue`

### 💻 Complete working code

```bash
# Three-way merge
git checkout main
git merge feature/order-pagination
# Creates merge commit: "Merge branch 'feature/order-pagination'"

# No-fast-forward (always create merge commit — preserves branch history)
git merge --no-ff feature/order-pagination

# Squash merge (single commit from all feature commits)
git merge --squash feature/order-pagination
git commit -m "feat: add order pagination (#123)"  # manual message

# Rebase feature branch onto updated main
git checkout feature/order-pagination
git rebase main
# Replays feature commits on top of latest main

# Rebase with conflict
# ... conflict in OrderService.java ...
git status                         # shows conflicted files
code src/OrderService.java         # resolve conflict markers
git add src/OrderService.java
git rebase --continue              # apply next commit
# or:
git rebase --abort                 # give up and restore original state

# Interactive rebase cleanup before merge
git rebase -i main                 # squash/reorder/reword commits
git push --force-with-lease origin feature/order-pagination
```

**Merge conflict resolution patterns**
```bash
# Use theirs (accept incoming changes)
git checkout --theirs src/OrderService.java
git add src/OrderService.java

# Use ours (keep current changes)
git checkout --ours src/OrderService.java
git add src/OrderService.java

# 3-way merge tool
git mergetool                      # opens configured merge tool

# Show conflict markers with ancestor
git checkout -m src/OrderService.java  # restore conflict markers
git diff --diff-filter=U            # show all conflicted files
```

### ⚠️ Common mistakes
- **Rebasing shared branches** — rewrites SHAs that others have based work on; causes diverged histories
- **Squash merge losing context** — all commits become one; `git blame` loses granularity; buggy commits can't be cherry-picked individually
- **Merge conflicts ignored (ours all the way)** — `git checkout --ours .` on all conflicts loses remote changes silently

### 🎯 Best practices
- Rebase feature branches on main before creating PR (clean, linear history)
- Use `--no-ff` on main branch merges for auditable feature integration
- Keep feature branches short-lived (< 1 week) to minimize merge conflicts
- Use `git rerere` (reuse recorded resolution) to avoid re-resolving the same conflicts

### ❓ Interview Q&A
**Q: When would you use merge vs rebase?**
A: Rebase for local cleanup of a feature branch before sharing — creates clean, linear history. Merge for integrating feature branches into main in a team workflow — preserves the true parallel development history. Never rebase a branch that others have pulled (like `main`, `develop`, or a shared feature branch). "Rebase local, merge shared" is the rule of thumb.
