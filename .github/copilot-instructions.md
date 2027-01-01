# Repository overview

This is a static, dependency-free marketing site for CP Security. It is hosted as GitHub Pages from the `main` branch and is also used by crawlers and search/AI clients.

## Build and preview

There is no package manifest, build step, or framework.

- Preview locally: `python3 -m http.server 4173`
- Open: `http://localhost:4173/`
- Check a route: `curl -I http://localhost:4173/`
- Sample report: `http://localhost:4173/report.html`
- Serbian preview: `http://localhost:4173/?lang=sr`
- Serbian sample report: `http://localhost:4173/report.html?lang=sr`

There is no test suite or lint configuration. Verify changes in a browser at desktop and mobile widths, including both `en` and `sr`, and use browser developer tools to check console and network errors. For a static smoke check, at minimum run the local server and request `/`, `/robots.txt`, `/sitemap.xml`, `/llms.txt`, and the changed assets with `curl -I`.

## Architecture

- `index.html` is the main marketing page: document metadata, structured data, page CSS and markup, and English locale plus runtime JavaScript.
- `report.html` is the standalone sample report page, with its own report styling, metadata, PDF links, and language-switching runtime.
- `i18n/sr.js` contains only Serbian locale data (`window.CP_LOCALE_SR`), with `i18n` and `classes` maps; `index.html` loads it before its own inline script and assigns it to `I18N.sr` and `CLASSES.sr`.
- Both pages use runtime language switching. `?lang=sr` selects Serbian; otherwise the page prefers the stored `site_lang` localStorage value and falls back to English.
- `LANG_META` in `index.html` maps locale-specific canonical metadata and Open Graph images; `report.html` maps the localized report PDFs and its own metadata.
- Static discovery and crawler files live at the repository root: `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, `_headers`, and `.nojekyll`.
- Image assets live in `assets/images/`; paired English and Serbian report PDFs live in `assets/reports/`. Keep locale variants paired when changing reports or social images.

## Repository conventions

- Preserve the monolithic structure: keep page-specific CSS in the `<style>` block and page-specific JavaScript in the final inline `<script>` in `index.html` unless a change is large enough to justify extracting assets.
- Add translatable text to both places: English content in the `I18N.en` object in `index.html`, Serbian content in `i18n/sr.js`, and use `data-i18n="key"` in markup. For placeholders use `data-i18n-placeholder="key"`.
- Keep locale keys synchronized across `I18N.en`, `CP_LOCALE_SR.i18n`, and the corresponding `data-i18n` attributes. Search the existing key before inventing a new one.
- Serbian class-filter copy belongs in `CP_LOCALE_SR.classes`; English class-filter copy belongs in `CLASSES.en`.
- Update locale-sensitive metadata through `applyLang`: title, description, canonical URL, Open Graph/Twitter fields, language attributes, locale, report PDF, and social image.
- Language state is URL-first (`lang=sr`), then localStorage. Do not introduce route-based locale pages or remove `history.replaceState` behavior for the language query parameter.
- The contact modal submits JSON to Web3Forms. Preserve the access key form field, the localized status messages, disabled-submit protection, and the `mailto:` fallback.
- Security headers are defined both in the CSP meta tag and `_headers` for GitHub Pages hosting. If CSP behavior or external origins change, update both consistently; `api.web3forms.com` is the expected form endpoint.
- Keep SEO alternates and `sitemap.xml` aligned with the canonical root and `?lang=sr` locale URL. When changing canonical or deployment URLs, update the metadata block, JSON-LD, sitemap, robots sitemap, and Open Graph URLs consistently.
- The site is intentionally static: do not add package tooling or server-side code when the existing HTML-only implementation can cover the change.
