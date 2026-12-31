# diffmage.dev

The website for [diffmage](https://github.com/martynasjocius/diffmage): diff for controlled agentic engineering.

Plain static files: `index.html`, `style.css`, `favicon.svg`. No build step, no web fonts, no trackers.
The only script is the copy button.

## Preview

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

GitHub Pages serves the `main` branch as it is, at the domain in `CNAME`. Every push updates the site.

## Content

The page shows the idea, the benefits, and how to install and use diffmage. Limits, counts, versions and small
features belong in diffmage's own `README.md`, so the page need not change with every release. When the product
changes, check the install and setup commands, the keys, and the terminal picture.
