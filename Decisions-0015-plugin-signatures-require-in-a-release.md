<!-- Generated from docs/decisions/0015-plugin-signatures-require-in-a-release.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0015-plugin-signatures-require-in-a-release.html">Read this page on the documentation site</a></p>

# Plugin signatures default to `require` in a release and `off` from source

| | |
|---|---|
| Area | Releases |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 61 |
| Where it shows | [CLI reference](Reference-Cli), [plugin signatures](Reference-Plugin-signatures) |

## Context

A released `meridian` and one built from source have different users: one runs plugins it downloaded, the other plugins it just built.

## The choice

`--plugin-signatures` defaults to `require` in a released build and `off` in one built from source. Either can be set the other way.

## Alternatives

`warn` everywhere, or `require` everywhere with a signing step in the developer loop.
