<!-- Generated from docs/decisions/0010-group-paths-are-case-sensitive.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0010-group-paths-are-case-sensitive.html">Read this page on the documentation site</a></p>

# Group and layer paths are case-sensitive

| | |
|---|---|
| Area | Compile rules |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 64 |
| Where it shows | [Compile rules reference](Reference-Compile-rules), [compared with DscPipelineRunner](Reference-Compile-rules#from-dscpipelinerunner) |

## Context

DscPipelineRunner, which the rules are modelled on, compares paths without regard to case. Meridian runs on Linux, where file names are case-sensitive.

## The choice

Paths and keys are compared exactly, including case. A rule that must ignore case says `ignoreCase: true`.

## Alternatives

Compare without regard to case everywhere, as DscPipelineRunner does.
