# legal-devoku

Public legal pages for the main **Devoku** app (not Parquet).

Live after GitHub Pages is enabled:
- Home: https://codedlinas.github.io/legal-devoku/
- Privacy: https://codedlinas.github.io/legal-devoku/privacy/
- Support: https://codedlinas.github.io/legal-devoku/support/
- Delete account: https://codedlinas.github.io/legal-devoku/delete-account/

Style matches the existing Parquet pages on [legal.devoku.com](https://legal.devoku.com).

## Enable GitHub Pages
1. Repo **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / folder `/` (root)
4. Save, wait ~1 minute

## Note
You already host Parquet legal docs at `legal.devoku.com` (`codedlinas/devoku-legal`).
This repo is separate on purpose. If you later want one domain, copy the `privacy/`,
`terms/`, etc. folders into `devoku-legal` under something like `/app/` and keep the CNAME.

Company details default to **Coded, UAB** (same as Parquet). Have counsel review before treating as final.
