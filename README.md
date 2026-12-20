# santanu-das.github.io

Personal site for Santanu Das, Ph.D., Founder, CEO & CTO of Syntar.

Grayscale design using Syntar's type system (Inter, Source Serif 4, IBM Plex Mono), with the solid black dot as the one recurring mark. Content follows Syntar Brand Guidelines v3.2: no unverified figures, an evidence level on every claim, and "Start a free Gapstone Check" as the main call to action.

## Publish on GitHub Pages (about 5 minutes)

1. GitHub usernames can't contain dots, so `Santanu.Das.github.io` isn't possible. Pick a username such as `santanu-das`.
2. Create a public repository named exactly `<username>.github.io`.
3. Upload every file in this folder to the repository root.
4. In the repo: Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
5. The site goes live at `https://<username>.github.io/` within a few minutes.

If your username is not `santanu-das`, replace `santanu-das` in `index.html`, `robots.txt` and `sitemap.xml`:

    grep -rl santanu-das . | xargs sed -i 's/santanu-das/<username>/g'

## Files

- `index.html`: the whole page. CSS inline, no build step. One small script reveals the career drawing on scroll; without JavaScript, or with Reduce Motion on, it simply shows the finished drawing.
- `santanu.jpg`: black-and-white portrait, 600 x 600 px.
- `og-image.png`: 1200 x 630 share image for LinkedIn and X previews.
- `404.html`, `robots.txt`, `sitemap.xml`.

Fonts load from Google Fonts. To avoid that third-party request, self-host the three families and swap the `<link>` for `@font-face` rules.

## Before going live

- The Blog link points to `board.internal.syntar.ai/resources`. Switch it to the public syntar.ai resources page if one exists.
- Test the share preview with LinkedIn Post Inspector: https://www.linkedin.com/post-inspector/
- Add the URL to your LinkedIn Contact info.
