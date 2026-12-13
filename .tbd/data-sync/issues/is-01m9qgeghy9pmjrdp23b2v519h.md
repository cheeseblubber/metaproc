---
type: is
id: is-01m9qgeghy9pmjrdp23b2v519h
title: "R2: Invalidate nested loop checkpoints with the task"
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
created_at: 2026-12-13T10:51:16.414Z
updated_at: 2026-12-13T11:00:13.388Z
started_at: 2026-12-13T10:51:34.483Z
closed_at: 2026-12-13T11:00:13.388Z
close_reason: Resolved all four review findings in 8b86666. All targeted checks, make verify and four CI jobs passed on https://github.com/jlevy/metaproc/pull/135.
resolution: null
duplicate_of: null
---
PR 135, run_process.py:2621 and dep_state.py:524. Restart child loops on changed inputs and avoid phantom stale tasks.
