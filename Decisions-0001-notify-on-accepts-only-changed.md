<!-- Generated from docs/decisions/0001-notify-on-accepts-only-changed.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0001-notify-on-accepts-only-changed.html">Read this page on the documentation site</a></p>

# A notify's `on` accepts only `changed`

| | |
|---|---|
| Area | Language |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 39 |
| Where it shows | [DSL reference: notifies](Reference-Dsl#notifies) |

## Context

`notifies` carries an optional `on`, the event that fires the notification. The design left room for more than one event.

## The choice

Only `changed` is accepted, and leaving `on` out means the same. Any other word is refused at validation with the accepted list.

## Alternatives

Accept `always` as well, or accept any word and let each target decide.
