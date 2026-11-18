<!-- Generated from docs/decisions/0003-editors-treat-every-when-as-true.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0003-editors-treat-every-when-as-true.html">Read this page on the documentation site</a></p>

# With no data given, editors treat every `when` as true

| | |
|---|---|
| Area | Language |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 73 |
| Where it shows | [Language server](Tooling-Language-server) |

## Context

`fmt`, `lint` and the language server check a document without the data a run would supply, so a `when` cannot be decided.

## The choice

Every `when` is treated as true, so every resource and edge is checked as if present. A `when` that interpolates values is checked against the data given, when any is.

## Alternatives

Treat an undecidable `when` as false, or refuse to check without data.
