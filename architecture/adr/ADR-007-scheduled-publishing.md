# ADR-007: Scheduled incremental publishing with full comparison

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-12-26, revised 2026-12-27 for HLD v0.5 |
| **Author** | Anonymous |
| **Project issue** | Not created yet |
| **Deciders** | To be named |
| **Track** | B, Internal Tool (proposed, to confirm) |
| **HLD** | [Vesper Knowledge Hub](../HLD-vesper-knowledge-hub.md) |

## Context

Approved knowledge must reach agents within a reasonable time, and removed knowledge must disappear. Near-real-time updates aren't required; roughly hourly is acceptable. The sync into Runtime is reported to use force-push-style updates, which can remove the commit a comparison starts from.

## Options

| Option | Pros | Cons |
|---|---|---|
| Scheduled, changed files only | Simple; recovers on the next run; low cost when idle | Up to an hour of delay |
| Event-driven | Fast | Missed events go unnoticed; more parts to operate |
| Full rebuild every time | Always consistent | Unnecessary processing |

## Decision and rationale

Publish about once an hour, processing only changes since the last published commit. Regularly compare the full source with the published copy to catch anything missed. If the previous commit no longer exists, run the full comparison.

Two failures are treated differently:

- **Failed publish:** the last good version keeps serving.
- **Content that must be withdrawn now:** block access for all consumers first, then remove the page, confirm by query that it is gone, and restore service.

## Consequences

- Freshness is measured as the gap between approved and indexed commits, not by whether the job ran.
- A completed sync doesn't prove removal. A documented safeguard can skip deletions when a large share of pages is removed at once.
- Copies in agent sessions, logs, S3 versions and Git history need their own handling.
- Each page names the sources it depends on. A change there opens a review issue and never rewrites the page. A change in behavior that leaves the source's interface untouched can go unnoticed.

## Follow-ups

- Set the interval and maximum removal time in the LLD.
- Confirm that runners can reach the publishing target.
- The publisher must start each sync itself, because the built-in schedules are daily or slower. Include that permission in the LLD.

## History

- v0.5: separated ordinary failures from urgent withdrawal, and defined what triggers a review.
- v0.4: previous text in `archive/v0.4/adr`.
