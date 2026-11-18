<!-- Generated from docs/decisions/0011-no-central-module-index.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0011-no-central-module-index.html">Read this page on the documentation site</a></p>

# There is no central module index

| | |
|---|---|
| Area | Modules |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 62 |
| Where it shows | [Modules](Reference-Modules), [modules and versioning plan](Plans-Modules-and-versioning#5-open-questions) |

## Context

A module could be found by name in a hosted index, or only by the source a requirement names.

## The choice

A requirement says where the module is: a path, a git repository or an OCI registry. There is no index and no hosted registry. If one is ever wanted it is a hosted service and a decision for the owner.

## Alternatives

A hosted index, as crates.io or the Terraform registry.
