# Rhythm & Melody Practice

A free practice generator for teachers: rhythm practice and melody (staff, two-line and dot) practice, with a slideshow, printing, and saved bookmarks.

Everything runs in the browser. There is no server and no account.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `rhythm-practice`). Public is fine for GitHub Pages.
2. Upload these files to the repository root: `index.html`, `.nojekyll`, `README.md`.
   Or, from a terminal in this folder:

   ```
   git init -b main
   git add .
   git commit -m "Add practice site"
   git remote add origin https://github.com/YOUR-USERNAME/rhythm-practice.git
   git push -u origin main
   ```

3. On GitHub, open the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then **Save**.
5. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/rhythm-practice/`.

## Updating the site

Replace `index.html` with a new version and commit it. GitHub Pages republishes automatically.

## Notes

- Bookmarks and settings are saved in each browser (local storage). They do not move between computers. Use the same browser on the same computer, or see the transfer feature (not included yet).
