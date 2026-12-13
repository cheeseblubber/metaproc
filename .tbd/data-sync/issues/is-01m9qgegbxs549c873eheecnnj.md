---
type: is
id: is-01m9qgegbxs549c873eheecnnj
title: "R1: Keep intermediate loop results out of accepted outputs and dependencies"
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
created_at: 2026-12-13T10:51:16.221Z
updated_at: 2026-12-13T11:00:13.381Z
started_at: 2026-12-13T10:51:34.335Z
closed_at: 2026-12-13T11:00:13.381Z
close_reason: Resolved all four review findings in 8b86666. All targeted checks, make verify and four CI jobs passed on https://github.com/jlevy/metaproc/pull/135.
resolution: null
duplicate_of: null
---
PR 135, runtime_projection.py:132 and dep_state.py:325. Only a stopped loop has consumable outputs.
