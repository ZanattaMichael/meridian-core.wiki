<!-- Generated from docs/decisions/0012-one-version-of-a-module-per-project.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0012-one-version-of-a-module-per-project.html">Read this page on the documentation site</a></p>

# One version of each module per project

| | |
|---|---|
| Area | Modules |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 62 |
| Where it shows | [Modules: version resolution](Reference-Modules) |

## Context

Two modules may require the same module at different versions.

## The choice

One version serves the whole project, chosen to satisfy every requirement. Two requirements that cannot be satisfied by one version fail the install.

## Alternatives

Several versions side by side, as Cargo allows for different major versions.
