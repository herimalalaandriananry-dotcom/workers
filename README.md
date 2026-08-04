# WorkersMG — Site (English)

This folder contains the English version of the WorkersMG static site:

- `index.html` — homepage (categories, featured platform, article grid, newsletter)
- `article-ipweb.html` — IPWeb review (Microtasks category, referral link included)
- `article-socpublic.html` — SocPublic review, featured this month (Microtasks category, referral link included)

## Deploy for free with GitHub Pages (no terminal needed)

1. Go to https://github.com and sign in (or create a free account).
2. Click the **+** button top right → **New repository**.
3. Name it (e.g. `workersmg`), keep it **Public**, then click **Create repository**.
4. On the new repo page, click **Add file → Upload files**.
5. Drag in `index.html`, `article-ipweb.html`, `article-socpublic.html` and `README.md`.
6. Click **Commit changes** at the bottom to confirm the upload.
7. Go to the repo's **Settings** tab → **Pages** (left menu).
8. Under **Build and deployment → Branch**, choose `main` and `/ (root)`, then click **Save**.
9. Wait 1–2 minutes: GitHub will show your public site URL, like:
   `https://YOUR-USERNAME.github.io/workersmg/`

Your WorkersMG site is now live, for free, with HTTPS enabled automatically.

## Updating the site later

To add a new article or edit a page: open the repo on GitHub, click the file you want to change, click the pencil icon (**Edit**), make your changes, then **Commit changes**. The live site updates automatically within a minute or so.

## Optional: deploy via git command line

```bash
git init
git add index.html article-ipweb.html article-socpublic.html README.md
git commit -m "WorkersMG site (English) with IPWeb and SocPublic reviews"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/workersmg.git
git push -u origin main
```

Then enable GitHub Pages as described in step 7 above.
