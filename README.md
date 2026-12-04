# Sanjay N — Personal Portfolio

A clean, responsive, bright-theme single-page portfolio built with pure HTML, CSS, and JavaScript, ready to deploy on **GitHub Pages**.

## Files

- `index.html` — Single-page portfolio structure and content
- `styles.css` — Bright minimal styling and responsive layout
- `script.js` — Mobile navigation, email copy button, scroll reveal, and active section highlighting
- `.nojekyll` — Ensures GitHub Pages serves static assets directly without Jekyll processing

## Adding Your Profile Photo

1. Add your photo file (for example, `photo.jpg`) into this folder.
2. In `index.html`, locate `#photoFrame` and replace the `.photo-placeholder-inner` block with:
   ```html
   <img src="photo.jpg" alt="Sanjay N" />
   ```

## Deploying to GitHub Pages (`github.com/Sanjay-N797`)

### Option A: User Site (`https://sanjay-n797.github.io`)
1. Create a public repository on GitHub named **`Sanjay-N797.github.io`** under `https://github.com/Sanjay-N797`.
2. Push this local repository to GitHub:
   ```bash
   git remote add origin https://github.com/Sanjay-N797/Sanjay-N797.github.io.git
   git push -u origin main
   ```
3. In GitHub, go to **Settings → Pages** and confirm **Deploy from a branch** (`main` / `/(root)`).
4. Your site will go live at `https://sanjay-n797.github.io/`.

### Option B: Project Site (e.g. `portfolio`)
1. Create a public repository named **`portfolio`** under `https://github.com/Sanjay-N797`.
2. Push this local repository:
   ```bash
   git remote add origin https://github.com/Sanjay-N797/portfolio.git
   git push -u origin main
   ```
3. Go to **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/(root)`, and save.
4. Your site will go live at `https://sanjay-n797.github.io/portfolio/`.

