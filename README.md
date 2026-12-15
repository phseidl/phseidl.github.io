# Philipp Seidl – Personal Academic Website

Static one-page academic homepage hosted on GitHub Pages at [phseidl.github.io](https://phseidl.github.io/).

## Local preview

Open `index.html` directly in a browser, or serve locally:

```sh
python -m http.server 8000
```

## Updating content

All sections (Research, Projects & Collaborations, Highlights, Selected Publications, Career, Awards & Service, Teaching, Talks, and Contact) are pre-rendered directly in `index.html` with zero build step. Publication filtering uses `data-tags` attributes (`med`, `drug`, `meth`) on each list item.
