# Git & GitHub with Git Bash Cheat Sheet

Follow these steps in order, from initial setup to daily workflow, branching, and undoing changes.

---

## Step 1: One-Time Global Setup

Run once on a new PC to attach your name and email to commits:

```bash
git config --global user.name "github account username"   # Set commit author name
git config --global user.email "github account email"     # Set commit author email
git config --global init.defaultBranch main               # Use 'main' as default branch for new repos
git config --list                                         # Verify current Git configuration
```

---

## Step 2: Start a Repository (Choose Option A or Option B)

### Option A — Clone an Existing GitHub Repository

1. Copy the repository HTTPS URL from GitHub (e.g., `https://github.com/jeetElgoss/LocalRepo.git`).
2. Open Git Bash in your parent folder and run:

```bash
git clone "https://github.com/jeetElgoss/LocalRepo.git"   # Download repo + full history
cd LocalRepo                                              # Move into the cloned project folder
```

### Option B — Start Locally & Connect to a New GitHub Repository

1. Create an empty repository on GitHub (without README/gitignore).
2. Open Git Bash inside your local project folder and run in order:

```bash
git init                                                  # Initialize local Git repo
git add .                                                 # Stage all files for initial commit
git commit -m "Initial commit"                            # Save first snapshot
git branch -M main                                        # Rename default branch to 'main'
git remote add origin "https://github.com/user/repo.git"  # Link local repo to GitHub
git remote -v                                             # Verify linked remote URLs
git push -u origin main                                   # Push and set upstream (-u lets you run `git push` later)
```

---

## Step 3: Daily Save & Push Workflow (Status → Stage → Commit → Push)

Run these commands in order whenever you edit files:

```bash
git status                         # 1. Check modified, staged, and untracked files
git diff                           # 2. Preview unstaged line changes
git add "file name"                # 3a. Stage a specific file
git add .                          # 3b. Or stage all changed/new files
git diff --staged                  # 4. Preview changes ready to be committed
git commit -m "clear message"      # 5. Save staged changes to local history
git push                           # 6. Upload commits to remote (or `git push origin main`)
```

---

## Step 4: Sync & Pull Latest Changes from GitHub

```bash
git fetch origin                   # Download remote changes without modifying local files
git pull                           # Fetch and merge remote changes into your current branch
git pull --rebase                  # Fetch and place your local commits cleanly on top of remote
```

> **Note:** Always run `git pull` before starting work on a shared branch to avoid merge conflicts.

---

## Step 5: Branching & Merging

```bash
git branch                         # List local branches (* marks the active branch)
git checkout -b "feature-name"     # Create and switch to a new branch (or `git switch -c feature-name`)
git checkout "branch-name"         # Switch to an existing branch (or `git switch branch-name`)
git push -u origin "feature-name"  # Push new branch to GitHub and track it
git merge "feature-name"           # Merge specified branch into your current branch
git branch -d "feature-name"       # Delete a merged local branch (-D forces delete)
git push origin --delete "feature-name"  # Delete a branch from GitHub
git branch -M "new-name"           # Rename the currently selected branch
```

---

## Step 6: Inspect History & Temporary Stash

```bash
git log                            # View full commit history
git log --oneline -n 10            # Compact view of the last 10 commits
git show "commit-sha"              # View details and diff of a specific commit
git stash                          # Temporarily save uncommitted edits and clean working tree
git stash list                     # List saved stashes
git stash pop                      # Re-apply latest stash and remove it from stash list
git stash drop                     # Discard latest stash without applying
```

---

## Step 7: Undo Changes & Tag Releases

```bash
git restore "file name"            # Discard unsaved local edits in a file (cannot be undone)
git reset "file name"              # Unstage a file while keeping your edits
git commit --amend -m "new msg"    # Edit the last commit message or add newly staged changes
git reset --soft HEAD~1            # Undo last commit, keeping changes staged
git reset --hard HEAD~1            # Permanently delete last commit and its local edits (use with care)
git revert "commit-sha"            # Safely undo a pushed commit by creating a new inverse commit
git tag v1.0.0                     # Tag the current commit (useful for releases)
git push origin --tags             # Push all local tags to GitHub
```
