# Valentines Website

This folder contains a small static Valentines website. To view it locally:

Option 1 — Open in browser
- Open `index.html` in your browser (double-click or use "Open File").

Option 2 — Local server (recommended)
- Using Python 3:

```bash
cd Valentines
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Enjoy! 💌

---

## Deploy to GitHub Pages

1. Create a new GitHub repository (for example `Valentines`) and copy the repo URL.
2. From this folder, run:

```bash
git init
git add .
git commit -m "Initial Valentines site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```

3. The included GitHub Actions workflow (`.github/workflows/gh-pages.yml`) will run on push and publish the repository root to the `gh-pages` branch. GitHub Pages will then serve the site from the `gh-pages` branch (check your repository's Pages settings if needed).

Notes:
- Replace `https://github.com/<your-username>/<repo>.git` with your repository URL.
- Actions use the built-in `GITHUB_TOKEN`, no extra secrets required.
- If you prefer to serve from a `docs/` folder or a different branch, update the workflow's `publish_dir` or action settings.
