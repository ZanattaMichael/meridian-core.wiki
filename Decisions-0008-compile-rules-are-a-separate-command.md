<!-- Generated from docs/decisions/0008-compile-rules-are-a-separate-command.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0008-compile-rules-are-a-separate-command.html">Read this page on the documentation site</a></p>

# `compile`, `plan` and `apply` do not run compile rules

| | |
|---|---|
| Area | Compile rules |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 64 |
| Where it shows | [Compile rules reference](Reference-Compile-rules) |

## Context

Compile rules check the layers of a hierarchy. `compile`, `plan` and `apply` read documents, not a hierarchy.

## The choice

The rules run only in `meridian rules check`. A pipeline calls it before compiling. The three commands will run the rules once they read a hierarchy themselves, in the data phase of the language expansion.

## Alternatives

Have every command read the hierarchy and run the rules now.
