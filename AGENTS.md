# youtube-force-h264

Single-file userscript. `youtube-force-h264.user.js` at repo root IS the product. No build, no deps, `@grant none`.

## Method (best method - do not revert to UI clicking)

YouTube's HTML5 player picks codecs by querying:
1. `MediaSource.isTypeSupported()` — MSE codec advertisement
2. `HTMLMediaElement.prototype.canPlayType()` — `<video>`/`<audio>` probe
3. `MediaCapabilities.prototype.decodingInfo()` — modern capability query

This script overrides all three to report VP9/AV1/VP8/Opus as unsupported. The player then falls back to H.264 (avc1) + AAC (mp4a), which decode in software on the CPU — no GPU required.

Blocked codecs: vp8, vp9, vp09, av01, av1, opus.
Allowed codecs: avc1 (H.264), mp4a (AAC).

## Rules

- One file, zero deps, `@grant none`. Runs at `document-start` so the override is in place before the player initialises.
- Broad `@match https://www.youtube.com/*` — intentional; this is a general YouTube codec tool.
- No hotkeys, no UI panel — silent background patch.
- If YouTube changes its codec-detection surface, add it here and bump `@version`.
- `youtube-force-h264-userscript.user.js` is an update alias for installs made before 2026-12-04. Keep it byte-identical to the main file and never delete it. Check with `cmp youtube-force-h264.user.js youtube-force-h264-userscript.user.js`.

## Install docs

Shared guide: https://github.com/chirag127/userscript-install-guide — link it, never duplicate install steps.

## Test

Install the reviewed artifact through the normal approval flow, open YouTube, open DevTools console, look for `[yt-force-h264] patched N codec-surface(s)`. Then play a video and check **Stats for nerds** — `codecs:` should show `avc1`, not `vp09`/`av01`.

## Why this file remains

These rules preserve this script's platform-specific behavior and compatibility boundaries; the collection guide does not define them.

## Local syntax check

Run `node --check youtube-force-h264.user.js` from this repository. This checks syntax, not installed or live-site behavior.
