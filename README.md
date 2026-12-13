# Does a Finer Curvature Map Make Newton–Muon Faster?

Research blog post for 16:960:588:01 Data Mining, Rutgers University, Fall 2026 (Group 10, Haolin Jiang). The whole post is `index.html`, with figures in `figures/` and the KaTeX math renderer in `assets/katex/`. It needs no build step.

## Before publishing

Check that the descriptions of the curvature variants (Section 2.2) and of the one-step gain (Section 2.4) match what you actually computed.

## Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `newton-muon-curvature`.
2. Upload everything in this folder (`index.html`, `figures/`, `assets/`, `.nojekyll`, `README.md`) to the root of the `main` branch.
   - Web upload: **Add file → Upload files**, then drag in the folder's contents.
   - Or from a terminal:
     ```bash
     git init && git add . && git commit -m "Research blog post"
     git branch -M main
     git remote add origin https://github.com/<your-username>/newton-muon-curvature.git
     git push -u origin main
     ```
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the post is live at `https://<your-username>.github.io/newton-muon-curvature/`. Submit that link.

To preview locally, open `index.html` in a browser.
