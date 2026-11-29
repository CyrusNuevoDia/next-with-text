---
"next-with-text": patch
---

Fix `next typegen` on clean checkouts. The command now emits route types without creating the Markdown handler or using stale build manifests to regenerate public files.
