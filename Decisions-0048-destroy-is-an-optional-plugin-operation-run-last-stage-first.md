<!-- Generated from docs/decisions/0048-destroy-is-an-optional-plugin-operation-run-last-stage-first.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0048-destroy-is-an-optional-plugin-operation-run-last-stage-first.html">Read this page on the documentation site</a></p>

# `destroy` is an optional plugin operation, run last stage first

| | |
|---|---|
| Area | Orchestrator |
| Status | **proposed**: made during the work, not yet accepted or changed by the owner |
| Made in | the pull request "`meridian destroy`: remove what was applied (issue 127, part 1)" |
| Where it shows | [Destroying what was applied](Operations-Destroying), [the `meridian` command](Reference-Cli#destroy), the Terraform and OpenTofu target pages, [Writing a plugin](Contributing-Writing-a-plugin) |

## Context

Plugins could plan and apply but not remove what they made. The lifecycle lab (#234) ends
every environment with a teardown, and a rollback of a first apply had nothing to call.

## The choice

- **An optional runner operation.** `Runner::destroys`, `plan_destroy` and `destroy`
  (protocol: `DescribeResponse.destroys`, `PlanRequest.destroy`, `Runner.Destroy`, streamed
  like `Apply`). The host asks only a plugin that declares it.
- **The tool's destroy, not Meridian's.** The plugin runs what its tool does
  (`terraform plan -destroy` then that plan applied). Meridian keeps no resource state.
- **Reverse order.** Stages run last first, so a ResourceSet goes before the Infrastructure
  whose output names its host, and that output is still readable.
- **A target that cannot destroy is kept, not failed.** Configuration management tools keep
  no record of what they made; their host goes with the Infrastructure that made it. A
  stage never applied is kept too. That example no longer covers the configuration
  management targets: [decision
  0061](Decisions-0061-a-configuration-management-target-destroys-by-applying-the-inverse) gave the
  six of them a destroy that applies the inverse of their own artifact, and [decision
  0062](Decisions-0062-a-configuration-management-document-stores-its-teardown-beside-it-and-destroy-runs-it)
  made each of those documents store that teardown beside itself, for `destroy` to run.
- **Forgotten on success.** The stage's run-state entry is removed, so `drift` reports it
  never applied. On failure it stays, so `destroy` can be run again.
- **Asked for.** A terminal prompt, or `--yes`; refused with no terminal or with JSON output.
- **No policy, resume or saved plan yet.** Refused rather than silently ignored.

## Alternatives

- `apply` of an empty artifact. Rejected: CM targets would converge nothing and report
  success, and IaC tools would still need their own destroy semantics (providers, backends).
- Failing a destroy on a target that cannot destroy. Rejected: a workflow with one
  Terraform and one Ansible stage could never be torn down.
