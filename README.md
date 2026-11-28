# js-VEGA.github.io

Personal homepage of Jinseong Im, live at <https://js-vega.github.io/>.

A one-page static site (plain HTML and CSS, no build step) with About, Education, Projects, Experience, Honors & Awards and Contact sections. It was made for the SWE2021 Open Source Software Practice assignment.

## Files

| File | Purpose |
|---|---|
| `index.html` | The page and all of its content |
| `style.css` | Styles, with light and dark themes and a phone-sized layout |
| `404.html` | Page shown for unknown URLs |
| `favicon.svg` | Browser tab icon |
| `og.png` | Preview image shown when the link is shared in a messenger |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Run locally

```bash
git clone https://github.com/js-VEGA/js-VEGA.github.io.git
cd js-VEGA.github.io
python3 -m http.server 8000
```

Open <http://localhost:8000>. No install step is needed.

## Edit the content

- Text and links: edit `index.html`. Each section is a `<section id="...">` block.
- Colors and layout: edit the variables at the top of `style.css`.
- Commit and push to `main`; GitHub Pages redeploys automatically (check the Actions tab for a green check).

## Deploy settings

Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.

## Contributing

Issues are welcome for broken links, layout problems, accessibility and missing features. The personal content (introduction, education, projects) is the owner's own, so please open an issue instead of a pull request for anything there.
