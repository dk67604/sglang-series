# Publish to GitHub Pages (then import to Medium)

This repo is a **static website** (HTML + SVG). It’s perfect for **GitHub Pages** and for **Medium → “Import a story”**.

## GitHub Pages (recommended: GitHub Actions)

This repo includes a workflow at `.github/workflows/pages.yml` that publishes the contents of the repository root.

### 1) Create a GitHub repo

- Create a new repo on GitHub (example name: `sglang-learning-series`)
- Keep it **public** (recommended for easy sharing / Medium import)

### 2) Push this folder to GitHub

From this directory:

```bash
cd /home/quantumnode/code_vault/sglang-series
git init
git add .
git commit -m "Publish static site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

If you prefer SSH instead of HTTPS:

```bash
git remote add origin git@github.com:YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 3) Enable GitHub Pages

On GitHub: **Repo → Settings → Pages**

- **Source**: “GitHub Actions”

Then go to **Repo → Actions**, open the latest **Deploy static site to GitHub Pages** run, and wait for it to complete.

After ~1–3 minutes GitHub will show your site URL:

- Project site: `https://YOUR_USERNAME.github.io/YOUR_REPO/`

## URLs you’ll use

- **Index**: `https://YOUR_USERNAME.github.io/YOUR_REPO/`
- **Part 1**: `https://YOUR_USERNAME.github.io/YOUR_REPO/sglang_part1.html`
- **Part 2**: `https://YOUR_USERNAME.github.io/YOUR_REPO/sglang_part2.html`

## Import to Medium

On Medium:

- Go to **Write**
- Choose **Import a story**
- Paste **Part 1** (or **Part 2**) GitHub Pages URL
- Medium will import the content into an editable draft

Tip: Import the **part page** URL (not the index) for best results.
