# GitLab ↔ GitHub Repository Mirroring Guide

This guide explains how to keep repositories synchronized automatically in both directions:

1. **Push to GitLab → Automatically update GitHub** (`GitLab → GitHub`)
2. **Create a new repo on GitHub & push → Automatically sync to a new repo on GitLab** (`GitHub → GitLab`)
3. **Bonus: Push to both remotes at once from your local machine**

---

## Option 1: Push in GitLab → GitHub Automatically Updates

GitLab includes **Push Mirroring** on the **Free** tier — no extra scripts or CI minutes required.

### Step 1 — Create an empty repository on GitHub
1. Go to GitHub and create a new **empty** repository (do **not** initialize with README, `.gitignore`, or license).
2. Copy its HTTPS URL:
   ```text
   https://github.com/<GITHUB_USERNAME>/<REPO_NAME>.git
   ```

### Step 2 — Create a GitHub Personal Access Token (PAT)
1. Go to GitHub **Settings → Developer settings → Personal access tokens**:
   - **Classic token**: grant `repo` scope (or `public_repo` for public repos).
   - **Fine-grained token**: select the target repository and grant **Contents: Read and write** (and **Workflows: Read and write** if your repo has `.github/workflows/`).
2. Copy the generated token.

### Step 3 — Configure Push Mirroring in GitLab
1. Open your project in GitLab → **Settings → Repository → Mirroring repositories**.
2. Click **Add new** and fill in:
   - **Git repository URL**:
     ```text
     https://<GITHUB_USERNAME>@github.com/<GITHUB_USERNAME>/<REPO_NAME>.git
     ```
   - **Mirror direction**: `Push`
   - **Authentication method**: `Username and Password`
   - **Username**: `<GITHUB_USERNAME>`
   - **Password**: paste your **GitHub PAT**
   - *(Optional)* **Mirror only protected branches**: leave unchecked if you want all branches synced, or check it to sync only `main`/protected branches.
3. Click **Mirror repository**.
4. Click the **Update now** (`↻`) button once to run the initial sync.

Now, every time you `git push` to GitLab, GitLab automatically pushes the same branches, commits, and tags to GitHub within ~1 minute.

---

## Option 2: Create New Repo on GitHub & Push → Sync to New Repo on GitLab

> **Note on GitLab tiers:** GitLab's built-in *Pull* mirroring (`GitHub → GitLab`) requires a paid GitLab Premium/Ultimate plan. On **GitLab Free**, the cleanest free automation is a **GitHub Actions workflow** that automatically mirrors every push (and can even auto-create the matching GitLab repository if it does not exist yet).

### Step 1 — Create a GitLab Personal Access Token
1. Go to GitLab → **User Settings (Avatar) → Access Tokens** (or **Preferences → Access Tokens**).
2. Click **Add new token**:
   - **Name**: `github-mirror`
   - **Scopes**: check `api` and `write_repository`
     *(Use `api` if you want the workflow below to auto-create the new GitLab repository; `write_repository` alone is enough if you create the blank GitLab repository manually first.)*
3. Copy the token immediately.

### Step 2 — Add Secrets to Your New GitHub Repository
In your new GitHub repo, go to **Settings → Secrets and variables → Actions → New repository secret**:

- `GITLAB_USERNAME` → your GitLab username (e.g. `jeetaryan`)
- `GITLAB_TOKEN` → your GitLab Personal Access Token from Step 1

*(Optional if using a self-hosted GitLab instead of `gitlab.com`: add `GITLAB_HOST`, default `gitlab.com`.)*

### Step 3 — Add the Auto-Mirror GitHub Action Workflow
Create `.github/workflows/mirror-to-gitlab.yml` in your new GitHub repository:

```yaml
name: Mirror GitHub to GitLab

on:
  push:
    branches:
      - "**"
    tags:
      - "**"

jobs:
  mirror:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout full Git history
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Ensure target repository exists on GitLab
        env:
          GITLAB_TOKEN: ${{ secrets.GITLAB_TOKEN }}
          GITLAB_USERNAME: ${{ secrets.GITLAB_USERNAME }}
          REPO_NAME: ${{ github.event.repository.name }}
        run: |
          ENCODED_PATH="${GITLAB_USERNAME}%2F${REPO_NAME}"
          STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
            -H "PRIVATE-TOKEN: ${GITLAB_TOKEN}" \
            "https://gitlab.com/api/v4/projects/${ENCODED_PATH}")

          if [ "$STATUS" = "404" ]; then
            echo "Creating new GitLab repository '${REPO_NAME}'..."
            curl --fail -s -X POST "https://gitlab.com/api/v4/projects" \
              -H "PRIVATE-TOKEN: ${GITLAB_TOKEN}" \
              -H "Content-Type: application/json" \
              -d "{\"name\": \"${REPO_NAME}\", \"path\": \"${REPO_NAME}\", \"visibility\": \"private\"}" > /dev/null
          elif [ "$STATUS" != "200" ]; then
            echo "Unexpected response checking GitLab project: HTTP $STATUS"
            exit 1
          fi

      - name: Push all branches and tags to GitLab
        env:
          GITLAB_TOKEN: ${{ secrets.GITLAB_TOKEN }}
          GITLAB_USERNAME: ${{ secrets.GITLAB_USERNAME }}
          REPO_NAME: ${{ github.event.repository.name }}
        run: |
          git remote add gitlab "https://${GITLAB_USERNAME}:${GITLAB_TOKEN}@gitlab.com/${GITLAB_USERNAME}/${REPO_NAME}.git"
          git push gitlab --all --force
          git push gitlab --tags --force
```

> **Tip:** Change `"visibility": "private"` to `"public"` in the `curl` payload if your new GitHub repo is public and you want the new GitLab repo to be public too.

### Alternative Manual Repo Creation (Without `api` Scope)
If you prefer creating the new empty GitLab repo yourself first:
1. Create a blank project on GitLab with the **same name** (do **not** initialize with README).
2. You only need `write_repository` scope on `GITLAB_TOKEN`, and you can remove the `"Ensure target repository exists on GitLab"` step from the workflow.

---

## Option 3: Local Multi-Remote `git push` (Instant Sync From Your PC)

If you want a **single `git push`** command from your terminal to push directly to **both** GitLab and GitHub at the same time (no waiting for CI/mirror delays):

```powershell
# 1. Keep primary remote (e.g. origin -> GitLab)
git remote -v

# 2. Add both push URLs under `origin`
git remote set-url --add --push origin https://gitlab.com/<GITLAB_USERNAME>/<REPO_NAME>.git
git remote set-url --add --push origin https://github.com/<GITHUB_USERNAME>/<REPO_NAME>.git

# 3. Verify fetch & push URLs
git remote -v
```

Once configured, running:

```powershell
git push origin main
```

pushes directly to **both GitLab and GitHub** in one command.

---

## Troubleshooting & Best Practices

- **Protected branch force-push error (`pre-receive hook declined`)**:
  In GitLab (**Settings → Repository → Protected branches**), temporarily allow force push or unprotect the target branch if initial history differs, then push once.
- **Avoid double-mirror loops**:
  Do **not** enable both `GitLab → GitHub` push mirroring and `GitHub → GitLab` auto-push on the **same** repository pair at the same time unless they sync one way (or push via local multi-remote), otherwise commits can bounce back and forth unnecessarily.
- **Keep `.env` and uploads ignored**:
  Make sure your `.gitignore` excludes `.env`, `.venv`, `node_modules`, and `uploads/` so secrets and runtime files are never mirrored.
