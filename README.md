# Avionyz Media Kit 2026 (HTML/CSS)

13 slides, each a fixed 1920x1080 section, built in plain HTML + CSS (no build step).

## Run
Open `index.html` in Chrome. Slides scale to fit the window.

## Export to PDF
Chrome → Print → Save as PDF → Margins: None, tick "Background graphics".
Each slide prints as one 1920x1080 page.

## Edit
- Text: edit directly in `index.html` (each slide is marked with a `<!-- n. NAME -->` comment).
- Colours: the `:root` variables at the top of the `<style>` block (`--navy`, `--blue`, `--ice`).
- Images: everything is in `assets/` — replace a file with one of the same name.
- Logo: currently a text logo (`.logo`). Swap it for the real file with
  `<img src="assets/logo.svg" class="logo" alt="Avionyz">`.
- Slides 5–8 use the event creatives as flat images (`partner-frankfurt.jpg`,
  `partners-istanbul.jpg`, `partners-bengaluru-dragale.jpg`, `moderator-frankfurt.jpg`).
