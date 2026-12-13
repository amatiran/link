# Amatiran Link Hub (`https://link.amatiran.net/`)

Static link hub for **Amatiran** styled in Style M (`mascot-screencast`), built for GitHub Pages with custom domain `link.amatiran.net`.

## Files
- `index.html`: Self-contained landing page with YouTube, Instagram, TikTok, and Facebook links, copy/share buttons, and Open Graph metadata.
- `404.html`: Custom fallback page linking back to `https://link.amatiran.net/`.
- `favicon.svg`: Square vector favicon.
- `og-image.png`: `1200x630` social share preview card.
- `CNAME`: Contains `link.amatiran.net` for GitHub Pages custom domain binding.
- `.nojekyll`: Disables Jekyll processing so static assets deploy as-is.

## DNS Configuration (`amatiran.net`)
At your DNS provider (Cloudflare, Namecheap, etc.), add a `CNAME` record for the `link` subdomain:

| Type | Name / Host | Target / Value | Proxy / TTL |
| --- | --- | --- | --- |
| `CNAME` | `link` | `<github-username>.github.io` | DNS only during GitHub TLS verification |

*(Wait for DNS propagation before enabling Enforce HTTPS on GitHub Pages.)*

## Deployment Options on GitHub Pages

### Option 1: Dedicated Repository (Simplest)
1. Create a GitHub repository (for example, `link-amatiran`).
2. Copy everything inside `sites/link/` into the root of that repository and push to `main`.
3. In GitHub, open **Settings -> Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` and folder `/ (root)`
4. Confirm **Custom domain** shows `link.amatiran.net` (loaded from `CNAME`), wait for the DNS check to pass, and enable **Enforce HTTPS**.

### Option 2: GitHub Actions Subfolder Deploy (From This Repo)
If you host directly from this repository on GitHub Pages, set **Settings -> Pages -> Source** to **GitHub Actions** and add a workflow that uploads `./sites/link` with `actions/upload-pages-artifact` and deploys via `actions/deploy-pages`.

## Updating Links or Regenerating `og-image.png`
- Edit links or captions directly in `index.html`.
- If you update the name, links, or visual card, regenerate `og-image.png` (`1200x630`) so social share previews stay in sync.
