---
type: Reference
description: Local commands for this repo with healthy output.
tags: [commands, checks]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check

```sh
node --check youtube-force-h264.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07. Checks syntax only.

## Copies match

```sh
cmp youtube-force-h264.user.js youtube-force-h264-userscript.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-10. The second file is an update alias and must stay identical.

## Live check (manual)

Install the script, open YouTube, open the DevTools console. Healthy output:

```text
[yt-force-h264] patched 3 codec-surface(s) — YouTube will now prefer H.264.
```

[GUESS] N is 3 in Chromium browsers that expose all three APIs. In Stats for nerds, `codecs:` should show `avc1` and `mp4a`. Not run here.
