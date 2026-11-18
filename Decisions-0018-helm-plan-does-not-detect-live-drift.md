<!-- Generated from docs/decisions/0018-helm-plan-does-not-detect-live-drift.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0018-helm-plan-does-not-detect-live-drift.html">Read this page on the documentation site</a></p>

# Helm's plan does not detect live drift

| | |
|---|---|
| Area | Targets |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 36 |
| Where it shows | [Helm](Targets-Helm) |

## Context

A Helm plan can compare with what Helm last installed, or with what is in the cluster now.

## The choice

The plan compares with Helm's last release. A change made to the cluster behind Helm's back is not seen.

## Alternatives

A server-side dry run against the live objects, which is slower and needs cluster access at plan time.
