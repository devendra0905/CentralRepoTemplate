# CentralRepoTemplate

Standardized GitHub repository template used to bootstrap all DevOps, Cloud, and SRE lab repositories under `devendra0905`.

## Repository Structure

* `.github/` — Governance, automation, and centralized CI/CD configuration
  * `CODEOWNERS` — Default repository code owners
  * `PULL_REQUEST_TEMPLATE.md` — Standardized PR checklist template
  * `dependabot.yaml` — Automated dependency update configuration
  * `workflows/` — Reusable GitHub Actions caller workflows connected to `CentralGitHubWorkflow` (`lint.yaml`, `security-scan.yaml`, `release-sync.yaml`, `central-gh-pages.yaml`)
* `.gitignore` — Standard ignore rules for temporary files, secrets, and local artifacts
* `docs/` — Documentation template directory
  * `reponame-commands.txt` — Placeholder commands cheat sheet (rename to `<RepoName>-commands.txt` when instantiating a new repo)
* `README.md` — Project overview and documentation
* `releasenotes.md` — Release notes and update history

## Branch Strategy

* `master` — protected production/main branch
* `release` — working branch for changes and Pull Requests
* `gh-pages` — auto-generated release notes site

## How to Use This Template

1. Create a new repository using this template.
2. Rename `docs/reponame-commands.txt` to `docs/<YourRepoName>-commands.txt`.
3. Update `README.md` and `releasenotes.md` with repository-specific details.

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
