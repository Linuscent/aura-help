---
title: Portfolio
description: Review workspace-wide dependency insights and portfolio metrics across releases.
sidebar:
  order: 6
---
The **Portfolio** view provides dependency insights aggregated across the active
workspace scope.

Open it from **Advanced → Portfolio** in the left navigation. An active
workspace is required.

## Current snapshot

The **Current snapshot** section shows current totals across unarchived
releases in the active workspace that have available metrics. Totals are not
filtered by any time range.

Eight metrics are shown:

- Releases with current metrics
- Components
- Vulnerabilities
- Critical
- High
- Medium
- Vulnerable components
- Risk score

**Releases with current metrics** counts releases that have current metrics and
shows how many of the workspace's unarchived releases those totals cover. It
is not a count of completed analyses.

Totals are sums across releases with available metrics, not counts of distinct
items: the same component or vulnerability can count more than once across
releases. A value that isn't available is shown as unavailable, not as zero.

When some releases' metrics can't be loaded, totals include only releases with
available metrics and a notice reports how many releases were excluded.

## Trends

The **Trends** section shows history for the selected time range: **7 days**,
**30 days**, or **90 days** (default **30 days**). The range affects trend
history only; it does not change the current snapshot.

Select one metric to plot at a time: **Vulnerabilities**, **Critical**, or
**Components**.

**Show as table** lists all three metrics for every recorded date. Dates are
shown in UTC; only dates with recorded metrics are shown.

## Scope and prerequisites

The portfolio reflects the active workspace. Metrics are aggregated across
unarchived releases in that workspace; archived releases are not included.

If there are no unarchived releases, or no release has current metrics yet, no
current metrics are shown.

## Related articles

- [Products and releases](/products-and-releases/overview/)
- [Releases](/products-and-releases/releases/)
- [Active release monitoring](/products-and-releases/active-release-monitoring/)
- [Understanding Findings](/risks/understanding-findings/)
