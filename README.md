# Froggin — Releases

Signed, notarized builds of **Froggin**, the hands-free meeting recorder for macOS:
it detects when your online meeting starts, records system audio + your mic in the
background, stops when the meeting ends, and transcribes everything **on your Mac**
with speaker labels. Nothing leaves your machine unless you add a cloud key in Settings.

**Requirements:** Apple Silicon Mac (M-series), macOS 14 or newer.

## Install

1. Download the latest `Froggin-<version>.dmg` from
   [**Releases**](https://github.com/Valaris-Studio/froggin-releases/releases/latest).
2. Open it, drag **Froggin** into **Applications**, launch it from there.
3. First launch walks you through setup — expect, in order:
   - **Microphone** — click Allow.
   - **Screen Recording** — macOS has no popup for this one; the wizard deep-links you
     to System Settings. Turn Froggin on, then relaunch when asked. (This is how macOS
     gates *system-audio* capture — Froggin never captures your screen image.)
   - **Calendar** (optional) — lets Froggin name recordings after events.
   - **Model download** — a few hundred MB, one time; needs internet.
4. **One more prompt comes later:** the first time Froggin detects a meeting it asks to
   control **Chrome**. Click **Allow** — that's how hands-free Google Meet detection
   works. If you declined: System Settings → Privacy & Security → **Automation** →
   Froggin → enable your browser.

## Day-to-day

Join a Google Meet in a Chromium browser (Chrome/Edge/Brave/Arc) and do nothing —
Froggin records and the transcript appears in the Library when the meeting ends.
Playback has Both/Me/Them tracks; click any word to jump the audio.

## Updates

The app checks this repo's `appcast.xml` and shows an in-app banner when a new
version is out — click through, download, drag-install.

## Reporting problems

Note the version from the Home screen footer (e.g. `Froggin 0.1.0 build c36215e`),
grab `~/Library/Application Support/com.froggin.app/logs/froggin.log`, and send both
with what you expected vs. saw to the Froggin channel.

*No source code lives in this repository — it only hosts release assets.*
