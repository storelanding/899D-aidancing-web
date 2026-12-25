# AiDancing — website

Static introduction site for **AiDancing** (Android app on Google Play).
Plain HTML + CSS, no build step — deploy the repository root as the site root.

Pages: `index.html` (home) · `policies.html` (Privacy Policy) · `terms.html` (Terms of Use) · `404.html` · `app-ads.txt` · `robots.txt` · `assets/`.

## Deploy on Vercel

1. Vercel → **Add New… → Project** → import this repository.
2. Framework preset: **Other**. Build command: *(empty)*. Output directory: `.`
3. Deploy, then add your domain under **Settings → Domains**.

## Deploy on Cloudflare Pages (alternative)

1. Workers & Pages → **Create → Pages → Connect to Git** → choose this repository.
2. Framework preset: **None**. Build command: *(empty)*. Output directory: `/`
3. Add your domain under **Custom domains**.

## After deploying

- **app-ads.txt** must be reachable at `https://<domain>/app-ads.txt`, and the domain must match the website declared for the developer on the store.
- **Privacy Policy URL** for the store listing: `https://<domain>/policies.html`
- **Data deletion URL** (Google Play → Data safety → delete account/data): `https://<domain>/policies.html#delete-data`
- When the store URL is known, put it in `site.json` (`storeUrl`) and regenerate so the download buttons point at the exact listing.

## Update later

Edit `site.json` (metadata + chosen features/images), then regenerate the pages from the new metadata — keep the structure and style of the current pages.