# swf.wtf

Static personal website hosted on GitHub Pages.

## Project Structure

- `index.html`, `about.html`, `now.html`: Core top-level pages.
- `guides/<slug>/index.html`: Guide pages with folder-based URLs.
- `blog/<slug>/index.html`: Blog posts with folder-based URLs.
- `guides/index.html`, `blog/index.html`: Section landing pages.
- `assets/css/site.css`: Shared base styles and theme tokens for the main site pages.
- `assets/css/*.css`: Page styles extracted from inline `<style>` blocks.
- `assets/js/site.js`: Shared client-side behavior (cursor, Konami, common helpers).
- `assets/js/*.js`: Page scripts extracted from inline `<script>` blocks.
- `guides/sql-guide/`: SQL study notes (`.md`) plus generated web chapter pages (`.html`).
- `scripts/build_sql_guide.py`: Markdown-to-HTML generator for `guides/sql-guide/`.
- `pirate-copilot/`: Separate experimental mini-site with its own assets.
- `CNAME`: Custom domain configuration for GitHub Pages.

## Local Preview

1. Clone the repository.
2. Open `index.html` in your browser.

## Maintenance Notes

- Keep shared behavior and styling external in `assets/` rather than inline in HTML.
- If you add a new page, prefer creating `assets/css/<page>.css` and `assets/js/<page>.js`.
- New written content should use folder URLs: `guides/<slug>/index.html` or `blog/<slug>/index.html`.
- Update `sitemap.xml` when adding, moving, or removing indexable pages.
- Rebuild SQL guide pages after changing SQL markdown notes:
  `python scripts/build_sql_guide.py`


## App portfolio (September 2026)

The root homepage leads with the apps; writing, guides, experiments, the terminal
easter egg and the opt-in visitor panel retain their existing URLs and behavior.
The app-facing pages share `assets/css/portfolio.css` and remain plain static HTML.

- `/apps/` — app directory
- `/wattdeck/` — WattDeck overview; support/privacy and `/ic4workout/` redirects stay in place
- `/apps/acls-simulator/` — ACLS iOS adaptation overview
- `/apps/osce-sim/` — OSCE iOS adaptation overview

**Authorship matters:** Steven created WattDeck. His brother created the two
medical apps for Android; Steven is adapting them for iOS. Preserve this distinction
in visible copy, metadata and future launch materials. Medical app pages must not
claim Steven created the original apps or their clinical content.

App status and summary copy are maintained in the homepage, directory and product
pages. Keep them aligned when a release changes. Add only verified App Store links.
App icons are copied from their iOS projects; the ACLS image is a development-build
iPad screenshot. No invented product screenshots are used.

Continue using `scripts/posts.json` and `scripts/build_site_indexes.py` for the
homepage writing regions, RSS and sitemap. Newly indexable app pages belong in the
manifest's `pages` list. GitHub Pages still publishes the root of `master`.
