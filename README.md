# Tivaro Apps — Studio Website

Static website (pure HTML, CSS, JS — no build step).

## Pages
| Route | File |
|---|---|
| `/` | `index.html` |
| `/apps` | `apps/index.html` |
| `/about` | `about/index.html` |
| `/support` | `support/index.html` |
| `/privacy-policy` | `privacy-policy/index.html` |
| `/terms-of-use` | `terms-of-use/index.html` |
| 404 | `404.html` |

Shared styles: `assets/css/style.css` · Shared script: `assets/js/main.js` (mobile menu, year, scroll effects — all content works without JS).

## Run locally
Links use root paths (`/apps/`), so serve the folder with any static server:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Deploy
Upload the folder to any HTTPS static host (Vercel, Netlify, Cloudflare Pages, GitHub Pages with a custom domain). Folder-based `index.html` files give clean URLs; `404.html` is picked up by most hosts.

## Before going live
- Confirm the legal operator and governing jurisdiction, then review the Privacy Policy and Terms of Use.
- Name the actual hosting provider in the Privacy Policy (section 5) and check its log retention.
- Header and footer are repeated in every page — update all files when changing navigation.
