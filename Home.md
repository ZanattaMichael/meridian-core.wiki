<!-- Generated from docs/index.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/index.html">Read this page on the documentation site</a></p>

# Meridian

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/ZanattaMichael/meridian-core/branding/banner/meridian-banner-dark-animated.svg">
  <img src="https://raw.githubusercontent.com/wiki/ZanattaMichael/meridian-core/branding/banner/meridian-banner-light-animated.svg" alt="Meridian: one DSL for everything" width="100%">
</picture>

Meridian is one declarative language that compiles to Ansible, Puppet, Chef, DSC,
cloud-init, Terraform, CloudFormation, Bicep, ARM templates, Pulumi, Docker Compose,
Kubernetes and Helm, then runs the chosen tool to plan and apply it. A target that cannot do
what a document asks refuses it at compile time.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/ZanattaMichael/meridian-core/graphics/meridian-architecture.svg" alt="Meridian architecture: documents go into the core, the core speaks to one plugin per target over the plugin protocol, and each plugin drives its own tool" width="100%"></p>

The core knows the language; each plugin knows one tool.

Latest release: **0.2.0**. [What changed, and how to upgrade from 0.1.0](Reference-Changelog).

| Start here | |
|---|---|
| [Install](Quickstart-Install) | releases, building from source, what each target needs |
| [Windows](Quickstart-Windows) | what differs on Windows |
| [Your first ResourceSet](Quickstart-First-resourceset) | one document from validate to apply |
| [A two-stage workflow](Quickstart-First-two-stage) | one tool creates a machine, another configures it |
| [Worked workflows](Quickstart-Workflows) | eight workflows across every target |
| [Deploying a platform across tools](Operations-Deploying-a-platform) | Bicep, AKS, Kubernetes, DSC and Ansible in one workflow, run from Meridian's container image |
| [Importing existing configuration](Operations-Importing) | `meridian import` |
| [Adopting what exists](Reference-Dsl-Resources#adopting-what-exists) | `adopt` an existing thing instead of creating another |
| [Moving a document to another tool](Operations-Retargeting) | `meridian retarget` |
| [Destroying what was applied](Operations-Destroying) | `meridian destroy` |
| [Running a lab of environments](Operations-Lab) | `meridian lab` |
| [Troubleshooting a failed run](Operations-Troubleshooting) | `meridian diagnose`, then `logs` and `inspect` |

| Concepts | |
|---|---|
| [How it fits together](Reference-Dsl-How-it-fits-together) | one document from file to running tool |
| [Documents, resources and targets](Concepts-Ir-overview) | the two document kinds and two families of types |
| [Dependencies and notifications](Concepts-Dependencies) | `dependsOn` and `notifies` per tool |
| [The capability model](Concepts-Capability-model) | why a document compiles exactly or not at all |
| [The two-stage architecture](Concepts-Two-stage-architecture) | Infrastructure, ResourceSet and the hand-off |
| [Running safely](Concepts-Run-safety) | locks, run records, resume, rollback, drift, policy, analyzers |
| [Compile rules](Concepts-Compile-rules) | what a data layer may override |
| [Secrets in memory](Concepts-Secrets-in-memory) | how a secret is held and handed to a tool |

| Operating | |
|---|---|
| [Testing documents and modules](Reference-Testing) | `meridian test` |
| [Running in a pipeline](Operations-Running-in-a-pipeline) | one job per CI engine |
| [A saved plan](Operations-Pull-requests) | `plan --out` and `apply --plan` from a pull request |

| Editor tools | |
|---|---|
| [Overview](Tooling) | |
| [Language server](Tooling-Language-server) | completion, hover, errors, navigation |
| [Visual Studio Code](Tooling-Vscode) | the extension |
| [Other editors](Tooling-Other-editors) | Neovim, Helix, Emacs, pre-commit |
| [Formatter](Tooling-Formatter) | `meridian fmt` |
| [Linter](Tooling-Linter) | `meridian lint` |
| [JSON Schema](Tooling-Json-schema) | `meridian schema` |
| [Tool schemas](Tooling-Schema-sync) | `meridian schema sync` |
| [Schema bundles](Tooling-Schema-bundles) | signed schemas from an OCI registry, no tool needed |
| [MCP server](Tooling-Mcp-server) | `meridian mcp` |

| Reference | |
|---|---|
| [The `meridian` command](Reference-Cli) | commands, options, exit status |
| [Machine-readable output](Reference-Cli-json) | `--output json` |
| [The Meridian language](Reference-Dsl) | every document field |
| Language items | [resources](Reference-Dsl-Resources), [`dependsOn`](Reference-Dsl-Dependson), [`notifies`](Reference-Dsl-Notifies), [conditions](Reference-Dsl-Conditions), [references](Reference-Dsl-References), [outputs and hand-offs](Reference-Dsl-Outputs-and-hand-offs) |
| Language by segment | [configuration management](Reference-Dsl-Configuration-management), [infrastructure as code](Reference-Dsl-Infrastructure-as-code), [containerization](Reference-Dsl-Containerization), [container orchestration](Reference-Dsl-Container-orchestration) |
| [Common infrastructure types](Reference-Dsl-Common-infrastructure-types) | `network`, `subnet`, `firewall`, `address`, `vm`, `disk`, `objectStore`, `dnsRecord` |
| [Resource types](Reference-Resource-types) | the nine shared configuration management types |
| [Modules](Reference-Modules) | manifest, sources, versions, lockfile |
| [Lint rules](Reference-Lint) | |
| [Compile rules](Reference-Compile-rules) | |
| [Error codes](Reference-Errors) | |
| [Plugin signatures](Reference-Plugin-signatures) | which plugins may start |
| [Policy checks](Reference-Policy) | Rego with Open Policy Agent |
| [Analyzers](Reference-Analyzers) | Checkov, Trivy or any scanner on the compiled files |
| [State, runs and backends](Reference-State) | |
| [Reports and sinks](Reference-Reporting) | |
| [Report server](Reference-Report-server) | |
| [Capability matrix](Reference-Capability-matrix) | generated |
| [Plugin settings](Reference-Plugin-settings) | generated |
| [Conformance matrix](Reference-Conformance-matrix) | generated |
| [Infra conformance matrix](Reference-Infra-conformance-matrix) | generated |
| [Refusal rules](Reference-Refusal-rules) | generated |
| [Failure causes](Reference-Failure-causes) | generated |
| [Compatibility](Reference-Compatibility) | generated |
| [Changelog](Reference-Changelog) | what each release changed, and how to upgrade |

| Targets | |
|---|---|
| Configuration management | [ansible](Targets-Ansible), [puppet](Targets-Puppet), [openvox](Targets-Openvox), [chef](Targets-Chef), [dsc](Targets-Dsc), [salt](Targets-Salt), [cloud-init](Targets-Cloud-init) |
| Infrastructure as code | [terraform](Targets-Terraform), [opentofu](Targets-Opentofu), [cloudformation](Targets-Cloudformation), [bicep](Targets-Bicep), [arm](Targets-Arm), [pulumi](Targets-Pulumi), [packer](Targets-Packer) |
| Containers | [docker](Targets-Docker), [podman](Targets-Podman), [kubernetes](Targets-Kubernetes), [helm](Targets-Helm) (with Kustomize) |

| Contributing | |
|---|---|
| [`CONTRIBUTING.md`](https://github.com/ZanattaMichael/meridian-core/blob/main/CONTRIBUTING.md) | setup, checks, review |
| [Writing a plugin](Contributing-Writing-a-plugin) | add a tool |
| [How Meridian is tested](Contributing-Testing) | |
| [Real-tool tests](Contributing-Real-tool-tests) | |
| [The lab runner](Contributing-Lab-runner) | host spec, setup, security rules |
| [Releasing](Contributing-Releasing) | |
| [Documentation site](Contributing-Documentation-site) | publishing, pages, graphics |
| [Code of Conduct](https://github.com/ZanattaMichael/meridian-core/blob/main/CODE_OF_CONDUCT.md) | |
| [`SECURITY.md`](https://github.com/ZanattaMichael/meridian-core/blob/main/SECURITY.md) | reporting security issues |

| Design | |
|---|---|
| [Design plan](Plans-Design-plan) | IR, pipeline, SDK, architecture |
| [Testing plan](Plans-Testing-plan) | |
| [Documentation plan](Plans-Documentation-plan) | |
| [Governance](Plans-Governance) | |
| [Migration and adoption](Plans-Migration-and-adoption) | |
| [Observability](Plans-Observability) | |
| [Release and versioning](Plans-Release-and-versioning) | |
| [Modules and versioning](Plans-Modules-and-versioning) | |
| [Security](Plans-Security) | |
| [Run safety](Plans-Run-safety) | |
| [Reporting](Plans-Reporting) | |
| [Language expansion](Plans-Language-expansion) | |
| [Decision records](Decisions) | |
<p align="center"><img src="https://raw.githubusercontent.com/wiki/ZanattaMichael/meridian-core/generated/meridian-plugin-map.svg" alt="One Meridian document goes through the core to a plugin for each tool, grouped by category" width="100%"></p>

