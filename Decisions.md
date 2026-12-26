<!-- Generated from docs/decisions/README.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/decisions/index.html">Read this page on the documentation site</a></p>

# Decision records

Most of Meridian was built quickly by parallel pieces of work, and each made
design choices on its own, listed them in a pull request body, and merged. This
directory gathers the ones that change what a user sees, one short record each:
the context, the choice, the alternatives, and whether the owner has accepted
it.

A record's status is **proposed** until the owner accepts it or changes it. A
choice that is changed becomes an issue, and the record is updated to say so
and to point at the issue. An accepted record is a fact the reference pages
can rely on.

The [plans](Plans) say what was designed; the records say what
was decided while building. Where a plan and a record differ, the record
describes the code.

## Adding a record

A design choice made in a pull request gets a record in the same pull request:
copy the shape of any file here, number it after the last, and link it from the
page it affects. The pull request template asks for it.

The three sections are not a convention:
`crates/meridian-cli/tests/docs_claims.rs` reads this table and fails when a
record it lists carries any `##` section other than **Context**, **The choice**
and **Alternatives**. Anything else it has to say — what is still open, what
the parts are, what it costs — goes under one of the three as a `###`.

## Records

| Record | Area | Status |
|---|---|---|
| [A notify's `on` accepts only `changed`](Decisions-0001-notify-on-accepts-only-changed) | Language | proposed |
| [`metadata.labels` select documents and are not passed to plugins](Decisions-0002-labels-select-documents-only) | Language | proposed |
| [With no data given, editors treat every `when` as true](Decisions-0003-editors-treat-every-when-as-true) | Language | proposed |
| [A value placed by interpolation is always literal text](Decisions-0004-placed-values-are-literal) | Language | proposed |
| [YAML tags other than `!!str` are refused, and `08` is text](Decisions-0027-yaml-tags-are-refused-and-08-is-text) | Language | proposed |
| [Tool-wide settings live under `spec.settings`, not in a resource](Decisions-0031-tool-wide-settings-live-under-spec-settings) | Language | proposed |
| [Packer sits under infrastructure as code](Decisions-0005-packer-is-infrastructure-as-code) | Categories | proposed |
| [cloud-init sits under configuration management](Decisions-0006-cloud-init-is-configuration-management) | Categories | proposed |
| [Containerization accepts both document kinds](Decisions-0007-containerization-accepts-both-kinds) | Categories | proposed |
| [`compile`, `plan` and `apply` do not run compile rules](Decisions-0008-compile-rules-are-a-separate-command) | Compile rules | proposed |
| [`no-override` allows restating a value and `final` does not](Decisions-0009-no-override-allows-restating) | Compile rules | proposed |
| [Group and layer paths are case-sensitive](Decisions-0010-group-paths-are-case-sensitive) | Compile rules | proposed |
| [There is no central module index](Decisions-0011-no-central-module-index) | Modules | proposed |
| [One version of each module per project](Decisions-0012-one-version-of-a-module-per-project) | Modules | proposed |
| [Registry logins are read only from Docker's `auths`](Decisions-0013-registry-logins-from-docker-auths-only) | Modules | proposed |
| [The lock file does not record who signed a module](Decisions-0014-lock-file-does-not-record-the-signer) | Modules | proposed |
| [Plugin signatures default to `require` in a release and `off` from source](Decisions-0015-plugin-signatures-require-in-a-release) | Releases | proposed |
| [The Windows named pipe can be opened for reading by any local account](Decisions-0016-windows-pipe-readable-by-local-accounts) | Releases | proposed |
| [A dispatch of the release workflow at a `v*` tag is a release](Decisions-0021-a-dispatch-at-a-tag-is-a-release) | Releases | proposed |
| [Package-manager listings are sent by a workflow and start private](Decisions-0045-package-manager-listings-start-private) | Releases | proposed |
| [A nightly is a rolling pre-release of `main`](Decisions-0055-a-nightly-is-a-rolling-pre-release-of-main) | Releases | proposed |
| [Project settings are keyed by the plugin's short names, and the environment wins](Decisions-0023-project-settings-named-by-the-plugin-and-the-environment-wins) | Plugins | proposed |
| [A stop is asked of the plugin, and an interrupted run is not rolled back](Decisions-0025-a-stop-is-asked-of-the-plugin-and-an-interrupted-run-is-not-rolled-back) | Runs | proposed |
| [cloud-init's `apply` does not touch a machine](Decisions-0017-cloud-init-apply-touches-no-machine) | Targets | proposed |
| [Shared param kinds are checked once, strictly, for all six configuration management targets](Decisions-0024-shared-param-kinds-are-checked-once-strictly) | Targets | proposed |
| [Helm's plan does not detect live drift](Decisions-0018-helm-plan-does-not-detect-live-drift) | Targets | proposed |
| [Podman output is Quadlet units only](Decisions-0019-podman-output-is-quadlet-units-only) | Targets | proposed |
| [Terraform import renames colliding names](Decisions-0020-terraform-import-renames-colliding-names) | Targets | proposed |
| [A secret has one place on each containers target](Decisions-0022-a-secret-has-one-place-on-each-containers-target) | Targets | proposed |
| [An error's kind is a fixed code that is never reused](Decisions-0026-error-codes-are-fixed-words-and-never-reused) | Core | proposed |
| [A pipeline engine is shown the events and the report, and nothing formatted a second time](Decisions-0033-annotations-come-from-events-and-the-report-only) | Reporting | proposed |
| [The MCP server is a subcommand of `meridian`, read-only, speaking the protocol itself](Decisions-0035-the-mcp-server-is-a-read-only-subcommand) | Tooling | proposed |
| [A command's JSON result is one object, and a plan with changes exits 2 only when asked](Decisions-0030-json-output-is-one-object-and-plan-exits-2-only-when-asked) | Core | proposed |
| [A refusal's rule is one of a registry, and the same mistake has the same name on every target](Decisions-0034-a-refusal-rule-is-one-of-a-registry) | Core | proposed |
| [An apply from a saved plan applies that plan or nothing, and the file never holds a value](Decisions-0038-an-apply-from-a-saved-plan-applies-that-or-nothing) | Orchestrator | proposed |
| [A test is a document of cases over compile and plan, and never a script](Decisions-0037-a-test-is-a-document-of-cases-over-compile-and-plan) | Testing | proposed |
| [An analyzer reads the compiled files on disk, and every finding points at the document](Decisions-0039-an-analyzer-reads-the-compiled-files-and-a-finding-points-at-the-document) | Runs | proposed |
| [The common infrastructure types are a small core, checked once and mapped by each target per cloud](Decisions-0040-common-infrastructure-types-are-a-small-core-mapped-per-cloud) | Targets | proposed |
| [A key reaches a host through an agent Meridian starts](Decisions-0028-a-key-reaches-a-host-through-an-agent-meridian-starts) | Targets | proposed |
| [A cloud credential reaches a tool in its environment](Decisions-0029-a-cloud-credential-reaches-a-tool-in-its-environment) | Targets | proposed |
| [A configuration management target takes its tool's own types beside the shared types, and a colliding name is written `native/<name>`](Decisions-0032-native-types-beside-the-six-and-a-prefix-for-colliding-names) | Targets | proposed |
| [A tool's published schema file is fetched over HTTPS, pinned by its hash, and the last copy stands in offline](Decisions-0036-a-published-schema-file-is-fetched-over-https-pinned-by-hash-and-reused-offline) | Tooling | proposed |
| [Tool schemas travel as signed OCI bundles, chosen by the types the documents use and pinned by digest](Decisions-0041-tool-schemas-travel-as-signed-oci-bundles-chosen-by-the-types-the-documents-use) | Tooling | proposed |
| [`adopt` is a field of the resource, and each target says how it adopts](Decisions-0042-adopt-is-a-resource-field-and-a-target-says-how-it-adopts) | Language | proposed |
| [`meridian retarget` writes a new file from what the old tool reports](Decisions-0043-retarget-writes-a-new-file-from-what-the-old-tool-reports) | Core | proposed |
| [Tool output is kept, masked, on the machine that ran it, and never in the record](Decisions-0044-tool-output-is-kept-masked-on-the-machine-that-ran) | Runs | proposed |
| [A `--tool-debug` level is mapped by each target to its tool's own switch](Decisions-0046-a-tool-debug-level-is-mapped-by-each-target-to-its-own-switch) | Runs | proposed |
| [Credentials come from providers, and passwords only on request](Decisions-0047-credentials-come-from-providers-and-passwords-only-on-request) | Secrets | accepted |
| [`destroy` is an optional plugin operation, run last stage first](Decisions-0048-destroy-is-an-optional-plugin-operation-run-last-stage-first) | Orchestrator | proposed |
| [A failed resource is named with a fixed cause word, and the tool's words stay on the machine that ran](Decisions-0049-a-failed-resource-is-named-with-a-fixed-cause-and-its-words-stay-local) | Runs | proposed |
| [A lifecycle case provisions, verifies and always destroys](Decisions-0050-a-lifecycle-case-provisions-verifies-and-always-destroys) | Testing | proposed |
| [`meridian diagnose` reads the record and runs nothing](Decisions-0051-diagnose-reads-the-record-and-runs-nothing) | Runs | proposed |
| [`meridian inspect` reads one resource through an optional plugin call](Decisions-0052-inspect-reads-one-resource-through-an-optional-plugin-call) | Runs | proposed |
| [The run id is carried in the data and read as `meridian.run.id`](Decisions-0053-the-run-id-is-carried-in-the-data-and-read-as-meridian-run-id) | Language | proposed |
| [A lab is a matrix over lifecycle cases, and sweep reads the state](Decisions-0054-a-lab-is-a-matrix-over-lifecycle-cases-and-sweep-reads-the-state) | Testing | proposed |
| [Meridian runs a notify the tool cannot, after the stage applies](Decisions-0056-meridian-runs-a-notify-the-tool-cannot-after-the-stage-applies) | Runs | proposed |
| [Kubernetes applies `dependsOn` in waves and waits between them](Decisions-0057-kubernetes-applies-depends-on-in-waves-and-waits-between) | Runs | proposed |
| [A run appends its events, and is held to scale budgets](Decisions-0058-a-run-appends-its-events-and-is-held-to-scale-budgets) | Runs | proposed |
| [A tool that saves no plan is planned again and must match](Decisions-0059-a-tool-that-saves-no-plan-is-planned-again-and-must-match) | Runs | accepted |
| [An `adopt: replace` removes what exists and makes it again from the document](Decisions-0060-an-adopt-replace-removes-what-exists-and-makes-it-again) | Targets | proposed |
| [A configuration management target destroys by applying the document's inverse](Decisions-0061-a-configuration-management-target-destroys-by-applying-the-inverse) | Targets | proposed |
| [A configuration management document stores its teardown beside it, and `destroy` runs it](Decisions-0062-a-configuration-management-document-stores-its-teardown-beside-it-and-destroy-runs-it) | Targets | proposed |
| [A fault is a document the lab proves per environment](Decisions-0063-a-fault-is-a-document-the-lab-proves) | Testing | accepted |
| [A step's tool, endpoint and credential are checked through an optional plugin call](Decisions-0064-a-step-is-checked-through-an-optional-plugin-call) | Runs | proposed |
| [cloud-init delivers a secret file over SSH and the user-data waits for it](Decisions-0065-cloud-init-delivers-a-secret-file-over-ssh-and-the-user-data-waits) | Targets | proposed |
| [A plan or an apply can be narrowed to named endpoints and resources](Decisions-0066-a-plan-or-an-apply-can-be-narrowed-to-endpoints-and-resources) | Runs | proposed |
| [A destroy removes an adopted resource like one Meridian made](Decisions-0067-a-destroy-removes-an-adopted-resource-like-one-meridian-made) | Targets | proposed |
| [A dependency or a notify can name another document](Decisions-0068-a-dependency-or-notify-can-name-another-document) | Language | proposed |
| [A document that must compile for every target is refused by `validate --portable`](Decisions-0069-a-document-that-must-compile-for-every-target-is-refused) | Language | proposed |
| [`diagnose --against` compares a failed run with the last good one](Decisions-0070-diagnose-against-compares-with-the-last-good-run) | Runs | proposed |
| [A probe is its own call, and it shares `Check`'s result](Decisions-0071-a-probe-is-its-own-call-and-shares-checks-result) | Plugins | proposed |
| [A sweep by tag deletes by cloud id, and never runs a plugin](Decisions-0072-a-sweep-by-tag-deletes-by-cloud-id-and-never-runs-a-plugin) | Testing | proposed |
| [A stored teardown is the inverse of what the apply compiled](Decisions-0074-a-stored-teardown-is-the-inverse-of-what-the-apply-compiled) | Targets | accepted |
