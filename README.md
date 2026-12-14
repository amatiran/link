# Amatiran Link Hub (`https://link.amatiran.net/`)

Frameless static link hub for **Amatiran** styled in Style M (`mascot-screencast`), built for GitHub Pages with custom domain `link.amatiran.net`.

## Files
- `index.html`: Self-contained landing page with hero mascot, social links (YouTube, Instagram, TikTok, Facebook), auto-updating latest YouTube landscape video embed, copy/share buttons, and Open Graph metadata (`title: "Amatiran"`).
- `404.html`: Matching frameless fallback page linking back to `https://link.amatiran.net/`.
- `favicon.svg`: Square vector favicon.
- `og-image.png`: `1200x630` frameless social share preview card.
- `CNAME`: Contains `link.amatiran.net` for GitHub Pages custom domain binding.
- `.nojekyll`: Disables Jekyll processing so static assets deploy as-is.

## Auto-Updating Latest Landscape Video Embed
`index.html` embeds YouTube's system-generated long-form uploads playlist (`UULF` prefix, which excludes Shorts and live streams and always plays the newest landscape upload first):
- **Channel ID (`@amatiran_net`):** `UCjDsSUOwzHHZI2orG1K02Rw`
- **Long-Form Playlist ID:** `UULFjDsSUOwzHHZI2orG1K02Rw`
- **Embed URL:** `https://www.youtube.com/embed/videoseries?list=UULFjDsSUOwzHHZI2orG1K02Rw&rel=0` (with `referrerpolicy="strict-origin-when-cross-origin"`).

## DNS Configuration (`amatiran.net`)
At your DNS provider (Cloudflare, Namecheap, etc.), add a `CNAME` record for the `link` subdomain:

| Type | Name / Host | Target / Value | Proxy / TTL |
| --- | --- | --- | --- |
| `CNAME` | `link` | `amatiran.github.io` | DNS only during GitHub TLS verification |

*(Wait for DNS propagation before enabling Enforce HTTPS on GitHub Pages.)*

## Deployment Options on GitHub Pages

### Option 1: Dedicated Repository (Simplest)
1. Push everything inside `sites/link/` as the root of your GitHub repository (`main` branch).
2. In GitHub, open **Settings -> Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` and folder `/ (root)`
3. Confirm **Custom domain** shows `link.amatiran.net` (loaded from `CNAME`), wait for the DNS check and TLS provisioning, then enable **Enforce HTTPS**.

### Option 2: GitHub Actions Subfolder Deploy (From This Repo)
If you host directly from this repository on GitHub Pages, set **Settings -> Pages -> Source** to **GitHub Actions** and add a workflow that uploads `./sites/link` with `actions/upload-pages-artifact` and deploys via `actions/deploy-pages`.

## Updating Links or Regenerating `og-image.png`
- Edit links or copy directly in `index.html`.
- If you update branding, links, or hero copy, regenerate `og-image.png` (`1200x630`) so social share previews stay in sync.
