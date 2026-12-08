# Live site snapshot

Captured from `https://twotravellingaussies.com/` on 2026-12-08, then prepared for the new `https://twotravellingaussies.jhuizy.com/` address.

This directory preserves the live Gatsby output and the content exposed by its RSS feed:

- `index.html`, 15 article pages saved as `<slug>.html`, and route directories containing matching `index.html` files
- `rss.xml`, which includes all 15 posts with full article HTML
- Gatsby scripts, stylesheet, page data for the home page and all 15 articles, icons, sitemaps, and manifest
- Images referenced by the articles, stored under `static/` at their original site paths
- `_redirects` rules for all 15 original article routes, with and without trailing slashes

The image URL check found no missing files among the 405 unique article image sources. Responsive image sets and links to larger variants were reduced to the captured local image size so the snapshot does not depend on the old host for images. The live response identified Netlify (`Server: Netlify`, `Cache-Status: Netlify Edge`).

Netlify is configured to publish this directory directly, bypassing the retired WordPress source. The original site’s service integrations and form behavior have not been reproduced.
