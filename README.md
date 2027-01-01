# Cordoval AI Browser website

Static marketing and download website for Cordoval AI Browser, deployed at https://browser.cordoval.co.uk.

## What is here

- `index.html`: product overview, features, developer notes, downloads, beta warning, quick start and privacy summary.
- `licence.html`: the full MIT licence.
- `disclaimer.html`: the beta disclaimer.
- `third-party.html`: third-party notices.
- `privacy.html`: privacy for the website and the app.
- `terms.html`: terms for the website and the app.
- `styles.css`: shared styles and self-hosted Outfit font faces.
- `assets/`: logos, app icon, Outfit font files and the font licence.

All pages share the same header and footer and use relative links, so the site works on any host.

## Deployment

The site is plain static HTML, CSS and assets. There is no build step. Deploy the folder to Vercel as a static site.

Vercel serves the files directly. No `vercel.json` is required.

## Local preview

Run a local static server from this folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Fonts

Outfit is self-hosted from `assets/` and is licensed under the SIL Open Font License 1.1. The licence text is in `assets/fonts-OFL.txt`.

## Licence

The website content is part of the Cordoval AI Browser project. Cordoval AI Browser is released under the MIT licence. See `licence.html`.
