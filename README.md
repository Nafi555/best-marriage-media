# Best Marriage Media

## Production
- Live: https://bestmarriagemedia.vercel.app
- Vercel project: `best-marriage-media`
- Production deployment verified READY: `dpl_8Ujia2yZ3JYcVSduMjCtyFFKCX3c`
- Website language: Bengali only
- Brand palette: maroon, cream, gold

## Source backup
- `index.html`: recovered production HTML, CSS and JavaScript source (static site).
- `bmm-logo-mark.svg`: vector icon mark only; it is NOT the complete wordmark.
- `brand-logo-source.png`: original complete brand logo master is preserved in ChatGPT Library at `/Website Source Backups/Best Marriage Media/brand-logo-source.png`.
- `index.html` is a backup of the live page source; the original live logo asset `/bmm-logo.webp` was verified on production but has not yet been committed as a binary file in this repository.

## Important implementation status
The recovered production source is a static HTML site. At the time of backup it did not contain an admin dashboard, backend, database, customer-management system, or persistent form processing. Do not assume those features exist.

## Safe update workflow
1. Edit and test `index.html` locally or in a branch.
2. Keep all website-facing copy in Bengali and preserve the maroon / cream / gold identity.
3. Keep the full logo master in the Library backup; use `bmm-logo-mark.svg` only where an icon mark is intended.
4. Commit changes to `main` only after review.
5. Deploy to the existing Vercel project and verify the production URL and important assets after deployment.

## Backup note
GitHub currently stores the editable site source and vector icon mark. The full original PNG is separately preserved in ChatGPT Library. GitHub-to-Vercel automatic deployment linkage has not been verified, so do not assume every push automatically goes live.


## Website assets (easy updates)
- Main logo: `assets/logo.jpg` (served at `/assets/logo.jpg`).
- To change the logo in a future update, replace only `assets/logo.jpg` with the new logo file and keep the filename. The header automatically uses this path; no HTML/CSS edits are needed for a normal logo replacement.
- Keep a copy of the original logo in this folder when adding alternate versions, e.g. `assets/logo-original.webp`.
