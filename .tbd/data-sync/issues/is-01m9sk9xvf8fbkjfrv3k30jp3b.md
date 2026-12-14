---
type: is
id: is-01m9sk9xvf8fbkjfrv3k30jp3b
title: Make repeat status reflect decision and preserved-output reuse checks
kind: bug
status: in_progress
priority: 2
version: 2
delegate: codex@kams-macbook-pro.local
labels: []
dependencies: []
hold: null
hold_until: null
created_at: 2026-12-14T06:19:40.779Z
updated_at: 2026-12-14T06:19:53.174Z
started_at: 2026-12-14T06:19:53.173Z
---
The status and dependency projections can expose a changed preserved output that run-process refuses to reuse. Reproduce with a changed but valid output, fix the shared check, preserve downstream invalidation, and test the recovery path.
