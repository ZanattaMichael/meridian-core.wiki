<p align="center"><a href="Home"><img src="https://raw.githubusercontent.com/wiki/ZanattaMichael/meridian-core/branding/logos/meridian-core-animated.svg" alt="Meridian" width="72"></a></p>

**[Meridian](Home)**

[Documentation site](https://zanattamichael.github.io/meridian-core/) · [Repository](https://github.com/ZanattaMichael/meridian-core)

**Quickstart**

- [Install](Quickstart-Install)
- [Your first ResourceSet](Quickstart-First-resourceset)
- [A two-stage workflow](Quickstart-First-two-stage)
- [Worked workflows](Quickstart-Workflows)
- [Meridian on Windows](Quickstart-Windows)

**Concepts**

- [Documents, resources and targets](Concepts-Ir-overview)
- [Dependencies and notifications](Concepts-Dependencies)
- [The capability model](Concepts-Capability-model)
- [The two-stage architecture](Concepts-Two-stage-architecture)
- [Compile rules](Concepts-Compile-rules)
- [Running safely](Concepts-Run-safety)
- [How a secret is held in memory](Concepts-Secrets-in-memory)

**Editor and authoring tools**

- [Tools for writing Meridian documents](Tooling)
- [The language server](Tooling-Language-server)
- [Visual Studio Code](Tooling-Vscode)
- [Other editors](Tooling-Other-editors)
- [The formatter](Tooling-Formatter)
- [The linter](Tooling-Linter)
- [The JSON Schema](Tooling-Json-schema)
- [The MCP server](Tooling-Mcp-server)
- [Schema bundles: tool schemas without the tool](Tooling-Schema-bundles)
- [Tool schemas: completion for a tool's own types](Tooling-Schema-sync)

**Reference**

- [The meridian command](Reference-Cli)
- [The configuration management resource types](Reference-Resource-types)
- [Capability matrix](Reference-Capability-matrix)
- [Conformance matrix](Reference-Conformance-matrix)
- [Conformance matrix for the common infrastructure types](Reference-Infra-conformance-matrix)
- [Refusal rules](Reference-Refusal-rules)
- [Failure causes](Reference-Failure-causes)
- [Lint rules](Reference-Lint)
- [Analyzers](Reference-Analyzers)
- [Machine-readable output: --output json](Reference-Cli-json)
- [Compatibility](Reference-Compatibility)
- [Compile rules reference](Reference-Compile-rules)
- [Error kinds and codes](Reference-Errors)
- [Modules](Reference-Modules)
- [Plugin settings](Reference-Plugin-settings)
- [Plugin signatures](Reference-Plugin-signatures)
- [Policy checks](Reference-Policy)
- [The report server](Reference-Report-server)
- [Reports and sinks](Reference-Reporting)
- [State, runs and backends](Reference-State)
- [Testing documents and modules](Reference-Testing)
- [The Meridian language](Reference-Dsl)
  - [The common infrastructure types](Reference-Dsl-Common-infrastructure-types)
  - [Conditions: when and runtimeWhen](Reference-Dsl-Conditions)
  - [The configuration management flavour](Reference-Dsl-Configuration-management)
  - [The container orchestration flavour](Reference-Dsl-Container-orchestration)
  - [The containerization flavour](Reference-Dsl-Containerization)
  - [Credentials](Reference-Dsl-Credentials)
  - [dependsOn](Reference-Dsl-Dependson)
  - [Expressions and functions](Reference-Dsl-Expressions)
  - [How it fits together](Reference-Dsl-How-it-fits-together)
  - [The infrastructure as code flavour](Reference-Dsl-Infrastructure-as-code)
  - [Interpolation, variables and named conditions](Reference-Dsl-Interpolation)
  - [notifies](Reference-Dsl-Notifies)
  - [Outputs and hand-offs: outputs, targetHost and imports](Reference-Dsl-Outputs-and-hand-offs)
  - [References](Reference-Dsl-References)
  - [Resources: id, type, state, params, adopt](Reference-Dsl-Resources)
  - [Secrets](Reference-Dsl-Secrets)
  - [YAML pitfalls, and what Meridian does about each](Reference-Dsl-Yaml-pitfalls)

**Targets**

- Infrastructure as code
  - [arm](Targets-Arm)
  - [bicep](Targets-Bicep)
  - [cloudformation](Targets-Cloudformation)
  - [opentofu](Targets-Opentofu)
  - [packer](Targets-Packer)
  - [pulumi](Targets-Pulumi)
  - [terraform](Targets-Terraform)
- Configuration management
  - [ansible](Targets-Ansible)
  - [chef](Targets-Chef)
  - [cloud-init](Targets-Cloud-init)
  - [dsc](Targets-Dsc)
  - [openvox](Targets-Openvox)
  - [puppet](Targets-Puppet)
  - [salt](Targets-Salt)
- Containers
  - [docker](Targets-Docker)
  - [podman](Targets-Podman)
- Orchestration
  - [helm](Targets-Helm)
  - [kubernetes](Targets-Kubernetes)

**Operations**

- [Destroying what was applied](Operations-Destroying)
- [Importing existing configuration](Operations-Importing)
- [A saved plan, and applying it from a pull request](Operations-Pull-requests)
- [Moving a document to another tool](Operations-Retargeting)
- [Running Meridian in a pipeline](Operations-Running-in-a-pipeline)
- [Troubleshooting a failed run](Operations-Troubleshooting)

**Contributing**

- [How the documentation is published](Contributing-Documentation-site)
- [Real-tool tests](Contributing-Real-tool-tests)
- [Releasing Meridian](Contributing-Releasing)
- [How Meridian is tested](Contributing-Testing)
- [Writing a plugin](Contributing-Writing-a-plugin)

**Decisions**

- [Decision records](Decisions)
- [A notify's on accepts only changed](Decisions-0001-notify-on-accepts-only-changed)
- [metadata.labels select documents and are not passed to plugins](Decisions-0002-labels-select-documents-only)
- [With no data given, editors treat every when as true](Decisions-0003-editors-treat-every-when-as-true)
- [A value placed by interpolation is always literal text](Decisions-0004-placed-values-are-literal)
- [Packer sits under infrastructure as code](Decisions-0005-packer-is-infrastructure-as-code)
- [cloud-init sits under configuration management](Decisions-0006-cloud-init-is-configuration-management)
- [Containerization accepts both document kinds](Decisions-0007-containerization-accepts-both-kinds)
- [compile, plan and apply do not run compile rules](Decisions-0008-compile-rules-are-a-separate-command)
- [no-override allows restating a value and final does not](Decisions-0009-no-override-allows-restating)
- [Group and layer paths are case-sensitive](Decisions-0010-group-paths-are-case-sensitive)
- [There is no central module index](Decisions-0011-no-central-module-index)
- [One version of each module per project](Decisions-0012-one-version-of-a-module-per-project)
- [Registry logins are read only from Docker's auths](Decisions-0013-registry-logins-from-docker-auths-only)
- [The lock file does not record who signed a module](Decisions-0014-lock-file-does-not-record-the-signer)
- [Plugin signatures default to require in a release and off from source](Decisions-0015-plugin-signatures-require-in-a-release)
- [The Windows named pipe can be opened for reading by any local account](Decisions-0016-windows-pipe-readable-by-local-accounts)
- [cloud-init's apply does not touch a machine](Decisions-0017-cloud-init-apply-touches-no-machine)
- [Helm's plan does not detect live drift](Decisions-0018-helm-plan-does-not-detect-live-drift)
- [Podman output is Quadlet units only](Decisions-0019-podman-output-is-quadlet-units-only)
- [Terraform import renames colliding names](Decisions-0020-terraform-import-renames-colliding-names)
- [A dispatch of the release workflow at a v tag is a release](Decisions-0021-a-dispatch-at-a-tag-is-a-release)
- [A secret has one place on each containers target](Decisions-0022-a-secret-has-one-place-on-each-containers-target)
- [Project settings are keyed by the plugin's short names, and the environment wins](Decisions-0023-project-settings-named-by-the-plugin-and-the-environment-wins)
- [Shared param kinds are checked once, strictly, for all six configuration management targets](Decisions-0024-shared-param-kinds-are-checked-once-strictly)
- [A stop is asked of the plugin, and an interrupted run is not rolled back](Decisions-0025-a-stop-is-asked-of-the-plugin-and-an-interrupted-run-is-not-rolled-back)
- [An error's kind is a fixed code that is never reused](Decisions-0026-error-codes-are-fixed-words-and-never-reused)
- [YAML tags other than !!str are refused, and 08 is text](Decisions-0027-yaml-tags-are-refused-and-08-is-text)
- [A key reaches a host through an agent Meridian starts](Decisions-0028-a-key-reaches-a-host-through-an-agent-meridian-starts)
- [A cloud credential reaches a tool in its environment](Decisions-0029-a-cloud-credential-reaches-a-tool-in-its-environment)
- [A command's JSON result is one object, and a plan with changes exits 2 only when asked](Decisions-0030-json-output-is-one-object-and-plan-exits-2-only-when-asked)
- [Tool-wide settings live under spec.settings, not in a resource](Decisions-0031-tool-wide-settings-live-under-spec-settings)
- [A configuration management target takes its tool's own types beside the six, and a native name a shared type has taken is written native/<name>](Decisions-0032-native-types-beside-the-six-and-a-prefix-for-colliding-names)
- [A pipeline engine is shown the events and the report, and nothing formatted a second time](Decisions-0033-annotations-come-from-events-and-the-report-only)
- [A refusal's rule is one of a registry, and the same mistake has the same name on every target](Decisions-0034-a-refusal-rule-is-one-of-a-registry)
- [The MCP server is a subcommand of meridian, read-only, speaking the protocol itself](Decisions-0035-the-mcp-server-is-a-read-only-subcommand)
- [A tool's published schema file is fetched over HTTPS, pinned by its hash, and the last copy stands in when the publisher cannot be reached](Decisions-0036-a-published-schema-file-is-fetched-over-https-pinned-by-hash-and-reused-offline)
- [A test is a document of cases over compile and plan, and never a script](Decisions-0037-a-test-is-a-document-of-cases-over-compile-and-plan)
- [An apply from a saved plan applies that plan or nothing, and the file never holds a value](Decisions-0038-an-apply-from-a-saved-plan-applies-that-or-nothing)
- [An analyzer reads the compiled files on disk, and every finding points at the document](Decisions-0039-an-analyzer-reads-the-compiled-files-and-a-finding-points-at-the-document)
- [The common infrastructure types are a small core, checked once and mapped by each target per cloud](Decisions-0040-common-infrastructure-types-are-a-small-core-mapped-per-cloud)
- [Tool schemas travel as signed OCI bundles, chosen by the types the documents use and pinned by digest](Decisions-0041-tool-schemas-travel-as-signed-oci-bundles-chosen-by-the-types-the-documents-use)
- [adopt is a field of the resource, and each target says how it adopts](Decisions-0042-adopt-is-a-resource-field-and-a-target-says-how-it-adopts)
- [meridian retarget writes a new file from what the old tool reports](Decisions-0043-retarget-writes-a-new-file-from-what-the-old-tool-reports)
- [Tool output is kept, masked, on the machine that ran it, and never in the record](Decisions-0044-tool-output-is-kept-masked-on-the-machine-that-ran)
- [A --tool-debug level is mapped by each target to its tool's own switch](Decisions-0046-a-tool-debug-level-is-mapped-by-each-target-to-its-own-switch)
- [Credentials come from providers, and passwords only on request](Decisions-0047-credentials-come-from-providers-and-passwords-only-on-request)
- [destroy is an optional plugin operation, run last stage first](Decisions-0048-destroy-is-an-optional-plugin-operation-run-last-stage-first)
- [A failed resource is named with a fixed cause word, and the tool's words stay on the machine that ran](Decisions-0049-a-failed-resource-is-named-with-a-fixed-cause-and-its-words-stay-local)
- [A lifecycle case provisions, verifies and always destroys](Decisions-0050-a-lifecycle-case-provisions-verifies-and-always-destroys)
- [meridian diagnose reads the record and runs nothing](Decisions-0051-diagnose-reads-the-record-and-runs-nothing)

**Planning documents**

- [Planning documents](Plans)
- [Meridian — Design Plan](Plans-Design-plan)
- [Meridian — Testing & Integration Testing Plan](Plans-Testing-plan)
- [Meridian — Documentation Plan](Plans-Documentation-plan)
- [Governance & Contribution Model](Plans-Governance)
- [Language expansion: expressions, data, reuse, endpoints, secrets, workflows and run state](Plans-Language-expansion)
- [Migration & Adoption Path for Existing Configurations](Plans-Migration-and-adoption)
- [Modules and Versioning](Plans-Modules-and-versioning)
- [Observability, Logging & Diagnostics](Plans-Observability)
- [Release, Versioning & Compatibility Policy](Plans-Release-and-versioning)
- [Reporting: what a run tells people and other systems](Plans-Reporting)
- [Run safety: state, locking, resume, rollback, drift, policy and imports](Plans-Run-safety)
- [Security & Secrets Handling Model](Plans-Security)

**Branding**

- [Meridian branding](Branding)
