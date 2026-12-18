# amitrambaran.ca

Source for my portfolio site at [amitrambaran.ca](https://amitrambaran.ca).

It's one hand-written HTML page and one stylesheet, with no framework, build step, or dependencies. GitHub Pages serves the files exactly as they are.

## What's here

| Path | What it is |
| --- | --- |
| `index.html` | The whole site |
| `404.html` | The page GitHub Pages shows for missing URLs |
| `css/app.css` | All styles, including print |
| `assets/` | Resume PDF, project screenshots, share image, and SVG favicon |
| `favicon.ico`, `apple-touch-icon.png` | Icons that browsers and apps look for at the root |
| `CNAME`, `robots.txt`, `sitemap.xml` | Custom domain and search engine files |
| `.nojekyll` | Tells GitHub Pages to skip Jekyll and publish the files as-is |

## Updating the site

- **Resume:** replace `assets/amit-rambaran-resume.pdf` and keep the file name, so links that are already out there keep working.
- **Styles:** after editing `css/app.css`, bump the `?v=` date where it's linked in `index.html` and `404.html` so browsers fetch the new file.
- **Content:** update `<lastmod>` in `sitemap.xml`.
- **Share image:** `assets/og-image.png` is 1200x630. After changing it, bump its `?v=` in `index.html` and refresh the preview with LinkedIn's Post Inspector.
- **Email links:** keep `<!--email_off-->` around `mailto:` links. Otherwise Cloudflare rewrites the address, and anything that doesn't run JavaScript sees "[email protected]" instead.

## Checks before publishing

- Lighthouse on mobile and desktop
- axe DevTools with no violations
- A keyboard-only pass through every link
- The layout at 320px wide and at 200% zoom
- Print preview
