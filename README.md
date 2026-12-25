# Vindas Surf Report

Built from the shared core (`Shared Core/core/`) plus the Vindas Surf Report theme (`Vindas Surf School/theme/`). Change the core or the theme and rebuild with `python3 build.py "Vindas Surf School"` from `Shared Core`; don't edit these files by hand.

- Customer app: this folder. Upload everything here to the repo `vindas-surf-guide`; Cloudflare Pages (connected to the repo, no build command) publishes each push.
- Owner app: `admin/`, served at `/admin/`. It posts the one promotion by saving `promo.json` in the separate repo `vindas-promo` through the GitHub API, using a fine-grained key limited to that repo only (Contents: read and write). The key is entered once on the owner's phone and never stored in either repo. It cannot change this app.

Forecast: Open-Meteo.com (CC BY 4.0). Fonts under the SIL Open Font License (see fonts/).
