# poop-savvy-christmas
Poop Savvy Christmas 2026 package landing page

## How it publishes
The live page is `site/index.html` (with `site/og.png` as the link preview image).
Any push to `main` runs `.github/workflows/publish-campaign.yml`, which copies those files
to the `gh-pages` branch that serves christmas.poop-savvy.com.

`backup/index.original-2026-12-12.html` is the page as it was before the Dec 12 fixes.
