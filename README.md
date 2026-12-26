# alvinyxz.github.io

Personal academic site for Alvin Zhou, built with Jekyll on GitHub Pages.

- `index.md`, `research.md`, `prospective_students.md`, `personal.md`: page content (Markdown)
- `_data/papers.yml` + `assets/papers/`: paper cards on the Research page
- `_layouts/site.html`: shared header, nav, and footer
- `assets/site.css`: all styling
- `churning.html` + `build.py`: encrypted churning page (see `build.py` for the edit workflow)

Preview locally: `bundle exec jekyll serve` (or any static server after `jekyll build`). Push to `main` to publish.
