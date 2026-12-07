---
type: Architecture
description: How the userscript hides VP9/AV1/Opus support so YouTube picks H.264.
tags: [userscript, youtube, codec, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

The script is one IIFE in `youtube-force-h264.user.js`. It runs at `document-start` with `@grant none` and `@noframes` on `www.youtube.com` and `m.youtube.com`.

- `BLOCKED = /(?:vp\d|av01|av1|opus)/i` defines hidden codecs.
- `patch()` wraps `MediaSource.isTypeSupported` (returns `false`) and `HTMLMediaElement.prototype.canPlayType` (returns `""`) for blocked types.
- `MediaCapabilities.prototype.decodingInfo` is wrapped to resolve `{supported: false, smooth: false, powerEfficient: false}` when `cfg.video.codec` is blocked. Audio configs are not checked.
- `boot()` retries every 100 ms, up to about 11 tries, until `MediaSource` or `HTMLMediaElement` exists, then calls `apply()`.
- `apply()` logs `[yt-force-h264] patched N codec-surface(s) — YouTube will now prefer H.264.`
- Patch failures are logged with `console.warn` and skipped.

`youtube-force-h264-userscript.user.js` is a byte-identical copy (checked with `cmp` on 2026-12-07). [GUESS] It is kept for the older file name.
