---
type: Reference
description: Design decisions evident in the code and AGENTS.md.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Patch codec-detection APIs, not the player UI. AGENTS.md says not to revert to UI clicking.
- One file, zero dependencies, `@grant none`, no UI or hotkeys.
- Run at `document-start` so patches exist before the player starts.
- Broad `@match https://www.youtube.com/*` is intentional.
- Install steps live in the shared guide (chirag127/userscript-install-guide); link it, do not copy.
- When YouTube adds a new codec surface, patch it and bump `@version`.
- Keep `youtube-force-h264-userscript.user.js` as a byte-identical update alias (decided 2026-12-10). Deleting or renaming it would stop updates for installs made before 2026-12-04. Every change to the script goes to both files in the same commit.
