---
type: is
id: is-01m9sk9xvf8fbkjfrv3k30jp3b
title: Make repeat status reflect decision and preserved-output reuse checks
kind: bug
status: closed
priority: 2
version: 3
delegate: codex@kams-macbook-pro.local
labels: []
dependencies: []
hold: null
hold_until: null
created_at: 2026-12-14T06:19:40.779Z
updated_at: 2026-12-14T06:39:55.072Z
started_at: 2026-12-14T06:19:53.173Z
closed_at: 2026-12-14T06:39:55.072Z
close_reason: Aligned resume, status, dependency and portable output checks for changed decisions and preserved bytes. Added copied-run and downstream invalidation coverage. make verify passed 6205 tests with 15 skipped and all four PR checks passed on b2795a2.
resolution: null
duplicate_of: null
---
The status and dependency projections can expose a changed preserved output that run-process refuses to reuse. Reproduce with a changed but valid output, fix the shared check, preserve downstream invalidation, and test the recovery path.
