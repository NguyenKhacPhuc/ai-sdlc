---
type: issue
feature: <feature-slug>
lane: backend
status: ready
wave: <0..N>
estimate: <Xm>
blocked-by: []   # or list of "[[NN-other-issue]]" wikilinks
tags:
  - inception/issue
  - lane/backend
  - feature/<feature-slug>
  - status/ready
  - wave/<0..N>
---

# [BE] <one-line title>

**Lane:** Backend
**PRD section:** <link or heading>
**API contract section:** <endpoint(s) implemented>

## Why

<1–3 sentences — what user-visible outcome this enables, or why this is a needed step toward one. Not "implement endpoint X", but "lets users do Y">

## Implementation steps

Numbered, concrete. An executing agent should follow these in order without judgment calls.

1. <file or location> — <specific change>
2. <file or location> — <specific change>
3. …

## Files to touch

- `path/to/file` — create / modify / delete
- …

## Acceptance criteria

Observable, testable. The test for this slice is part of acceptance — do not split it into a trailing issue.

- [ ] Endpoint `<METHOD path>` returns the response shape in `api-contract.md`
- [ ] Auth enforced per contract
- [ ] Error envelope matches contract for the relevant codes
- [ ] Integration test: <specific test name and assertion>
- [ ] Build still compiles; no regressions

## Blocked by

- <list issues this depends on, or "nothing — independently grabbable">

## Notes

- <implementation hints, references, gotchas — keep brief>
