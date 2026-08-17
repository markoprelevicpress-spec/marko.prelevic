# Marko Prelević — personal site

A single-file static site (`index.html`, no build step, no dependencies besides Google Fonts loaded via CDN).

## Publish it with GitHub Pages (free, ~2 minutes)

1. Go to [github.com/new](https://github.com/new) and create a new repository.
   - Name it anything, e.g. `marko-prelevic` (or `<your-username>.github.io` if you want it at the root of your GitHub domain).
   - Keep it **Public** (required for free GitHub Pages).
2. Upload the file:
   - Click **Add file → Upload files** in the new repo.
   - Drag in `index.html` from this folder.
   - Commit the change.
3. Turn on Pages:
   - Go to **Settings → Pages** (left sidebar).
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Branch: `main`, folder: `/ (root)`. Save.
4. Wait ~1 minute, then your site is live at:
   - `https://<your-username>.github.io/<repo-name>/`
   - or `https://<your-username>.github.io/` if you named the repo `<your-username>.github.io`.

## Using a custom domain (optional)

In **Settings → Pages → Custom domain**, enter your domain (e.g. `markoprelevic.rs`) and follow GitHub's DNS instructions (a `CNAME` record pointing to `<your-username>.github.io`).

## Editing later

The whole site is one file — open `index.html` in any text editor, or edit directly on GitHub (pencil icon on the file page) and commit. Pages redeploys automatically within a minute of every commit.
