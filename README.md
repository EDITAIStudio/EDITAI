# EDITAI Studio — prototype v0.1

A local-first browser video editor prototype. It currently supports:
- Importing one browser-supported video file
- Previewing the source video
- Setting trim start/end points
- Adding a title, subtitle, and line-by-line captions
- Creating a preset-based editing plan (not live AI)
- Exporting a single-track WebM with text overlays using browser MediaRecorder

## Run locally

Open `index.html` in a recent desktop browser (Chrome or Edge recommended). No build step or API key is needed.

## Deploy online

This is a static website. You can deploy the folder to a static host such as Netlify. Hosting the website online does not upload or store users' video files: this prototype processes selected footage in the browser tab. Do not add private footage to a public repository.

## Important limitations

- No live Claude connection. Claude Free can help edit the source code, but its chat subscription does not provide an API key for this website.
- The current auto-edit planner uses local presets, not a language model.
- One video track only; no multi-clip timeline, transitions between clips, automatic speech recognition, generated voice-over, or cloud rendering yet.
- Export is WebM, not MP4. Browser codec support varies; Chrome/Edge desktop is recommended for export.
- Long/high-resolution exports can use substantial device memory and battery. Keep the tab open while rendering.

## Suggested next milestones
1. Multi-clip timeline and clip ordering.
2. Separate voice-over and music tracks.
3. Real caption timing from speech recognition.
4. Reusable animated title and lower-third presets.
5. Optional AI integration through a secure backend and a separately billed/authorized model API.
