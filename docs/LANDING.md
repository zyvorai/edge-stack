# Landing page and upkeep

Where the landing page lives and what to edit when something changes.

[Back to the README](../README.md)

## Landing page

- **`site/`** — the static landing page (no dependencies, light and dark), deployed by `.github/workflows/pages.yml`. GitHub Pages must use Source = GitHub Actions for it to go live.
- **`index.html`** — the previous single-file landing page, kept unchanged (served only while Pages still uses `main` `/`).

## Updating this repo

| Change | Where |
|---|---|
| Marketing copy / layout | `site/index.html`, `site/site.css` |
| Suite narrative / ports / ownership | `docs/HOW_THEY_FIT.md` |
| Connector wire shapes | `scripts/suite_peers.py` + `scripts/suite_smoke.py` |
| Share cards | `docs/social/` — `./docs/social/build-social-card.sh` |

---
