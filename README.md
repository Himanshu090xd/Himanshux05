# INKBOARD X — Smart Teaching Whiteboard & Studio (v1.0)

INKBOARD X is a cross-platform interactive digital whiteboard and teaching studio built with **React, TypeScript, Vite, Tailwind CSS, HTML5 Canvas 2D, Pointer Events API, IndexedDB, PDF.js, jsPDF, and MediaRecorder**.

## Features
- **Infinite-Style World-Coordinate Canvas**: Smooth zoom around pointer, two-finger touch pan & zoom, DPR-aware crisp rendering, `requestAnimationFrame` loop, coalesced pointer events, and stylus pressure support.
- **Professional Drawing Toolkit**: Pen (presets & pressure), Pencil, Highlighter, Stroke/Object Eraser, Fading Laser Pointer, Selection & Lasso (move, resize, rotate, group/ungroup), 11 Shapes + Smart Shape Recognition, Rich Text Boxes, Sticky Notes, and Image Upload.
- **Mathematics & Science Studio**: Interactive Virtual Ruler (with snap-to-edge line drawing), Protractor (with degree measurement), Compass (with radius control & arc drawing), Coordinate Graph Plotter (`sin(x)`, `x^2`, etc.), Editable Mathematical Tables, and Equation/Formula Boxes.
- **PDF Classroom**: Import local PDFs via PDF.js, navigate pages, annotate over PDFs, add extra pages, and export multipage PDFs via jsPDF.
- **Lesson Recording Studio**: Record board visuals + microphone audio via MediaRecorder with real elapsed timer, pause/resume, segment playback, and download.
- **Local-First Persistence & Export**: Debounced IndexedDB auto-save (`Saving...` / `Saved` / `Save failed`), PNG/JPG/PDF export, and `.inkboard` native project export/import.
- **Bilingual UI**: Instant English / Hindi (`EN` / `हिन्दी`) toggle.

## Setup & Running Locally

```bash
npm install
npm run dev
```

To build for production:

```bash
npm run build
npm run preview
```
