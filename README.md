# CodeMie Data Source

Repository prepared for use as a Git repository data source in EPAM AI/Run CodeMie.

## Recommended setup

- Repository type: private Git repository
- Main branch: `main`
- Credential: EPAM-approved repository credential or read-only deploy token
- Suggested source name: `codemie-data-source`
- Source scope: this repository and the `main` branch

## Repository structure

```text
docs/
  data-source-guide.md
data/
  sample-knowledge.md
```

## Before indexing

- Do not commit passwords, API tokens, client secrets, personal data, or internal credentials.
- Review `docs/data-source-guide.md` before registering the source.
- Add the repository as a read-only CodeMie Data Source.
- Start with a small set of documents, then verify indexing and citation behavior.

## Updating knowledge

Add Markdown or supported text documents under `docs/` or `data/`. Commit and push changes to `main`, then trigger a re-index or synchronization from the CodeMie Data Source page.
