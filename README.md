# Jingjie's Portfolio

A static personal portfolio site with a CI/CD pipeline split across two
systems that each do what they're best at: GitHub Actions lints and
validates every change, and Vercel's own git integration handles preview
and production deploys.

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
│   └── ci.yml       # lint + validate, every push & PR
├── vercel.json       # cache headers, clean URLs
├── .htmlhintrc
└── .stylelintrc.json
```

## The pipeline

```
push to a branch / open a PR → main
        │
        ├──────────────────────────────┐
        ▼                              ▼
  GitHub Actions: CI              Vercel: Preview Deployment
  ├── htmlhint  (HTML validity)   builds the branch/PR, posts a
  ├── stylelint (CSS quality)     unique preview URL as a PR check
  └── lychee    (link check)
        │
        │  PR required-status-check: must be green to merge
        ▼
     merge to main
        │
        ▼
  Vercel: Production Deployment
  (auto-triggered by the push to main, no workflow file needed)
```

Two separate systems doing CI and CD on purpose:
- **CI (`ci.yml`)** is the quality gate — pure static analysis, no network
  dependency on Vercel, fast, and it's what branch protection enforces.
- **CD is Vercel's git integration** — it already does exactly what a
  hand-rolled `cd.yml` calling the Vercel CLI would do (build + deploy +
  preview URLs + production promotion on merge), so there's no value in
  re-implementing it in Actions. Re-inventing a CD step Vercel already
  does natively is pipeline debt, not rigor.

## One-time setup to go live

### 1. Push the repo to GitHub

```bash
gh repo create portfolio --public --source=. --remote=origin
git add -A
git commit -m "Initial portfolio site with CI/CD pipeline"
git branch -M main
git push -u origin main
```
(The included commit is already made on `main` — just add the remote and push.)

### 2. Create a Vercel account and import the project

1. Go to [vercel.com](https://vercel.com) → **Sign up** → continue with
   GitHub. This authorizes Vercel's GitHub App.
2. **Add New → Project** → select the `portfolio` repo.
3. Framework preset: **Other** (it's a static site — no build command, no
   output directory override needed; root directory is `.`).
4. Click **Deploy**. First production deploy happens immediately from
   whatever is on `main`.

From this point on, Vercel watches the repo automatically:
- Any push to a **non-main branch**, or any **PR opened against main**,
  gets its own preview deployment with a unique URL, posted as a check on
  the PR/commit.
- Any push/merge to **main** deploys to production at your assigned
  `*.vercel.app` domain (or your custom domain, see below).

### 3. Add branch protection on `main`

Settings (on GitHub) → Branches → Add rule for `main`:
- ✅ Require a pull request before merging
- ✅ Require status checks to pass before merging → select the CI job
  (`Lint & validate static site`) **and** the Vercel check once it has
  run once (it will appear in the list after the first PR)
- ✅ Require branches to be up to date before merging

With this in place, merging to `main` requires both: passing lint/validate
*and* a successful Vercel preview build — so a broken build can't reach
production either.

### 4. Day-to-day workflow

```bash
git checkout -b some-change
# edit files
git push -u origin some-change
# open a PR — CI runs, Vercel posts a preview URL — review, merge
```

## Local development

No build step — just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8080
# or
npx serve .
# or, with the Vercel CLI installed, this also respects vercel.json:
npx vercel dev
```

## Running the same checks CI runs, locally

```bash
npm install --no-save htmlhint stylelint stylelint-config-standard
npx htmlhint "**/*.html" --config .htmlhintrc
npx stylelint "assets/css/**/*.css"
```

## Custom domain

Vercel project → Settings → Domains → add your domain, then follow the DNS
records Vercel shows you (either an `A` record to Vercel's IP, or a
`CNAME` to `cname.vercel-dns.com` for a subdomain). No file changes needed
in this repo for that.
