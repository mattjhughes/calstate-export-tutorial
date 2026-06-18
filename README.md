# CalState ChatGPT EDU Export Tutorial

Self-contained HyperFrames source for a 44 second tutorial video that shows how to export data from a ChatGPT EDU workspace.

The project recreates the UI in vector HTML/CSS. It does not depend on bitmap screenshots. All reusable media is in `assets/`.

## Contents

- `index.html` - HyperFrames composition source.
- `assets/` - CSU logo, Font Awesome SVG icons, OpenAI mark, and the background MP3.
- `DESIGN.md` - Visual style guide for the composition.
- `CODEX.md` - Detailed instructions for Codex agents editing this project.
- `renders/` - Local render output directory. Rendered videos are reproducible and are not committed by default.
- `package.json` - Convenience commands for preview, validation, and rendering.

## Requirements

- Node.js 22 or newer.
- FFmpeg available on `PATH`.
- Chrome or the browser runtime used by HyperFrames.

The commands use `npx --yes hyperframes@0.6.99`, so no local package install is required.

## Preview

```bash
npm run dev
```

Open the HyperFrames Studio URL printed by the command. If you are editing in Codex, prefer the Studio URL over opening `index.html` directly.

## Validate

```bash
npm run check
```

Known non-blocking warnings:

- `gsap_studio_edit_blocked`: expected because the composition is driven by a registered GSAP timeline.
- `composition_file_too_large`: acceptable for this single-file tutorial.
- WCAG contrast warnings can appear for timeline-hidden text because HyperFrames samples text outside its visible beat.

The important check is that there are `0 error(s)` and `0 layout issues`.

## Render

```bash
npm run render -- --output renders/calstate-export-tutorial-with-music.mp4
```

The composition runtime is 44 seconds. The background audio file in `assets/` is also about 44 seconds and is included with `data-volume="0.35"`.

## Common Customizations

- Change institution branding: replace `assets/csu-the-california-state-university-logo-vector.svg`, update the red color variables in `index.html`, and revise `DESIGN.md`.
- Change tutorial copy: edit lower-third `.instruction` text in `index.html`.
- Change UI labels: edit the vector UI rows and dialog text in `index.html`.
- Change background music: replace the MP3 in `assets/` and update the `<audio>` `src` if the filename changes.
- Change the ending: edit `#outro-scene` text and the final timeline block near the bottom of `index.html`.

## Source Notes

The original user-facing screenshots were used only as visual references. The final composition is recreated using HTML, CSS, SVG assets, and GSAP.
