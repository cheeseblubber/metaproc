---
type: is
id: is-01m9qgegqwhhq9w5cqwkdsntzn
title: "R3: Verify the current attempt owns its repeat decision"
kind: bug
status: closed
priority: 1
version: 3
delegate: codex@kams-macbook-pro.local
labels: []
dependencies: []
parent_id: is-01m9qg8rz0xvq7nyvd0kpnwrzh
hold: null
hold_until: null
created_at: 2026-12-13T10:51:16.603Z
updated_at: 2026-12-13T11:00:13.393Z
started_at: 2026-12-13T10:51:34.635Z
closed_at: 2026-12-13T11:00:13.393Z
close_reason: Resolved all four review findings in 8b86666. All targeted checks, make verify and four CI jobs passed on https://github.com/jlevy/metaproc/pull/135.
resolution: null
duplicate_of: null
---
PR 135, engine/repeat.py:31 and :126. Verify a fresh decision, recheck saved signals, support compressed artifacts.
