# Rich's Tech Gear

A single-page list of Rich's tech gear — Apple kit, RayNeo glasses, TV boxes and network gear.
Nintendo and vinyl have their own pages.

Live at https://kk544nmsbt-sudo.github.io/tech-gear/ (GitHub Pages, main branch root).

## Handover notes

- Everything is in `index.html`. The gear list is the `GEAR` array in the script —
  add, remove or edit an item there (cat: apple / glasses / tv / network).
- Product pictures are embedded in the page as data URIs in the `PICS` object,
  keyed by each item's `pic` slug, so the page is self-contained.
- On every publish, bump `VERSION` in `index.html` and `version` in `version.json`
  to the same new value (date plus a counter, e.g. 2026-12-28-3). The page checks
  `version.json` on load and reloads itself, so the iPhone Home Screen copy updates.
- Footer has a Share button and an Open in browser link, like Rich's other pages.
- No prices, serial numbers or personal details on the page.
