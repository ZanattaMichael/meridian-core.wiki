<!-- Generated from docs/decisions/0002-labels-select-documents-only.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0002-labels-select-documents-only.html">Read this page on the documentation site</a></p>

# `metadata.labels` select documents and are not passed to plugins

| | |
|---|---|
| Area | Language |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 39 |
| Where it shows | [Labels and selectors](Reference-Dsl#labels-and-selectors) |

## Context

Labels could be a way of choosing which documents a command runs, or a way of tagging what a plugin writes, or both.

## The choice

Labels are for selection only: `-l` picks the documents whose labels match. A plugin never sees them, so no target writes them into tags or metadata.

## Alternatives

Pass labels to plugins and let a target map them to its own tags.
