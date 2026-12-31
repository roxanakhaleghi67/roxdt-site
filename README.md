# RoxDT — landing & portfolio site

Static site for **roxdt.tech**, hosted on **GitHub Pages**. Single page, bilingual (Persian/English),
no build step and no external dependencies (no CDN, no fonts, no scripts from third parties).

## Contents
| Path | Purpose |
|---|---|
| `index.html` | The landing page (bilingual FA/EN, RTL/LTR toggle). |
| `assets/img/` | Case-study preview images (owner-owned; no personal data). |
| `CNAME` | Custom domain `roxdt.tech` for GitHub Pages. |
| `.nojekyll` | Serve files as-is (skip Jekyll). |
| `404.html` | Not-found page (works with GitHub Pages). |
| `robots.txt`, `sitemap.xml` | Basic SEO. |

## Publish (do this only after Roxana approves)
1. Create a public repo, e.g. `roxdt-site`.
2. Copy this `site/` folder to the repo root and push to `main`.
3. Repository → Settings → Pages → Source: *Deploy from a branch* → Branch `main` / `/ (root)`.
4. In *Custom domain*, enter `roxdt.tech` and save (this reads the `CNAME` file).
5. Once DNS resolves and the TLS certificate is issued, tick **Enforce HTTPS**.
6. Add the DNS records from `../DEPLOY-DNS.md` in the Parspack panel.

## Privacy
No personal data, phone numbers, emails, keys or tokens belong in this repo. Keep only public,
demo-safe images and the brand name.
