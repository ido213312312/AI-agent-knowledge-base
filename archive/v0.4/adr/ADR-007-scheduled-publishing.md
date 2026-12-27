# ADR-007: Scheduled incremental publishing with full comparison

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-12-26 |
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

Publish about once an hour, processing only changes since the last published commit. Regularly compare the full source with the index to catch anything missed. If the previous commit no longer exists, run the full comparison. The last good version keeps serving if a run fails.

## Consequences

- Freshness is measured as the gap between approved and indexed commits, not by whether the job ran.
- Urgent removals need a manual trigger.
- Changing code never rewrites a human explanation. It opens a review task.

## Follow-ups

- Set the interval and maximum removal time in the LLD.
- Confirm that runners can reach the publishing target.
