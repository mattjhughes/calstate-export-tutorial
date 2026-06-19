# CalState ChatGPT EDU Export Tutorial Video

This repository contains a customizable 44 second tutorial video that shows students how to export their data from a ChatGPT EDU workspace.

As the export feature rolls out to students across the California State University system, campuses may want a short, clear, engaging way to explain the process. This project gives administrators a ready-to-adapt video template instead of starting from scratch. The default version uses CSU red, a CSU opening mark, ChatGPT EDU interface mockups, simple cursor clicks, and concise lower-third instructions.

The video is built with [HyperFrames](https://www.hyperframes.dev/), which means the source is editable HTML, CSS, SVG, and GSAP animation. It does not rely on screenshot bitmaps. A campus can update the logo, colors, wording, icons, music, and ending message while keeping the same export workflow.

## Who This Is For

This is meant for campus administrators, communications teams, IT teams, instructional technology staff, and AI program leads who need student-facing guidance for ChatGPT EDU data export.

You do not need to be a video editor to customize it. The intended workflow is to use Codex with the HyperFrames plugin/skill installed, give Codex your campus branding details, and let Codex make the source edits, validate the layout, and render a new MP4.

## What The Video Covers

The current video walks through this student workflow:

1. Open ChatGPT EDU settings.
2. Go to Data controls.
3. Choose Export data.
4. Confirm the export request.
5. Reauthenticate to verify the workspace identity.
6. Confirm the final export prompt.
7. Watch for email confirmation and allow time for processing.

The opening explains why a student may need this: graduating, transferring, or otherwise moving on, while taking their ChatGPT data with them.

## Repository Contents

- `index.html` - The editable HyperFrames video composition.
- `assets/` - Local logos, icons, OpenAI mark, and background music.
- `DESIGN.md` - Visual style guide for the current CSU version.
- `CODEX.md` - Instructions specifically for Codex or another coding agent editing this project.
- `renders/` - Local output folder for rendered MP4 files. Rendered videos are not committed by default.
- `package.json` - Convenience commands for previewing, checking, and rendering.

## Customizing With Codex

Recommended setup:

1. Clone or download this repository.
2. Open the folder in Codex.
3. Make sure the HyperFrames plugin or HyperFrames skills are available in Codex.
4. Add your campus logo, brand guide, colors, or replacement music to `assets/`.
5. Ask Codex to read `README.md`, `CODEX.md`, and `DESIGN.md` before editing.
6. Ask Codex to customize the video for your campus.
7. Have Codex run the validation command.
8. Have Codex render the final MP4.

Example prompt to give Codex:

```text
Read README.md, CODEX.md, and DESIGN.md first. Customize this HyperFrames tutorial for [Campus Name]. Use assets/[logo filename] as the campus logo, change the accent color to #[hex color], update the visible campus/platform labels to [preferred label], keep the same export workflow, run npm run check, and render the final MP4.
```

If your campus has formal brand requirements, include the exact hex colors, logo rules, font preferences, and any required wording.

## What You Can Change

Common campus-level changes:

- Replace the CSU logo with a campus logo.
- Change CSU red to your campus primary color.
- Update visible text such as `ChatGPT EDU`, lower-third instructions, or outro copy.
- Swap the music track.
- Change the final message.
- Adjust wording for local support, help desk, or student communications language.

The source is intentionally self-contained. Any new media should be placed in `assets/` so another person can clone the repo and still have everything needed.

## Campus Branding Checklist

Before asking Codex to customize the video, gather:

- Campus name exactly as it should appear on screen.
- Official logo file, preferably SVG or transparent PNG.
- Primary accent color as a hex value.
- Secondary colors, if required.
- Preferred font guidance, if applicable.
- Any accessibility, legal, privacy, or support wording that must appear.
- Any preferred final message, such as a help desk link or campus AI program name.

Most of the current red styling uses `#c91235` or `#C91235` in `index.html` and `DESIGN.md`. Ask Codex to replace both forms when changing the theme.

## Local Requirements

- Node.js 22 or newer.
- FFmpeg available on `PATH`.
- Chrome or the browser runtime used by HyperFrames.
- Codex with the HyperFrames plugin/skills if you want guided editing.

The commands use `npx --yes hyperframes@0.6.99`, so no local package install is required.

## Preview

```bash
npm run dev
```

Open the HyperFrames Studio URL printed by the command. If you are editing in Codex, use the Studio URL rather than opening `index.html` directly.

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
npm run render -- --output renders/<campus-name>-chatgpt-export.mp4
```

The default composition runtime is 44 seconds. The background audio file in `assets/` is also about 44 seconds and is included with `data-volume="0.35"`.

## Notes For Editors

- Safe to edit: text labels, lower-third instructions, logo paths, SVG icons, color values, background audio, outro text, and render filename.
- Be careful with: GSAP timeline timings and cursor positions. If these change, run snapshots around the affected click.
- Avoid: adding screenshot bitmaps, linking to files outside the repo, or storing campus-only assets outside `assets/`.

The original screenshots were used only as visual references. The final composition is recreated using HTML, CSS, SVG assets, and GSAP.
