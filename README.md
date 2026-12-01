# DNAmeFM website

Standalone Sphinx project, using Sphinx Book Theme, MyST Markdown and Sphinx Design.

## Local preview

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
sphinx-autobuild docs _build/html
```

Open http://localhost:8000. Edit Markdown in `docs/` to see live changes.

## Static build

```bash
sphinx-build -W -b html docs _build/html
```

## Before publishing

Review the scientific description, add approved authors, affiliations, contact details and architecture figure. Put images in `docs/_static/`. Do not add unpublished data or private resource URLs. Add external links when resources become public. Hosting and final URL are intentionally not configured yet.
