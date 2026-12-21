# CentralRepoTemplate

Starter template repository for creating new DevOps and project repositories with automated **GitHub Pages (`gh-pages`)** deployment already configured.

## What's Included
- `.github/workflows/central-pages.yaml` — Caller workflow that triggers the central reusable workflow (`devendra0905/central-github-workflows/.github/workflows/central-gh-pages.yaml@master`).
- `releasenotes.md` — Template release notes file that is automatically published as `README.md` on the `gh-pages` branch.

## How to Use This Template
1. Click **Use this template → Create a new repository** on GitHub.
2. Name your new repository and create it (public for free GitHub Pages).
3. Go to **Settings → Actions → General → Workflow permissions**, select **Read and write permissions**, and click **Save**.
4. Make your first update to `releasenotes.md` on the `master` branch (this triggers the workflow and creates the `gh-pages` branch).
5. Go to **Settings → Pages**, select **Deploy from a branch** → Branch: `gh-pages` / `/ (root)`, and click **Save**.

## Live Site URL
Once deployed, your release notes will be live at:
`https://devendra0905.github.io/<your-repo-name>/`

## Central Workflow Reference
Deployment logic is maintained in one place:
[`devendra0905/central-github-workflows`](https://github.com/devendra0905/central-github-workflows)
