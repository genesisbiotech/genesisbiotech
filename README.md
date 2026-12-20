# Genesis Biotech website

The new website for [genesisbiotech.net](https://genesisbiotech.net/): a fast, clean static site with no WordPress, plugins or database.

## Pages

| Page | File |
| --- | --- |
| Home | `index.html` |
| About | `about/index.html` |
| Presentation | `about/presentation/index.html` |
| Product applications | `product-applications/index.html` |
| Advantages | `advantages/index.html` |
| Contact | `contact/index.html` |

The page addresses match the old site, so existing links and search results keep working.

## Where things live

- `assets/css/style.css`: all colors, fonts and layout. Brand colors are at the top (`--green`, `--blue`, `--navy`).
- `assets/img/`: all pictures, optimized from the original site.
- `assets/docs/genesis-biotech-presentation.pdf`: the company presentation.
- `assets/fonts/`: Manrope (headings) and Inter (text), self-hosted. Both are free under the SIL Open Font License.

## Preview locally

Open a terminal in this folder and run:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Publish

The site is plain HTML, so any static host works (GitHub Pages, Netlify, Cloudflare Pages, or upload the files to your current host's `public_html` folder).

**GitHub Pages:** Settings → Pages → Source: "Deploy from a branch" → `main` / root. To use genesisbiotech.net, enter it under "Custom domain" and point the domain's DNS to GitHub Pages.
