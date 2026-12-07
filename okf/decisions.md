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
