# remeder.app

The website of Remeder, a medicine reminder app, served by GitHub Pages at
https://remeder.app (the `CNAME` file).

- `index.html` — the home page: what Remeder is, links to its policies, and
  how to reach us.
- `privacy/` — the privacy policy, https://remeder.app/privacy/. Authored
  here since 17 December 2026 (it lived in `FC4b/remeder-privacy` before).
- `terms/` and `delete-account/` — the terms of service and the account
  deletion page Play links to. Their source is `docs/legal/` in the app's
  repository: edit there, copy here.
- `invite/` and `404.html` — what a shared-care invitation link
  (`/invite/<code>`) shows in a browser: how to accept it in the app. GitHub
  Pages answers `/invite/<code>` with `404.html`, which shows the invitation
  for such a path and "Page not found" for any other.
- `app-ads.txt` — AdMob's line for the app, read from the root of the
  website named in the Google Play listing.
- `remeder-mark.png`, `favicon.png`, `icon-192.png` — copies of the app's
  generated brand mark and web icons (`assets/brand/remeder-mark.png`,
  `web/favicon.png`, `web/icons/Icon-192.png` in the app's repository,
  made by `tool/generate_brand_assets.py`). Re-copy them from there after a
  re-brand; never edit them here.

The old addresses under https://fc4b.github.io/remeder-privacy/ forward
here, because builds before 1.14.0 (30) link to them.
