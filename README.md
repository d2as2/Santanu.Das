# Santanu.Das

Personal site for Santanu Das, Ph.D., Founder, CEO & CTO of Syntar.

Grayscale design using Syntar's type system (Inter, Source Serif 4, IBM Plex Mono), with the solid black dot as the one recurring mark. Content follows Syntar Brand Guidelines v3.2: no unverified figures, an evidence level on every claim, and "Start a free Gapstone Check" as the main call to action.

## Hosting

Served by GitHub Pages from the `main` branch, root folder, at https://d2as2.github.io/Santanu.Das/. A merge to `main` goes live within a few minutes.

If the site moves (for example to a custom domain), replace `https://d2as2.github.io/Santanu.Das/` in `index.html`, `robots.txt` and `sitemap.xml`, and the `/Santanu.Das/` home link in `404.html`.

## Files

- `index.html`: the whole page. CSS inline, no build step. One small script reveals the career drawing on scroll; without JavaScript, or with Reduce Motion on, it simply shows the finished drawing.
- `santanu.jpg`: black-and-white portrait, 600 x 600 px.
- `og-image.png`: 1200 x 630 share image for LinkedIn and X previews.
- `manifest.webmanifest`, `sw.js`, `icons/`: make the site installable on phones and desktops (home-screen icon, full-screen launch) and readable offline. Pages load from the network first, so updates show at once. When you change `santanu.jpg` or the icons, bump `CACHE` in `sw.js` (e.g. `santanu-v2`).
- `404.html`, `robots.txt`, `sitemap.xml`.

On phones (600 px and narrower) the page switches to its own layout: a compact name row with a small photo, the headline and Gapstone Check button on the first screen, a narrower career drawing, the evidence tags as a list, and a bottom bar with the Gapstone Check once the hero scrolls away. Desktop is unchanged.

Fonts load from Google Fonts. To avoid that third-party request, self-host the three families and swap the `<link>` for `@font-face` rules.

## Before going live

- The Blog link points to `board.internal.syntar.ai/resources`. Switch it to the public syntar.ai resources page if one exists.
- Test the share preview with LinkedIn Post Inspector: https://www.linkedin.com/post-inspector/
- Add the URL to your LinkedIn Contact info.
