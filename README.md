# MyThoughts – Legal Site

Minimal static website hosting the Privacy Policy, Terms of Service, and Support page required for Google Play Store submission and Google OAuth consent screen.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Landing page with links to all legal pages |
| `privacy.html` | Full Privacy Policy (Google Play & OAuth compliant) |
| `terms.html` | Terms of Service |
| `support.html` | Support contact and FAQ |
| `styles.css` | Shared stylesheet (minimal, responsive, no JS) |

## Deploy to GitHub Pages

1. **Create a GitHub repository** (e.g., `mythoughts-legal`).

2. **Push this folder** to the repository:
   ```bash
   cd legal-site
   git init
   git add .
   git commit -m "Initial legal site"
   git remote add origin https://github.com/jalpesh/MyThoughts-legal.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to your repo on GitHub.
   - Navigate to **Settings → Pages**.
   - Under "Source", select **Deploy from a branch**.
   - Branch: `main`, Folder: `/ (root)`.
   - Click **Save**.

4. **Your pages will be live at**:
   - `https://jalpesh.github.io/MyThoughts-legal/`
   - `https://jalpesh.github.io/MyThoughts-legal/privacy.html`
   - `https://jalpesh.github.io/MyThoughts-legal/terms.html`
   - `https://jalpesh.github.io/MyThoughts-legal/support.html`

5. **Use these URLs in**:
   - Google Play Console → Store listing → Privacy Policy URL
   - Google Cloud Console → OAuth consent screen → Privacy Policy link
   - Google Cloud Console → OAuth consent screen → Terms of Service link

## Updating Content

Edit the HTML files directly. Push to `main` and GitHub Pages will re-deploy automatically (typically within 1–2 minutes).

## Design

- No JavaScript, no cookies, no tracking, no external assets.
- System fonts only.
- Mobile-friendly and responsive.
- White background, clean typography.
