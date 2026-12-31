# Jomovate Learning Hub

Publications catalogue and official companion resources for *Power BI for Business Intelligence and Data Analytics* by Daramola Joseph Omoyele.

- Publications and learning hub: **https://learn.jomovate.com/**
- Book resources: **https://learn.jomovate.com/power-bi-book/**
- Hosting: **Netlify**, as a **separate site** from `jomovate.com`.
- Source: the prepared Jomovate Learning Hub deployment package.

## Publications catalogue

The homepage lists the seven published books and all known Amazon UK editions from the maintained Jomovate catalogue. Detailed book pages stay on `jomovate.com/books/`; this homepage is a curated reading and resource entry point. Keep publication links and cover files in sync with that catalogue. The existing `/power-bi-book/` URL and downloads remain unchanged.

## Deployment status

All nine companion ZIP files are in `downloads/` and pass `node scripts/verify-downloads.mjs` (sizes and SHA-256 match `resources.json`). Each file must stay a separate ZIP at `downloads/<filename>.zip`; do not upload them wrapped inside another archive, or every download link on the site returns 404.

## Netlify

Create a **new** Netlify site linked to `dju78/learn`, publishing the repository root with no build command. Set `learn.jomovate.com` as its custom domain after testing. Do not change the existing `dju78/jomovate` website or its DNS configuration.

The exercises use synthetic educational data; no private client data should be added.

## Verification

Check `/`, `/power-bi-book/`, the chapter search/filter UI, all nine resource ZIP downloads, `/resources.json` and the HTTPS certificate before adding the URL to the printed book.
