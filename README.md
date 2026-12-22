# CentralRepoTemplate

Standardized starter template for creating new repositories under `devendra0905`, pre-configured to connect with reusable **GitHub Actions** workflows from `devendra0905/CentralGitHubWorkflow`.

## Overview

Any repository created from this template starts with a consistent structure and automated CI/CD foundation—without duplicating workflow logic across repos.

- **Centralized Automation:** Pre-configured caller workflows in `.github/workflows/` inherit updates directly from the central workflow repository.
- **Standardized Setup:** Ready-to-use base structure and release notes tracking (`releasenotes.md`) for clean documentation and deployments.
- **Scalable by Design:** Easily supports future workflows and automation standards added to the central hub.

## How to Use This Template

1. Click **Use this template** → **Create a new repository** on GitHub.
2. Name your new repository and create it *(set to Public if using free GitHub Pages)*.
3. Go to **Settings → Actions → General → Workflow permissions**, select **Read and write permissions**, and click **Save**.
4. Make your first update on the default branch (`master` or `main`) to trigger the automated workflows.
5. *(Optional)* If using GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch** → `gh-pages` / `/ (root)`, and click **Save**.

## Central Workflow Reference
All reusable workflow logic is maintained in one place: `devendra0905/CentralGitHubWorkflow`
