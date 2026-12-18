# Jingjie's Portfolio

A static personal portfolio site — plain HTML/CSS/JS, no build step, no CI
pipeline, no framework. Hosted on GitHub Pages directly from the repo.

## Project structure

```
.
├── index.html
├── assets/
│   ├── css/styles.css
│   ├── js/main.js
│   └── img/
├── .gitignore
└── README.md
```

## Going live on GitHub Pages

1. Push this repo to GitHub (if not already):
   ```bash
   git add -A
   git commit -m "Simplify site, remove CI pipeline"
   git push
   ```

2. On GitHub: **Settings → Pages → Build and deployment → Source** →
   select **Deploy from a branch**, branch **main**, folder **/ (root)**.

3. GitHub builds and serves the site directly — no workflow file, no
   Actions run, nothing to maintain. It's live within a minute or two at
   `https://<your-username>.github.io/<repo-name>/` (or
   `https://<your-username>.github.io/` if the repo is named
   `<your-username>.github.io`).

That's the whole setup. Any future push to `main` updates the live site
automatically — GitHub Pages watches the branch itself, no extra config
needed.

## Local development

No build step — just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8080
```

## Custom domain later

Add a `CNAME` file at the repo root containing just the domain name, point
a DNS `CNAME` record at `<your-username>.github.io`, then set the custom
domain under Settings → Pages.
