# voctavian.github.io

Personal CV site — **[voctavian.github.io](https://voctavian.github.io)**

Octavian Vacarciuc — Senior Backend Engineer (PHP, Laravel), Chisinau, Moldova. EU citizen.

## Design

The page is a station departure board: each job is a departure row (years, company, role, status), newest first.
Dark is the split-flap board; light is the printed yellow timetable poster. A toggle in the header switches them.

## Stack

None. A single `index.html` with no build step, no dependencies and no framework.
Vanilla CSS and JS; fonts (Barlow, Barlow Condensed) are self-hosted, so the page makes no third-party requests.

```
index.html      the whole site (markup, styles, scripts)
assets/fonts/   Barlow and Barlow Condensed, WOFF2
cv/             downloadable résumé (PDF + plain text)
PRODUCT.md      who the site is for and what it must do
```

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 5173
```

## Notes

- Responsive down to 360px; the board reflows into stacked rows on phones.
- Honours `prefers-reduced-motion`: the split-flap animation is skipped and the board shows settled.
- Board tiles are decorative; screen readers get the plain text of every cell.
- Open Graph tags and schema.org `Person` data for link previews and search engines.

## Previous versions

Earlier designs are kept under the tag `v1-before-redesign` and in git history.

## Contact

[octavian.vacarciuc@gmail.com](mailto:octavian.vacarciuc@gmail.com) · [@MalckolMD](https://t.me/MalckolMD) · [LinkedIn](https://linkedin.com/in/octavian-vacarciuc)
