<!-- Generated from docs/decisions/0006-cloud-init-is-configuration-management.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0006-cloud-init-is-configuration-management.html">Read this page on the documentation site</a></p>

# cloud-init sits under configuration management

| | |
|---|---|
| Area | Categories |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 33 |
| Where it shows | [cloud-init](Targets-Cloud-init), [capability model](Concepts-Capability-model) |

## Context

cloud-init configures a machine on its first boot, which is bootstrap, not quite configuration management.

## The choice

cloud-init takes a ResourceSet and is listed under configuration management, so the same six resource types compile for it.

## Alternatives

Add a bootstrap category.
