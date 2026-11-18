<!-- Generated from docs/decisions/0005-packer-is-infrastructure-as-code.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0005-packer-is-infrastructure-as-code.html">Read this page on the documentation site</a></p>

# Packer sits under infrastructure as code

| | |
|---|---|
| Area | Categories |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 27 |
| Where it shows | [Packer](Targets-Packer), [capability model](Concepts-Capability-model) |

## Context

There are four plugin categories. Packer builds images, which is none of them.

## The choice

Packer takes an Infrastructure document and is listed under infrastructure as code, the nearest category, so that a document for it looks like one for Terraform.

## Alternatives

Add an image-building category with its own document kind.
