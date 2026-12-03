# CA Tribal Safety — snapshot

Read-only web copy of the CA Tribal Safety monitor: California's Tribal Police Program (AB 134 → AB 31), missing and murdered Indigenous people (MMIP), tribal-land crime and jurisdiction, and the related state and federal laws, programs and data. News collected up to 2 December 2026.

- Static site, no build step. On Cloudflare it deploys as a Worker with `npx wrangler deploy` (settings in `wrangler.jsonc`).
- Public sources only. News is sorted by keywords: nothing in it is verified.
- Search engines are asked not to index it (`noindex` in the page and in `_headers`).
- Date filters count back from the snapshot date (2 December 2026), not from the viewer's today.
- To refresh: run a collection in the local version, then copy `dashboard/data.js` over `data.js` here (and update the date in `index.html`) and upload again.
