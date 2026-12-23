# Jay Vaishnav | Designer + AI Specialist

Static website. No build, package manager, API keys or environment variables required.

## Publish with GitHub Pages
1. Create a public GitHub repository (for example, `jay-portfolio`).
2. Upload the **contents** of this folder to the repository root on `main`. Keep `media/` intact. `index.html` must be at the top level. Commit the upload.
3. Under **Settings → Pages → Build and deployment**, choose **Deploy from a branch**. Select **main** and **/ (root)**, then **Save**.
4. Open **Settings → Pages** after deployment to find the live link. Check the home page, contact links and videos on a phone.

Preview locally by opening `index.html`, or run `python3 -m http.server 8000` from this folder. All artwork and video files are local. Bricolage Grotesque and Inter load from Google Fonts, with system fallbacks.

## Edit
- `index.html`: title, description, fonts and site entry point
- `site.js`: copy, project order, interactive galleries and inline SVG icons
- `style.css`: colors, typography, layouts and animations
- `media/`: portfolio artwork, portrait, posters and videos. Keep filenames and capitalization unchanged when replacing files.
- `.nojekyll`: tells Pages to serve static files directly. This plain HTML site also works if your upload skips this hidden file.

Publishing makes the displayed contact information and media public. Original portfolio work is not licensed for reuse.
