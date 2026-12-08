---
description: Export the current Forge artifact to Google Doc or Notion, if those integrations are available.
---

Export the current Forge artifact to Google Doc or Notion.

1. Confirm a Forge artifact exists for this session. If not, tell the user there's nothing to export yet.
2. Check what's actually available in this environment — a Google Drive/Docs integration, a Notion MCP connection, both, or neither.
3. If exactly one is available, use it. If both are available, ask the user which they want. If neither is available, say so plainly and stop — do not treat this as an error, and do not attempt a workaround. The artifact remains the primary output either way.
4. On successful export, share the resulting Google Doc/Notion link with the user.
