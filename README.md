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

## Promo videos

Videos live in `assets/videos/`. The promo files already include their own device mockups, so they sit in a clean rounded `.promo-frame` rather than another phone or TV bezel. Add the `media-screen` class and data attributes, then copy the inner link from the SplitFlap example in `index.html`:

```html
<div class="promo-frame media-screen"
     data-video="assets/videos/fur-promo.mp4"
     data-poster="assets/videos/fur-promo-poster.jpg"
     data-video-title="Fur promo"
     data-video-orientation="portrait">
  <a class="video-open" href="assets/videos/fur-promo.mp4" aria-label="Play the Fur promo video with sound">
    <img class="video-poster" src="assets/videos/fur-promo-poster.jpg" alt="" loading="lazy">
    <span class="video-play" aria-hidden="true">…play icon…</span>
    <span class="video-hint" aria-hidden="true">Watch with sound</span>
  </a>
</div>
```

- Use `.promo-frame.promo-landscape` for 16:9 videos, and `.promo-frame` for 9:16 portrait videos. Leave out `data-video-orientation` for landscape videos.
- The inline video only downloads when the frame is near the viewport. It plays muted on a loop and pauses when offscreen.
- With `prefers-reduced-motion`, nothing autoplays; visitors see the poster and a play button.
- Clicking opens a lightbox player with sound and controls.
- Without JavaScript, the link opens the MP4 directly.

## Files

- `index.html` — page markup, styles, and scripts
- `assets/` — profile photos and the seven app icons
- `assets/videos/` — promo videos and poster images
- `IDEAS.md` — implemented features and future improvement ideas
- `.gitignore` — ignores `.DS_Store`
