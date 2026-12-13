# Jingjie's Portfolio

A static personal portfolio site with a real CI/CD pipeline: GitHub Actions
lints and validates every change, and only deploys to GitHub Pages once that
validation has passed on `main`.

## Stack

Plain HTML/CSS/JS — no build step, no framework. Deliberately kept this way
so the pipeline stays fast and the failure modes stay obvious; add a bundler
later if the site grows past this.

## Project structure

```
.
├── index.html
├── assets/
│   ├── css/styles.css
│   ├── js/main.js
│   └── Tng_Jingjie_Resume.pdf
├── .github/workflows/
│   ├── ci.yml      # lint + validate, every push & PR
│   └── cd.yml      # deploy to GitHub Pages, gated on CI success on main
├── .htmlhintrc
└── .stylelintrc.json
```

## The pipeline

```
push (any branch) / PR → main
        │
        ▼
   CI workflow (ci.yml)
   ├── htmlhint   (HTML validity)
   ├── stylelint  (CSS quality)
   └── lychee     (broken link check)
        │
        │  on success, only for pushes to main
        ▼
   CD workflow (cd.yml)
   triggered by workflow_run("CI", conclusion == success)
        │
        ▼
   Deploy to GitHub Pages
```

CI and CD are deliberately two separate workflow files, same as the
`ST0526 CI/CD` module project: CI is the quality gate that runs on
*everything* (every branch, every PR); CD only fires after CI has gone green
on `main`, via a `workflow_run` trigger — so a broken `main` (which
shouldn't happen if branch protection is set up below) can never auto-deploy.

## One-time setup to go live

1. **Create the GitHub repo**
   ```bash
   gh repo create your-username.github.io --public --source=. --remote=origin
   # or, for a project page instead of a user page:
   gh repo create portfolio --public --source=. --remote=origin
   ```
   A repo literally named `<your-username>.github.io` is served at the
   root (`https://<your-username>.github.io/`); any other repo name is
   served at `https://<your-username>.github.io/<repo-name>/`.

2. **Push**
   ```bash
   git add -A
   git commit -m "Initial portfolio site with CI/CD pipeline"
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages via Actions**
   Settings → Pages → Build and deployment → Source → **GitHub Actions**.
   (Do *not* pick "Deploy from a branch" — `cd.yml` deploys via the Pages
   API, not by pushing a `gh-pages` branch.)

4. **Add branch protection on `main`** (this is the part that actually
   enforces "CI must pass before merge," not just a convention):
   Settings → Branches → Add rule for `main` →
   - ✅ Require a pull request before merging
   - ✅ Require status checks to pass before merging → select
     `Lint & validate static site` (the CI job)
   - ✅ Require branches to be up to date before merging

   From here on: work on a branch, open a PR, let CI run, merge once green.
   `main` only ever receives commits that already passed CI, and every
   merge to `main` triggers a deploy.

5. **Confirm the deploy** — after the first merge to `main`, check the
   *Actions* tab for the `CD` run, then open the URL from step 1.

## Local development

No build step — just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8080
# or
npx serve .
```

## Running the same checks CI runs, locally

```bash
npm install --no-save htmlhint stylelint stylelint-config-standard
npx htmlhint "**/*.html" --config .htmlhintrc
npx stylelint "assets/css/**/*.css"
```

## Custom domain later

If you pick up a domain, add a `CNAME` file at the repo root containing just
the domain name, point a `CNAME` DNS record at `<your-username>.github.io`,
then set the custom domain in Settings → Pages.
