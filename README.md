# Osama Talat — App Portfolio

Static portfolio site for Osama Talat, an independent full-stack app developer (mobile apps, backend, web apps and admin panels, and store publishing). The site is a single `index.html` file with embedded CSS and JavaScript, plus an `assets/` folder for profile photos and app icons. It uses a light theme by default with an optional dark mode toggle. Animations are written in vanilla CSS and JavaScript, with no libraries. They respect `prefers-reduced-motion`, and all content stays visible if JavaScript is off.

No frameworks and no build step. Open `index.html` in a browser, or serve the folder with any static host.

## Publish on GitHub Pages

1. Create a GitHub repository and add these files to the default branch (`index.html`, `assets/`, `README.md`, `IDEAS.md`, and `.gitignore`).
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the default branch and the `/ (root)` folder, then save.
5. Wait for GitHub to publish the site. If the repo is named `your-username.github.io`, the URL is `https://your-username.github.io/`. For a project repo, it is `https://your-username.github.io/your-repo-name/`.

All asset paths in `index.html` are relative, so the site works both when opened as a local file and when hosted under a GitHub Pages subpath.

## Files

- `index.html` — page markup, styles, and scripts
- `assets/` — profile photos and the six app icons
- `IDEAS.md` — implemented features and future improvement ideas
- `.gitignore` — ignores `.DS_Store`
