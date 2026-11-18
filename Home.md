<!-- Generated from docs/index.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/index.html">Read this page on the documentation site</a></p>

# Meridian

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/ZanattaMichael/meridian-core/branding/banner/meridian-banner-dark-animated.svg">
  <img src="https://raw.githubusercontent.com/wiki/ZanattaMichael/meridian-core/branding/banner/meridian-banner-light-animated.svg" alt="Meridian: one DSL for everything" width="100%">
</picture>

Meridian is one declarative language that compiles to Ansible, Puppet, Chef, DSC,
cloud-init, Terraform, CloudFormation, Bicep, ARM templates, Pulumi, Docker Compose, Kubernetes and Helm, and then drives
the tool you chose to plan and apply it.

These pages are published at <https://zanattamichael.github.io/meridian-core/>, with
search and a sidebar, and as the repository's
[wiki](https://github.com/ZanattaMichael/meridian-core/wiki). Both are built from
[`docs/`](https://github.com/ZanattaMichael/meridian-core/tree/main/docs) on every merge.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/ZanattaMichael/meridian-core/graphics/meridian-architecture.svg" alt="Meridian architecture: documents go into the core, the core speaks to one plugin per target over the plugin protocol, and each plugin drives its own tool" width="100%"></p>

The core knows the language and nothing about any tool. Each plugin knows one tool and
nothing about the others. [How it fits together](Reference-Dsl-How-it-fits-together)
follows one document through both.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/ZanattaMichael/meridian-core/generated/meridian-plugin-map.svg" alt="One Meridian document goes through the core to a plugin for each tool, grouped by category" width="100%"></p>

## Honest scope statement

Meridian is a **transpiler and orchestrator**, not a replacement execution engine. It
does not reimplement Ansible's SSH orchestration, Terraform's state graph, or Puppet's
catalog model — it compiles a single declarative intent into the native artifact each of
those tools already knows how to run.

The consequence, stated up front rather than discovered later: these tools differ in
execution model, state tracking, dependency expression, and idempotency guarantees.
Meridian abstracts intent, not those differences. Where a feature has no clean mapping
on a target, Meridian emits a documented workaround or fails at compile time. It never
degrades silently. See [the capability model](Plans-Design-plan#8-the-notifies-property--capability-matrix).

## Project status

Early implementation. The core, the plugin protocol and the plugins are written in Rust.
The first implementation was in Go; the core language was changed to Rust on 2026-11-17
and the Go code was removed once the Rust core and plugins reproduced its output byte for
byte. The reasons, the layout and the order of work are in
[design plan §11](Plans-Design-plan#11-system-architecture-rust) and
[§12.1](Plans-Design-plan#121-rust-migration-sequencing).

## User documentation

| Start here | |
|---|---|
| [Install](Quickstart-Install) | install a release or build from source, check what you downloaded, and what each target needs |
| [Meridian on Windows](Quickstart-Windows) | what is different on Windows, and which targets make sense there |
| [Your first ResourceSet](Quickstart-First-resourceset) | one document, from validate to apply, and the same document on another tool |
| [A two-stage workflow](Quickstart-First-two-stage) | one tool creates a machine, another configures it |
| [Worked workflows](Quickstart-Workflows) | eight workflows across every target: three tiers on four tools, a cluster platform, a golden image, Windows on Azure, an edge site, one file for every environment, one file for every customer, and the vertical slice CI applies for real |

| Bringing in what you have | |
|---|---|
| [Importing existing configuration](Operations-Importing) | `meridian import`: Terraform, OpenTofu, Ansible, Compose, Kubernetes and DSC configuration into documents, with everything that could not be carried over marked |
| [Adopting what exists](Reference-Dsl-Resources#adopting-what-exists) | `adopt` on a resource: the tool takes a thing that already exists under management instead of creating a second one |
| [Moving a document to another tool](Operations-Retargeting) | `meridian retarget`: change `spec.target` and write `adopt:` for everything the old tool manages, so the new tool adopts it instead of creating it again |

| Operating | |
|---|---|
| [Testing documents and modules](Reference-Testing) | `meridian test`: a `Test` document of cases that compile or plan your documents with given data and check the outcome, the files, the rule of a refusal and the changes; JUnit for the pipeline |
| [Running Meridian in a pipeline](Operations-Running-in-a-pipeline) | one job per engine: a tested GitHub Actions workflow and reviewed snippets for Azure Pipelines, GitLab CI, Buildkite, Jenkins, Argo Workflows, Tekton and Octopus; what the engine owns and what Meridian owns; annotations and job summaries; checking the job's identity first; sharing the record between jobs |
| [A saved plan, and applying it from a pull request](Operations-Pull-requests) | `plan --out` writes one plan file, `apply --plan` applies exactly that or refuses; what the file holds and never holds; two GitHub Actions that plan on every push, comment on the pull request and apply after the approval; a GitLab recipe |

| Concepts | |
|---|---|
| [Documents, resources and targets](Concepts-Ir-overview) | the two kinds of document, and the two families of resource types |
| [Dependencies and notifications](Concepts-Dependencies) | `dependsOn` and `notifies`, and what each tool makes of them |
| [The capability model](Concepts-Capability-model) | why a document either does what it says or does not compile |
| [The two-stage architecture](Concepts-Two-stage-architecture) | Infrastructure, ResourceSet and the hand-off between them |
| [Running safely](Concepts-Run-safety) | one run at a time, the record of every run, resuming a failed run, putting one back, finding drift, asking a policy first, sharing state |
| [Compile rules](Concepts-Compile-rules) | policies over layered configuration: what a layer may and may not override, checked before anything is compiled |
| [How a secret is held in memory](Concepts-Secrets-in-memory) | locked, wiped memory, the hardened process, how a secret reaches a tool, and what is not promised |

| In pictures | |
|---|---|
| [The architecture](Reference-Dsl-How-it-fits-together#the-same-thing-as-an-architecture) | documents, the core, the plugin protocol, the plugins by category, and the tools |
| [The path of a document](Reference-Dsl-How-it-fits-together) | nine steps from a file to a tool that has run, and how far each command goes |
| [Kinds and categories](Concepts-Ir-overview#two-kinds) | which kind of document each plugin category takes |
| [The two stages](Concepts-Two-stage-architecture) | an Infrastructure stage hands one declared value to a ResourceSet stage |
| [A secret's path](Concepts-Secrets-in-memory) | from a provider into locked memory, as a reference everywhere else, to the tool by a private file |
| [A run](Concepts-Run-safety) | the lock, the policy check, the record, the run-state, and what happens when a stage fails |
| [Modules](Reference-Modules) | the manifest, the sources, the lockfile, and what every run verifies |
| [Inside a pipeline engine](Operations-Running-in-a-pipeline) | the engine's band above Meridian's: the job runs `meridian apply`, and the events come back as annotations and a summary |
| [A saved plan](Operations-Pull-requests) | `plan --out` writes the file, the reviewer reads it on the pull request, and `apply --plan` compiles again, refuses what has moved, and hands each tool the plan it saved |
| [A test](Reference-Testing) | a Test document's cases, each compiled or planned in a scratch directory, and the checks over what came out |
| [Adopting what exists](Reference-Dsl-Resources#adopting-what-exists) | one `adopt` on a resource, and what a target that imports, one that converges and one that cannot make of it |

Each picture is drawn by [`tools/wiki/graphics.py`](https://github.com/ZanattaMichael/meridian-core/blob/main/tools/wiki/graphics.py)
and checked against the file in every build, so none can fall behind the script that describes it.

| Editor and authoring tools | |
|---|---|
| [Overview](Tooling) | what the tools are, and why they never disagree with the compiler |
| [The language server](Tooling-Language-server) | completion, hover documentation, errors as you type, navigation |
| [Visual Studio Code](Tooling-Vscode) | the extension: install, settings, commands |
| [Other editors](Tooling-Other-editors) | Neovim, Helix, Emacs, and pre-commit |
| [The formatter](Tooling-Formatter) | `meridian fmt`: one layout, and the guarantee that it changes nothing else |
| [The linter](Tooling-Linter) | `meridian lint`: every error in a project, plus probable mistakes |
| [The JSON Schema](Tooling-Json-schema) | `meridian schema`: validation for editors that only know YAML |
| [Tool schemas](Tooling-Schema-sync) | `meridian schema sync`: a tool's own types, read once from the tool and cached, so the editor completes and checks them |
| [Schema bundles](Tooling-Schema-bundles) | the same schemas, signed and published to an OCI registry: a project syncs them with no tool installed, pinned in `meridian.lock` |
| [The MCP server](Tooling-Mcp-server) | `meridian mcp`: the compiler and the catalogue as tools for an AI model, read-only, with the one diagnostic shape a small model can act on |

| Reference | |
|---|---|
| [The `meridian` command](Reference-Cli) | commands, options, exit status |
| [Machine-readable output](Reference-Cli-json) | `--output json`: the one object every command prints for a pipeline, its schema, and `plan --detailed-exitcode` |
| [Lint rules](Reference-Lint) | every rule of `meridian lint`, with an example and what to do |
| [Plugin signatures](Reference-Plugin-signatures) | how `meridian` decides a plugin may be started, trusting a plugin from elsewhere, and signing your own |
| [Policy checks](Reference-Policy) | asking a policy before a change is made: the options, the input a policy sees, Rego with Open Policy Agent, and how to write an engine |
| [State, runs and backends](Reference-State) | what Meridian keeps about its runs, the events, and how to write a state backend |
| [Reports and sinks](Reference-Reporting) | report files in JSON, JUnit, Markdown and HTML, sending a run's events elsewhere as they happen, and how to write a sink |
| [The report server](Reference-Report-server) | an optional server that collects the runs of every project and shows them; running it, securing it, its HTTP interface |
| [The Meridian language](Reference-Dsl) | every field of a document, what it must hold, and which check happens when |
| [How it fits together](Reference-Dsl-How-it-fits-together) | a document's path from file to running tool, with diagrams and a worked example |
| The language item by item | [resources](Reference-Dsl-Resources), [`dependsOn`](Reference-Dsl-Dependson), [`notifies`](Reference-Dsl-Notifies), [conditions](Reference-Dsl-Conditions), [references](Reference-Dsl-References), [outputs and hand-offs](Reference-Dsl-Outputs-and-hand-offs) |
| The language by segment | how `type`, `state`, `params`, references and notifies are written for [configuration management](Reference-Dsl-Configuration-management), [infrastructure as code](Reference-Dsl-Infrastructure-as-code), [containerization](Reference-Dsl-Containerization) and [container orchestration](Reference-Dsl-Container-orchestration) |
| [Common infrastructure types](Reference-Dsl-Common-infrastructure-types) | `network`, `subnet`, `firewall`, `address`, `vm`: written once, compiled to each cloud's own resources; sizes, images and what each cloud refuses |
| [Configuration management resource types](Reference-Resource-types) | `package`, `file`, `service`, `user`, `group`, `exec`, and how each target differs |
| [Testing documents and modules](Reference-Testing) | `meridian test`: the `Test` document, its cases, expectations and assertions, what `stages` holds, tests in a module, JUnit output |
| [Modules](Reference-Modules) | packaging configuration to share it: the manifest, sources (path, git, registry), versions, the lockfile, integrity, the `meridian module` commands |
| [Capability matrix](Reference-Capability-matrix) | generated from the plugins |
| [Plugin settings](Reference-Plugin-settings) | every setting of every target's runner, how a value is found, how argument lists are split; generated from the plugins |
| [Conformance matrix](Reference-Conformance-matrix) | the same document on every configuration management target, cell by cell; generated from the plugins |
| [Conformance matrix for the common infrastructure types](Reference-Infra-conformance-matrix) | the same `network`, `subnet`, `firewall`, `address` or `vm` on every target and cloud that maps them; generated from the plugins |
| [Refusal rules](Reference-Refusal-rules) | every rule a compile-time refusal can carry, what it refuses and what to write instead; generated from the registry and the plugins |
| [Compatibility](Reference-Compatibility) | which language versions a build reads, and which plugins it loads; generated from the code |
| [Compile rules](Reference-Compile-rules) | the rules file, every rule and every refusal, and `meridian rules check` |
| [Error kinds and codes](Reference-Errors) | every kind of error the crates produce, with its fixed code: expressions, stages of a run, modules, compile rules, layered data, keys and signatures |

| Targets | |
|---|---|
| Configuration management | [ansible](Targets-Ansible), [puppet](Targets-Puppet), [openvox](Targets-Openvox), [chef](Targets-Chef), [dsc](Targets-Dsc), [salt](Targets-Salt), [cloud-init](Targets-Cloud-init) |
| Infrastructure as code | [terraform](Targets-Terraform), [opentofu](Targets-Opentofu), [cloudformation](Targets-Cloudformation), [bicep](Targets-Bicep), [arm](Targets-Arm), [pulumi](Targets-Pulumi), [packer](Targets-Packer) |
| Containers | [docker](Targets-Docker), [podman](Targets-Podman), [kubernetes](Targets-Kubernetes), [helm](Targets-Helm) (with Kustomize) |

Every target page opens with what the target does and does not support. Every example the
pages show is a file under [`examples/`](https://github.com/ZanattaMichael/meridian-core/tree/main/examples) that a test compiles with the real
plugins.

## Planning documents

| Document | What it settles |
|---|---|
| [Design plan](Plans-Design-plan) | IR schema, pipeline stages, plugin SDK, architecture, build milestones |
| [Testing plan](Plans-Testing-plan) | The five test tiers, the shared fixture library, CI wiring |
| [Documentation plan](Plans-Documentation-plan) | Doc set structure, audiences, generated capability matrix |
| [Governance & contribution model](Plans-Governance) | Plugin tiers, ownership, capability disputes, triage |
| [Migration & adoption path](Plans-Migration-and-adoption) | Forward-compile scope decision, coexistence, pilot guidance |
| [Observability, logging & diagnostics](Plans-Observability) | Log schema, plan output, fact provenance, telemetry, audit |
| [Release, versioning & compatibility](Plans-Release-and-versioning) | apiVersion, SDK compatibility, run-state migration, channels |
| [Modules and versioning](Plans-Modules-and-versioning) | Built, awaiting the owner's review: shareable modules (sources, lockfile, integrity), how `apiVersion` is enforced, protocol negotiation |
| [Security & secrets handling](Plans-Security) | Threat model, `secret: true` guarantees, disclosure process |
| [Run safety](Plans-Run-safety) | Built: state and locking, resume, rollback, drift, policy checks, values handed between stages |
| [Reporting](Plans-Reporting) | Built: streaming, report files, sinks, and the report server |
| [Language expansion](Plans-Language-expansion) (accepted; phases 1, 2 and most of 6a built) | Expressions and functions, conditions, templating, configurations with inputs, endpoints and inventory, secrets, workflows |
| [Decision records](Decisions) | Design choices made while building, one record each, with whether the owner has accepted them |

## Contributing

| | |
|---|---|
| [`CONTRIBUTING.md`](https://github.com/ZanattaMichael/meridian-core/blob/main/CONTRIBUTING.md) | from a fresh clone to a merged pull request: set up, the checks, review, and the changes that need a second reviewer |
| [Writing a plugin](Contributing-Writing-a-plugin) | add a tool to Meridian, step by step, starting from a template that already works |
| [How Meridian is tested](Contributing-Testing) | unit tests and golden files, property tests, cross-target conformance, examples, coverage; and how to add to each |
| [Real-tool tests](Contributing-Real-tool-tests) | what each target is tested against for real, what that proves and what it cannot, and the settings the Azure job needs |
| [Releasing](Contributing-Releasing) | what the release pipeline builds and checks, the settings a release needs, and the steps to cut one |
| [Code of Conduct](https://github.com/ZanattaMichael/meridian-core/blob/main/CODE_OF_CONDUCT.md) | how we treat each other |

Security reports go through [`SECURITY.md`](https://github.com/ZanattaMichael/meridian-core/blob/main/SECURITY.md), not the issue tracker.

These pages are published as [the documentation site](https://zanattamichael.github.io/meridian-core/)
and as the repository's [wiki](https://github.com/ZanattaMichael/meridian-core/wiki) by a
pipeline; [how the documentation is published](Contributing-Documentation-site)
describes it, what a new page needs, and how the graphics and the animated theme are made.

## Reading order

New to the project: start with the design plan's problem statement and guiding
principles (§1–§2), then the IR schema overview (§4). Everything else is downstream of
those.
