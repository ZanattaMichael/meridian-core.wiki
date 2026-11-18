<!-- Generated from docs/decisions/0007-containerization-accepts-both-kinds.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0007-containerization-accepts-both-kinds.html">Read this page on the documentation site</a></p>

# Containerization accepts both document kinds

| | |
|---|---|
| Area | Categories |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 30 |
| Where it shows | [Containerization](Reference-Dsl-Containerization), [capability model](Concepts-Capability-model) |

## Context

A container target such as Docker or Podman can be asked to run a service, which reads like a ResourceSet, or to declare a stack, which reads like Infrastructure.

## The choice

The containerization category accepts both kinds, and each target says which it compiles.

## Alternatives

Fix one kind per category, as the other categories do.
