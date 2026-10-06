# santanu-das.github.io

Personal site for Santanu Das, PhD, Founder, CEO & CTO of Syntar AI Inc.

## Publish on GitHub Pages (about 5 minutes)

1. GitHub usernames can't contain dots, so `Santanu.Das.github.io` isn't possible. Pick a username such as `santanu-das`.
2. Create a public repository named exactly `<username>.github.io`.
3. Upload every file in this folder to the repository root (including `.nojekyll`).
4. In the repo: Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
5. The site goes live at `https://<username>.github.io/` within a few minutes.

If your username is not `santanu-das`, replace `santanu-das` in `index.html`, `robots.txt` and `sitemap.xml`:

    grep -rl santanu-das . | xargs sed -i 's/santanu-das/<username>/g'

## Files

- `index.html`: the whole page (CSS inline, no build step, no JavaScript)
- `santanu.jpg`: black-and-white headshot, 600 x 600 px, background removed
- `fonts/`: Caladea and Carlito, free metric-compatible versions of Cambria and Calibri, self-hosted. Visitors with Microsoft fonts installed see Cambria and Calibri; everyone else sees these, with identical letter widths.
- `og-image.png`: 1200 x 630 share image for LinkedIn and X previews
- `robots.txt`, `sitemap.xml`, `404.html`, `.nojekyll`

## After publishing

- Test the share preview with LinkedIn Post Inspector: https://www.linkedin.com/post-inspector/
- Add the URL to your LinkedIn Contact info.
