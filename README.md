# gpccli.dev

Documentation site for [`gpc`](https://github.com/leszko11/google-play-console-cli).

This repo publishes a GitHub Pages site with:

- install instructions
- quickstart examples
- a command reference snapshot
- a comparison page

## Local Preview

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

## Publish

Pushes to `main` build and deploy the site with GitHub Pages.
