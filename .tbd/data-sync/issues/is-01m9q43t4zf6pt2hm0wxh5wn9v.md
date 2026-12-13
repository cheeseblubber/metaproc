---
type: is
id: is-01m9q43t4zf6pt2hm0wxh5wn9v
title: Support resumable bounded repetition for a scalar process step
kind: feature
status: closed
priority: 2
version: 3
labels: []
dependencies: []
created_at: 2026-12-13T07:15:42.879Z
updated_at: 2026-12-13T07:34:22.557Z
closed_at: 2026-12-13T07:34:22.557Z
close_reason: Implemented bounded, resumable repetition for agent and code steps. Local make verify and all four CI checks passed. Opened https://github.com/jlevy/metaproc/pull/135 for review.
---
Repeat successful work sequentially with count and elapsed-time limits, output-driven early completion, and restart-safe accounting. Keep ordinary execution and retries unchanged.
