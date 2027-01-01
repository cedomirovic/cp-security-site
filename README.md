# CP Security

CP Security provides AI-assisted source code security assessments that combine automated analysis with offensive security expertise. Clients receive a prioritized report with evidence and practical remediation guidance; their engineers fix the findings, and CP Security rescans the updated code to verify the changes.

## Service workflow

1. **Scan** the client’s source code and document verified vulnerabilities.
2. **Remediate** as the client’s engineering team applies the recommended fixes.
3. **Verify** by rescanning the updated code and confirming resolved findings.

The assessment covers 100+ vulnerability classes and requires source code access only; production access is not required.

## Website

- [Homepage](https://cedomirovic.github.io/cp-security-site/)
- [Sample report](https://cedomirovic.github.io/cp-security-site/report.html)
- English and Serbian language support (`?lang=sr` selects Serbian).

## Run locally

The site is static and has no build step or package dependencies. With Python 3 installed:

```sh
python3 -m http.server 4173
```

Then open `http://localhost:4173/`. To preview Serbian, visit `http://localhost:4173/?lang=sr`.

## Project structure

- `index.html` — homepage, styles, English copy, and language-switching logic.
- `report.html` — standalone sample report page.
- `i18n/sr.js` — Serbian translations.
- `assets/images/` — founder portraits, Open Graph images, and the Apple touch icon.
- `assets/reports/` — English and Serbian sample report PDFs.
- `llms.txt` and `llms-full.txt` — concise and expanded crawler/AI-readable site information.
- `robots.txt`, `sitemap.xml`, and `_headers` — crawler discovery, sitemap, and hosting headers.

The site is hosted on GitHub Pages from the `main` branch.
