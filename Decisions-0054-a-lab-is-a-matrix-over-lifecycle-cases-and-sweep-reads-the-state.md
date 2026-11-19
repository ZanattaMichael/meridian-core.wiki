<!-- Generated from docs/decisions/0054-a-lab-is-a-matrix-over-lifecycle-cases-and-sweep-reads-the-state.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/0054-a-lab-is-a-matrix-over-lifecycle-cases-and-sweep-reads-the-state.html">Read this page on the documentation site</a></p>

# A lab is a matrix over lifecycle cases, and sweep reads the state

| | |
|---|---|
| Area | Testing |
| Status | **proposed**: made during the work, not yet accepted or changed by the owner |
| Made in | issue 236, `meridian lab` (part 1) |
| Where it shows | [Running a lab of environments](Operations-Lab), [`meridian lab`](Reference-Cli#lab), [Machine-readable output](Reference-Cli-json#lab-run-lab-list-lab-sweep) |

## The choice

- **Environments are Test files' lifecycle cases.** A `Lab` document adds only the matrix,
  exclusions, concurrency and expiry; provisioning, checks and destroy are the case's.
- **Matrix values are read as `meridian.lab.<axis>`**, not as data, and documents pick their
  cells with `when`. No document field becomes an expression.
- **One state directory and one run id per cell**: `lab/<lab>/<run>/<cell>-<case>`, run id
  `<lab run>-<cell>`. Cells share nothing, so they run in parallel threads over one set of
  plugins.
- **Every lifecycle environment writes `environment.json`** (documents, data, selector, run
  id, expiry). `lab sweep` destroys from it alone, for lab cells and kept test cases alike.
- **Expiry is the lab's**; a kept test case has none and is swept only with `--older-than`.
- **Tags on resources come later**, through each target's tag mechanism.

## Alternatives

- Matrix values as `data.<axis>`. Rejected: they would clash with a project's own data and
  reach plugins.
- One process per cell. Rejected: each would start every plugin again.
