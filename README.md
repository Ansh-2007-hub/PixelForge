# PixelForge

Solo studio portfolio — Ansh. Code that ships. Design that lands.

## Deploy to GitHub Pages

This is a fully static site (no build step), so Pages serves it directly from the repo.

### 1. Create the repo & push

```bash
git init
git add index.html style.css main.js background.mp4 .gitignore README.md
git commit -m "Initial commit — PixelForge portfolio"
git branch -M main
git remote add origin https://github.com/Ansh-2007-hub/<REPO-NAME>.git
git push -u origin main
```

Replace `<REPO-NAME>` with the repo you create on GitHub (e.g. `pixelforge` or `Ansh-2007-hub.github.io`).

- A **project repo** (any name) → site lives at `https://Ansh-2007-hub.github.io/<REPO-NAME>/`
- A repo named exactly **`Ansh-2007-hub.github.io`** → site lives at `https://Ansh-2007-hub.github.io/` (cleaner if you'll add a custom domain later)

### 2. Turn on Pages

On GitHub: repo → **Settings → Pages** → under *Build and deployment*:

- **Source**: `Deploy from a branch`
- **Branch**: `main` / `(root)`
- **Save**

Wait ~1 minute, then visit your URL.

### 3. (Optional) Custom domain

After your domain is registered, add a `CNAME` file containing `yourdomain.com` and point DNS at GitHub (see the `CNAME` + DNS steps in this project's chat history).

## Notes

- `background.mp4` is ~1 MB — well under GitHub's 100 MB per-file limit.
- All asset paths are relative, so the site works from any sub-path.
