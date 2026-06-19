# Codex Editing Instructions

Use this file when a future Codex session edits or customizes this HyperFrames project.

## Project Goal

This project is a reusable tutorial video template for exporting data from a ChatGPT EDU workspace. Keep it easy for another school, department, or workspace owner to customize.

## Required Skills

Use the HyperFrames skills before editing:

- `hyperframes:hyperframes` for composition and animation rules.
- `hyperframes:hyperframes-cli` for preview, validation, snapshots, and rendering.

## File Map

- `index.html`: single source of truth for the video.
- `DESIGN.md`: visual identity and style constraints.
- `assets/`: all local media used by `index.html`.
- `renders/`: local render output directory. Rendered MP4 files are reproducible and ignored by git by default.

Do not reference files outside this project folder from `index.html`. If a new media file is needed, copy it into `assets/` first.

## Design Rules

- Keep the look mostly white with CalState red accents.
- Use vector HTML/CSS/SVG, not screenshot bitmaps.
- Keep the UI sparse and procedural.
- Lower-third instructions should stay short.
- Do not add decorative line art, busy backgrounds, or extra explanatory paragraphs.
- Keep the ending as a solid red card unless the user asks otherwise.

## Timing Rules

- Root composition duration is `44` seconds.
- The background audio is clipped to `data-duration="44"`.
- If you change total runtime, update:
  - root `data-duration`
  - `<audio data-duration>`
  - any final render filename or README note if needed.
- Preserve click target timing unless the user asks for pacing changes.

## Common Edit Patterns

### Start A Campus Customization

1. Read `README.md`, `CODEX.md`, and `DESIGN.md`.
2. Confirm the requested campus name, logo file, primary color, and any copy changes.
3. Copy any new logo, music, or icon file into `assets/`.
4. Update paths, colors, labels, and `DESIGN.md`.
5. Run `npm run check`.
6. Render only after validation passes.

### Replace Branding

1. Put new logo files in `assets/`.
2. Update image `src` or CSS `mask` URLs in `index.html`.
3. Update brand text labels like `ChatGPT EDU` only where the user requests it.
4. Update `DESIGN.md` colors and notes.
5. Replace both lowercase and uppercase hex variants when changing the main red, for example `#c91235`, `#C91235`, and any related CalState red values.

### Replace Icons

1. Put SVG icons in `assets/`.
2. For monochrome icons, prefer CSS masks with `background: #c91235` or white.
3. For logos that must preserve their internal shapes, use `<img>`.

### Change Tutorial Text

1. Edit the visible text in `index.html`.
2. Keep lower-third sentences short enough to fit in one line when possible.
3. Run a snapshot at the relevant timestamp if text length changes.

### Render

Use:

```bash
npm run check
npm run render -- --output renders/calstate-export-tutorial-with-music.mp4
```

After rendering, verify streams:

```bash
ffprobe -v error -show_entries format=duration:stream=index,codec_type,codec_name,duration -of json renders/calstate-export-tutorial-with-music.mp4
```

## Validation Expectations

`npm run check` should finish with `0 layout issues`.

Existing warnings about GSAP timeline edit blocking, composition size, and hidden text contrast are acceptable unless the user specifically asks to eliminate warnings.

## Git Hygiene

Commit only the self-contained project files. Do not commit:

- `.debug-screens/`
- `.waveform-cache/`
- `snapshots/`
- rendered MP4 files unless the user explicitly asks to publish a render
- parent directory files from `/Users/matt/Documents/Daily`

If publishing, initialize or use a git repo from this project folder, not the parent Daily folder.
