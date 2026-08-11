# gindata-public-docs

Public documentation site for the GInData platform.

**Live site:** [https://emorybhc.github.io/gindata-public-docs/](https://emorybhc.github.io/gindata-public-docs/)

## How this repo works

- This repository is a **publish target only**. Do not author documentation here.
- Public-safe Markdown is maintained under `docs/public/` in private source repositories (starting with `gindata-mwaa-snowflake`).
- A GitHub Action builds the site with MkDocs Material and deploys the static output to the `gh-pages` branch.
- GitHub Pages serves `gh-pages` at the URL above.

## Audience

Content published here is intended for **public collaborators**. Internal runbooks, account IDs, secrets, and Emory-only links must never be published to this repository.
