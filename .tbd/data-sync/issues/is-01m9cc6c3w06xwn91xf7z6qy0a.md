---
type: is
id: is-01m9cc6c3w06xwn91xf7z6qy0a
title: Support last-successful scalar output recovery on partial resume
kind: feature
status: closed
priority: 2
version: 6
assignee: codex@kams-macbook-pro.local
labels: []
dependencies: []
created_at: 2026-12-09T03:05:16.668Z
updated_at: 2026-12-09T05:37:15.308Z
closed_at: 2026-12-09T05:37:15.308Z
close_reason: Updated jlevy/metaproc#134 at b1b6089. Automatic SHA-256 and latest-only retention for scalar file outputs, opt-in recovery verified across six separate CLI launches. All four CI checks passed.
---

## Notes

Reopened: Follow-up for PR #134: automatically checksum and retain only the last successful version of each supported file. Keep input fallback opt-in.
