# Xolve Screen Recorder

A single-page, browser-based screen recorder by XolveKart. Open the page, pick what to capture, and record your screen — no install and no upload; everything is processed locally in your browser.

## What it records

Using the browser's screen-capture picker, it records:

- **Entire Screen**
- **Application Window**
- **Browser Tab**

The capture request includes audio (`audio: true` in the capture constraints). Recording is done with `MediaRecorder` and saved as a **WebM** video (`video/webm; codecs=vp9`), downloaded as `xolve-recording-<timestamp>.webm`.

## How to use

1. Open `index.html` in your browser.
2. Choose the recording source (Entire Screen, Application Window or Browser Tab).
3. Pick a video quality and frame rate (see Settings below).
4. Click **Start Recording** and choose what to share in the browser's capture dialog. A recording indicator and a running `MM:SS` timer appear, and the captured screen shows in the live preview area.
5. Click **Stop Recording** when you are done — the finished recording appears in the preview.
6. Click **Save Recording** to download the `.webm` file to your device.

## Settings

- **Record (source)** — Entire Screen / Application Window / Browser Tab
- **Video Quality** — High (1080p) / Medium (720p) / Low (480p)
- **Frame Rate** — 60 fps / 30 fps / 15 fps

## Privacy

As stated in the in-app Privacy Policy: the recorder does not collect, store or transmit any personal data. Recordings are processed locally in your browser, held temporarily in browser memory during the session, and downloaded directly to your device when you save them. No specific browser requirements are stated in the file — it relies on the browser supporting `getDisplayMedia` and `MediaRecorder`.

## Tech stack

- A single self-contained HTML file (`index.html`) — HTML, CSS and JavaScript in one file, no build step
- Dark UI with a purple accent (`#7c3aed`)
- Font Awesome 6.4.0 icons via CDN

## How to run

No build step or server is needed:

1. Clone or download this repository.
2. Open `index.html` in your browser.
3. Grant screen-recording permission when the browser asks.
