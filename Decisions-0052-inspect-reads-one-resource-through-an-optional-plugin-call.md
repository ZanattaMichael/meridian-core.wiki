<!-- Generated from docs/decisions/0052-inspect-reads-one-resource-through-an-optional-plugin-call.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0052-inspect-reads-one-resource-through-an-optional-plugin-call.html">Read this page on the documentation site</a></p>

# `meridian inspect` reads one resource through an optional plugin call

| | |
|---|---|
| Area | Runs |
| Status | **proposed**: made during the work, not yet accepted or changed by the owner |
| Made in | the pull request "`meridian inspect`, part 1" (issue 222) |
| Where it shows | [the `meridian` command](Reference-Cli#inspect), [`--output json`](Reference-Cli-json#inspect), [Troubleshooting a failed run](Operations-Troubleshooting#meridian-inspect), [the MCP server](Tooling-Mcp-server), [Writing a plugin](Contributing-Writing-a-plugin), [the capability matrix](Reference-Capability-matrix) |

## The choice

- **An optional `Runner.Inspect` call**, declared by `Describe.inspects` (protocol 2,
  ignored by a side that predates it). It takes the context, the artifact, the resource id
  and the endpoint, and returns `found`, `actual`, `in_desired_state` (yes, no, unknown)
  and the native `command`. Read only by contract.
- **The core compares, the plugin reads.** `desired` is `state` and the params as compiled;
  the core lists the properties that differ. Text read back equals a number or boolean
  (`"80"` is `80`). A property the tool did not report is `not-reported`, never a
  difference.
- **Secrets are never compared or shown.** A param holding a secret is `sensitive`: desired
  prints `(sensitive)`, and `actual` and `command` are masked as tool output is.
- **One step, compiled as drift compiles it**: imports from earlier steps come from their
  tools' outputs. No lock, no run record, no apply. The plugin is sent the step's secrets
  and credential, because reading a machine needs them.
- **The endpoint is the step's own.** `--endpoint` must name it; reading another machine
  waits for a step that configures more than one.
- **A target that cannot inspect is refused** with the general rule `unsupported-inspect`.
- **`diagnose` suggests it** for a failure that names a resource.
- **The MCP tool is opt-in** (`--allow-inspect`), as it runs the real tool.
- **Exit 0 whatever the tool reads**: a difference is the answer, not a failure.

## Status

Proposed.
