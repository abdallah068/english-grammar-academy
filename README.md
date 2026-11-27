# English Grammar Academy — Version 2.0

An interactive, colourful, game-inspired grammar website built with **plain HTML, CSS and JavaScript**. No build process, subscription, API key or database is required.

## Included

- Colourful dashboard, sidebar navigation and responsive mobile layout.
- Present Continuous lesson split into **five chapters**, with explanations in English, Arabic and Dutch.
- Interactive sentence simulator with an animated timeline.
- Daily quiz, mastery exam (90% target), wrong-answer notebook and limited XP rewards.
- Pronunciation audio via the browser Speech Synthesis API (listen and repeat; no automatic pronunciation scoring).
- Daily missions, streak, achievements, lesson progress and saved writing.
- Browser `localStorage` persistence. It is device/browser-specific and can be lost if browser data is cleared.
- Future lesson topics shown as **coming later**, not yet implemented.

## Run locally

Either open `index.html` or run a static server:

```sh
python -m http.server 8000
```

Open `http://localhost:8000/` (or the correct subfolder path).

## Deploy using GitHub Pages

1. Upload `index.html`, `style.css`, `app.js`, and `.nojekyll` to the **repository root**. Do not upload the ZIP file itself.
2. Under repository **Settings → Pages**, select **Deploy from a branch**.
3. Choose **main** and **/(root)**, then Save.
4. For the `abdallah068/english-grammar-academy` repository, the expected URL is `https://abdallah068.github.io/english-grammar-academy/` after GitHub Pages publishes the site.

## Limitations

This is a front-end-only educational prototype. There is no login, cloud sync, microphone grading, AI writing correction or server-side validation. Google Fonts is an optional enhancement; the site falls back to system fonts offline. The learning plan intentionally remains focused on **Present Continuous**.
