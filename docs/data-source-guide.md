# CodeMie Data Source Guide

Use this repository to provide CodeMie with a controlled, reviewable knowledge set.

## Source configuration

- Name: `codemie-data-source`
- Repository: `celinaCatalano/codemie-data-source`
- Branch: `main`
- Access: read-only
- Update method: synchronized after commits or an explicit re-index

## Supported content

Prefer Markdown documents with clear titles, headings, and concise sections. Useful content includes:

- Project documentation
- Architecture notes
- Runbooks
- Onboarding guides
- Standards and policies
- Approved knowledge articles

## Metadata recommendation

Where applicable, include a title and short purpose statement at the beginning of each document:

```markdown
# Document title

Purpose: Describe the intended audience and use of this document.
Owner: Team or responsible role
Status: Draft or Approved
Last updated: YYYY-MM-DD
```

## Security checklist

- Remove secrets and internal credentials.
- Remove personal or confidential customer data unless explicitly approved.
- Verify repository permissions.
- Use read-only access for indexing.
- Review source updates before allowing them to become searchable.
