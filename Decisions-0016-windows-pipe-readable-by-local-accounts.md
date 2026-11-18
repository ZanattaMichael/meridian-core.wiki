<!-- Generated from docs/decisions/0016-windows-pipe-readable-by-local-accounts.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0016-windows-pipe-readable-by-local-accounts.html">Read this page on the documentation site</a></p>

# The Windows named pipe can be opened for reading by any local account

| | |
|---|---|
| Area | Releases |
| Status | **proposed**: made during the work and merged, not yet accepted or changed by the owner |
| Made in | PR 61 |
| Where it shows | [Windows quickstart](Quickstart-Windows) |

## Context

A plugin listens on a named pipe. Its access control decides who can send a request and who can see one.

## The choice

Only the user's own account, administrators and the system can write, so no other account can send a plugin a request. Another local account can still open the pipe for reading.

## Alternatives

Deny every other account, at the cost of a stricter descriptor that some tools cannot open.
