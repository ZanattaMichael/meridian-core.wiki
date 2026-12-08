<!-- Generated from docs/reference/capability-matrix.md. Edit that file, not this page. -->
<p align="right"><a href="https://zanattamichael.github.io/meridian-core/reference/capability-matrix.html">Read this page on the documentation site</a></p>

# Capability matrix

What each target can express, as each plugin itself declares it. This page is
generated: `crates/meridian-cli/tests/capability_matrix.rs` writes it from the
plugins and fails when it is out of date, so it cannot drift from the code.

A cell that says **no** is not a missing feature waiting to be papered over.
A document that asks a target for something it cannot do is refused when it is
compiled, with the reason. Each target's own page says how it does what it can.

- **notifies** is *native* when the tool has its own way to react to a change,
  and *synthetic* when Meridian builds the reaction out of something else the
  tool has. A synthetic notify shows up in the tool's own output, and the
  target's page says what it looks like. *Meridian-run* means the plugin
  performs the action after the stage applies, when the tool can do neither.
  See [Meridian-run notifies](Concepts-Dependencies#meridian-run-notifies).
- **runtimeWhen** is a condition the tool checks on the node at the moment it
  applies a resource.
- **plan** asks the tool what an apply would change, without changing it.
- **saved plan** is how `meridian apply --plan` holds the target to its
  plan, after checking the artifact hash: *yes*, the tool saves its own plan
  and applies exactly that; *guarded* (Meridian-run), the target is planned
  again and the apply refused when the changes differ. See
  [a saved plan](Operations-Pull-requests).
- **outputs** are values a later stage of a workflow can read.
- **destroy** says `meridian destroy` removes what the stage applied. *yes*
  means the plugin compiles and applies the tool's own teardown; a plugin that
  answers **no** keeps its stages in place, because the tool keeps no record of
  what it made. See [Destroying what was applied](Operations-Destroying).
- **inspect** says `meridian inspect` can read one resource of the target as
  it is now, without changing it. See [`meridian inspect`](Reference-Cli#inspect).
- **inputs** says the target hands its tool the values a document's
  `spec.imports` brings from other documents, as the tool's own variables or
  parameters.
- **secrets** says a param may hold a secret: the target compiles a
  reference to it, never the value, and hands the value to its tool by a
  private channel when it runs. See
  [Secrets](Reference-Dsl-Secrets#handing-a-secret-to-a-tool).
- **credentials** says the target reaches its host as the credential
  `spec.targetHost.credential` names: it compiles the credential's plain
  fields, such as the user, and hands its secret fields to the tool by a
  private channel when it runs. See
  [Credentials](Reference-Dsl-Credentials).
- **cloud** says the target reaches its cloud as the credential
  `spec.endpoint.credential` names (an `aws`, `azure` or `gcp` credential):
  it hands the credential to its tool in the tool's own environment, the
  one way the providers take a login, and the plan line says so. See
  [Reaching a cloud as a credential](Reference-Dsl-Credentials#reaching-a-cloud-as-a-credential).
- **adopt** is what the target does with a resource's `adopt`: *import*
  compiles it into the tool's own import, so the tool takes the existing
  thing into its state; *converge* means the tool keeps no state and makes
  the thing what the document says whether it existed or not, so `adopt`
  changes nothing; *replace* (the author writes `adopt: replace`) means the
  tool cannot take the existing thing as it is, so Meridian removes it and
  makes it again from the document; *no* refuses it. See
  [Adopting what exists](Reference-Dsl-Resources#adopting-what-exists).
- **import** is what `meridian import` can read of the tool's existing
  configuration and turn into a document for the target. See
  [Importing existing configuration](Operations-Importing).
- **schemas** says the plugin exports its tool's own resource schemas, so
  `meridian schema sync` can cache them for the editor tools. See
  [Tool schemas](Tooling-Schema-sync).

| Target | Category | Resource types | notifies | runtimeWhen | plan | saved plan | apply | destroy | outputs | inspect | inputs | secrets | credentials | cloud | adopt | import | schemas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [ansible](Targets-Ansible) | configuration-management | `‹namespace›.‹collection›.‹module›`, `cron`, `exec`, `file`, `group`, `mount`, `package`, `packageRepository`, `service`, `user` | native | yes | yes | guarded | yes | yes | no | yes | no | yes | yes | no | converge | Ansible playbooks and task files | yes |
| [arm](Targets-Arm) | infrastructure-as-code | `‹Namespace›/‹type›`, `address`, `deployment`, `disk`, `dnsRecord`, `firewall`, `network`, `objectStore`, `parameter`, `subnet`, `vm` | Meridian-run | no | yes | guarded | yes | yes | yes | yes | yes | yes | no | no | converge | no | yes |
| [bicep](Targets-Bicep) | infrastructure-as-code | `‹Namespace›/‹type›@‹api-version›`, `address`, `deployment`, `disk`, `dnsRecord`, `firewall`, `network`, `objectStore`, `subnet`, `vm` | Meridian-run | no | yes | guarded | yes | yes | yes | yes | no | yes | no | no | converge | no | yes |
| [chef](Targets-Chef) | configuration-management | `‹resource›`, `cron`, `exec`, `file`, `group`, `mount`, `package`, `packageRepository`, `service`, `user` | native | yes | yes | guarded | yes | yes | no | yes | no | yes | yes | no | converge | no | yes |
| [cloud-init](Targets-Cloud-init) | configuration-management | `‹module›`, `cron`, `exec`, `file`, `group`, `mount`, `package`, `packageRepository`, `service`, `user` | synthetic | no | yes | guarded | yes | no | yes | no | no | yes | no | no | no | no | yes |
| [cloudformation](Targets-Cloudformation) | infrastructure-as-code | `‹Vendor›::‹Service›::‹Type›`, `address`, `disk`, `dnsRecord`, `firewall`, `network`, `objectStore`, `stack`, `subnet`, `vm` | Meridian-run | no | yes | yes | yes | yes | yes | yes | no | yes | no | yes | no | no | yes |
| [docker](Targets-Docker) | containerization | `config`, `network`, `project`, `secret`, `service`, `volume` | native and synthetic | no | yes | guarded | yes | yes | yes | yes | no | yes | no | no | replace | Compose files | yes |
| [dsc](Targets-Dsc) | configuration-management | `‹Module›/‹Resource›`, `runner` | native | yes | yes | guarded | yes | yes | no | yes | no | no | no | no | converge | PowerShell DSC configurations; DSC v3 configuration documents and DscPipelineRunner projects | yes |
| [helm](Targets-Helm) | container-orchestration | `‹apiVersion›/‹Kind›`, `chart`, `kustomization`, `release`, `values` | synthetic | no | yes | guarded | yes | yes | yes | yes | no | yes | no | no | no | no | yes |
| [kubernetes](Targets-Kubernetes) | container-orchestration | `‹apiVersion›/‹Kind›`, `cluster` | synthetic | no | yes | guarded | yes | yes | yes | yes | no | yes | no | no | converge | Kubernetes manifests | yes |
| [opentofu](Targets-Opentofu) | infrastructure-as-code | `‹provider›_‹type›`, `address`, `backend`, `data.‹type›`, `disk`, `dnsRecord`, `encryption`, `ephemeral.‹type›`, `firewall`, `local`, `module`, `network`, `objectStore`, `provider`, `subnet`, `variable`, `vm` | synthetic | no | yes | yes | yes | yes | yes | yes | yes | yes | no | yes | import | OpenTofu configuration files; OpenTofu configuration files in the JSON syntax | yes |
| [openvox](Targets-Openvox) | configuration-management | `‹module›::‹type›`, `‹type›`, `cron`, `exec`, `file`, `group`, `mount`, `package`, `packageRepository`, `service`, `user` | native | no | yes | guarded | yes | yes | no | yes | no | yes | yes | no | converge | no | yes |
| [packer](Targets-Packer) | infrastructure-as-code | `data.‹type›`, `error-cleanup-provisioner.‹type›`, `local`, `plugin`, `post-processor.‹type›`, `provisioner.‹type›`, `source.‹builder›`, `variable` | no | no | yes | guarded | yes | no | yes | no | yes | yes | no | yes | no | no | no |
| [podman](Targets-Podman) | containerization | `build`, `container`, `image`, `kube`, `network`, `pod`, `volume` | native | no | yes | guarded | yes | yes | yes | yes | no | yes | yes | no | no | no | no |
| [pulumi](Targets-Pulumi) | infrastructure-as-code | `‹package›:‹module›:‹Type›`, `address`, `config`, `disk`, `dnsRecord`, `firewall`, `invoke.‹function›`, `network`, `objectStore`, `stack`, `subnet`, `vm` | synthetic and Meridian-run | no | yes | yes | yes | yes | yes | yes | yes | yes | no | yes | import | no | yes |
| [puppet](Targets-Puppet) | configuration-management | `‹module›::‹type›`, `‹type›`, `cron`, `exec`, `file`, `group`, `mount`, `package`, `packageRepository`, `service`, `user` | native | no | yes | guarded | yes | yes | no | yes | no | yes | yes | no | converge | no | yes |
| [salt](Targets-Salt) | configuration-management | `‹module›.‹function›`, `cron`, `exec`, `file`, `group`, `mount`, `package`, `packageRepository`, `service`, `user` | native | yes | yes | guarded | yes | yes | no | yes | no | yes | yes | no | converge | no | yes |
| [terraform](Targets-Terraform) | infrastructure-as-code | `‹provider›_‹type›`, `address`, `backend`, `data.‹type›`, `disk`, `dnsRecord`, `firewall`, `local`, `module`, `network`, `objectStore`, `provider`, `subnet`, `variable`, `vm` | synthetic | no | yes | yes | yes | yes | yes | yes | yes | yes | no | yes | import | Terraform configuration files; Terraform configuration files in the JSON syntax | yes |

## `--tool-debug`

What each level of [`--tool-debug`](Reference-Cli#asking-a-tool-for-more-output)
adds to the target's tool. A level above the last one a target has uses its
last; *none* means the target has no debug output and the flag is warned
about.

| Target | 1 | 2 | 3 |
|---|---|---|---|
| [ansible](Targets-Ansible) | `-v` | `-vvv` | `-vvvv` |
| [arm](Targets-Arm) | `--verbose` | `--debug` | as 2 |
| [bicep](Targets-Bicep) | `--verbose` | `--debug` | as 2 |
| [chef](Targets-Chef) | `-l info; chef-run: [log] level info` | `-l debug; chef-run: [log] level debug` | `-l trace; chef-run: [log] level debug` |
| [cloud-init](Targets-Cloud-init) | `--debug` | as 1 | as 1 |
| [cloudformation](Targets-Cloudformation) | `--debug` | as 1 | as 1 |
| [docker](Targets-Docker) | `--log-level debug` | as 1 | as 1 |
| [dsc](Targets-Dsc) | `$VerbosePreference = 'Continue'` | `$VerbosePreference = 'Continue' $DebugPreference = 'Continue'` | as 2 |
| [helm](Targets-Helm) | `--debug` | as 1 | as 1 |
| [kubernetes](Targets-Kubernetes) | `-v=4` | `-v=6` | `-v=8` |
| [opentofu](Targets-Opentofu) | `TF_LOG=INFO` | `TF_LOG=DEBUG` | `TF_LOG=TRACE` |
| [openvox](Targets-Openvox) | `--evaltrace; bolt: --log-level info` | `--debug; bolt: --log-level debug` | `--debug --trace; bolt: --log-level trace` |
| [packer](Targets-Packer) | `PACKER_LOG=1` | as 1 | as 1 |
| [podman](Targets-Podman) | `100 journal lines of a unit that fails` | `100 journal lines and systemctl status of a unit that fails` | `100 journal lines and systemctl status of a unit that fails, and every unit Quadlet generates` |
| [pulumi](Targets-Pulumi) | `-v=3 --logtostderr` | `-v=6 --logtostderr` | `-v=9 --logtostderr` |
| [puppet](Targets-Puppet) | `--evaltrace; bolt: --log-level info` | `--debug; bolt: --log-level debug` | `--debug --trace; bolt: --log-level trace` |
| [salt](Targets-Salt) | `-l info` | `-l debug` | `-l trace` |
| [terraform](Targets-Terraform) | `TF_LOG=INFO` | `TF_LOG=DEBUG` | `TF_LOG=TRACE` |
