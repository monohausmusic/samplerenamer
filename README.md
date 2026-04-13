# SampleRenamer

**A free, browser-based tool for producers and sound designers to rename entire sample libraries in seconds.**

No install. No account. No server. Open `index.html` and go.

---

## Features

- **Multi-library templates** — build multiple naming formats simultaneously, each with its own separator, token order, and BPM style
- **Live preview** — see every renamed filename in real time, colour-coded per library
- **BPM auto-detection** — scans filenames for tempo (50–220 BPM), place it anywhere in the new name or strip it from the original
- **Global Keyword Manager** — add keywords once, use them as tokens across every library
- **Select & Replace** — find and replace text across all files or target specific ones with per-file rules
- **Pattern Detector** — auto-detects chunks from your filenames, mark them to keep, remove, or convert to tokens
- **Export & Download** — get a ZIP with a folder per library, all files renamed and ready
- **Preset save/load** — export your entire setup as JSON and reload it anytime
- **Dark / light mode**
- **Works offline** — everything runs in the browser, nothing leaves your machine

---

## Usage

1. Open `index.html` in Chrome, Firefox, or Safari
2. Drag in your audio files
3. Add a library and build your naming template using tokens
4. Select the libraries you want to export
5. Hit **Export & Download**

That's it.

---

## Live Demo
[samplerenamer.netlify.app](https://samplerenamer.netlify.app)
---

## Tech

Single HTML file. Vanilla JS, no dependencies, no build step. JSZip loaded on demand for export.

---

## License

MIT License — © 2025 MONOHAUS

See [LICENSE](./LICENSE) for details.

---

Made by [MONOHAUS](https://monohausmusic.com)
