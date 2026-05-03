---
type: issue
feature: <feature-slug>
lane: android
status: ready
wave: <0..N>
estimate: <Xm>
blocked-by: []   # or list of "[[NN-other-issue]]" wikilinks
tags:
  - inception/issue
  - lane/android
  - feature/<feature-slug>
  - status/ready
  - wave/<0..N>
---

# [Android] <one-line title>

**Lane:** Android
**PRD section:** <link or heading>
**API contract section:** <endpoint(s) consumed, if any>

## Why

<1–3 sentences — what user-visible outcome this enables, or why this is a needed step toward one>

## Implementation steps

Numbered, concrete. An executing agent should follow these in order without judgment calls.

1. <file or location> — <specific change>
2. <file or location> — <specific change>
3. …

## Files to touch

- `path/to/file.kt` — create / modify / delete
- …

## Acceptance criteria

Observable, testable. The test for this slice is part of acceptance — do not split it into a trailing issue.

- [ ] <observable behavior 1>
- [ ] Unit test: <specific test name and assertion>
- [ ] Build still compiles; no regressions on adjacent screens (manual smoke)

## Blocked by

- <list issues this depends on, or "nothing — independently grabbable">

## Notes

- <implementation hints, references, gotchas — keep brief>
