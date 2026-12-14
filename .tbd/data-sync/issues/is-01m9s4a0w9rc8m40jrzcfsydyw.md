---
type: is
id: is-01m9s4a0w9rc8m40jrzcfsydyw
title: Allow a repeated step to preserve iterations and resume its handoff against a fixed deadline
kind: task
status: closed
priority: 1
version: 3
delegate: codex@kams-macbook-pro.local
labels: []
dependencies: []
hold: null
hold_until: null
created_at: 2026-12-14T01:57:35.240Z
updated_at: 2026-12-14T02:12:07.963Z
started_at: 2026-12-14T01:57:57.952Z
closed_at: 2026-12-14T02:12:07.963Z
close_reason: "PR #135 at c8c946e now supports replayable per-iteration handlers, deadline binding and selected file archives. make verify passed with 6,204 tests and 15 skips. All four PR checks passed."
resolution: null
duplicate_of: null
---
Extend the scalar repeat contract with runtime deadline binding, opt-in output snapshots, and a checkpointed after_each code handler. Test recovery and keep downstream consumers on the last validated outputs.
