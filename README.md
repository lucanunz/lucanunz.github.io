# Luca Nunziante

The live [website](https://lucanunz.github.io/) is built from `site/`.
The remaining al-folio source outside that directory is retained for reference.

With Jekyll 4.4.1 installed, run the following to preview the site.

```sh
cd site
jekyll serve --livereload
```

Edit `site/index.html` for publications and `site/stylesheet.css` for styles.
Add Markdown announcements to `site/_news/` with a date in the front matter.

```markdown
---
date: 2026-12-03
---

Our **new paper** is available on the [project page](https://example.org/).
```

Pushing changes under `site/` to `main` rebuilds the website on `gh-pages`.
The design is based on [Jon Barron's website](https://jonbarron.info/).
