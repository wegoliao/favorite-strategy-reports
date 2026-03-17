# Favorite Strategy Reports Public Site

This folder is a public-share package.
It contains HTML reports only and does not include any strategy code.

## Included

- `index.html`
- one subfolder per approved favorite strategy
- each subfolder contains:
  - `index.html`
  - one comparison HTML
  - one or more Finlab standard report HTML files

## Not Included

- strategy Python code
- py backups
- research scripts
- internal references

## Build

From the internal team repo:

```powershell
python scripts/export_public_favorite_site.py
```

Default source:
- `reports/01.My favorite`

Default target:
- sibling repo folder `../../favorite-reports-public-site`

## Publish

1. Review the generated HTML package.
2. Commit and push it to your own public GitHub repo.
3. Enable GitHub Pages on that public repo.
4. Share the Pages URL.

## Team-only Rule

If the report should only be visible to team members, do not publish it from this public repo.
Keep it in the team repo or move it to an organization-owned private/internal repo with GitHub Pages access control.
