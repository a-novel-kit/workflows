# Repository-class Renovate configuration

Choose the repository's class, as a-novel/infra's GitHub root records it: `service`, `platform`,
`library`, `infra`, `workflows` or `meta`. Each class inherits `base`, which owns the common update policy.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>a-novel-kit/workflows//renovate/service#v1.87.2"]
}
```

Pin the preset to the same workflows release as the repository's actions. Renovate's config manager
moves the preset reference in the same workflows update group, and relative references inside a preset
inherit its release tag.

The base preset rebases an update branch whenever it falls behind the target branch, merge queue or
not. A failing update then picks up the fixes the target branch already merged, at the cost of extra
CI runs when the target moves.

The base preset also runs lockfile maintenance before 05:00 each day, in Renovate's configured
timezone, UTC by default. It refreshes supported lockfiles within their manifest constraints, so a
transitive fix lands without waiting for a direct dependency bump.

Renovate selects a GitHub release no sooner than one hour after publication, which gives its binary
assets and checksums time to finish uploading. The delay applies to every `github-releases`
dependency and to the release-file datasources below, on top of Renovate's release-age buffer.

A third-party action runs from the commit its release named. Renovate pins each one as
`owner/repo@<sha> # vX.Y.Z` and moves the commit and the version together, three days after the
release. An update that keeps the version and changes the commit means the upstream tag was moved,
so it waits for a reviewer instead of merging on its own. The `a-novel-kit/workflows` references
stay on release tags. The images and runners a workflow names do not wait.

The fleet's scanner versions live in kit/workflows: each lint action keeps its default as an annotated
`version:` key, with `sha256:` for a downloaded binary, in its install step's `env`, and the base
preset's workflow regex reads those keys in the action manifests as well as in workflows. A
repository that pins its own version in a `with:` block follows the same rules.

A scanner image pinned in a workflow's `with:` block carries its digest after the tag, so a moved tag
changes nothing the job runs. Renovate moves the digest with the tag. An update that keeps the tag and
changes the digest merges on its own, since publishers rebuild image tags as routine:

```yaml
# renovate: datasource=docker depName=ghcr.io/zizmorcore/zizmor
version: "1.31.1@sha256:42d409dbb851d4c5d35a058cf042b828bea1e3f2884378c526eb0974780e18d9"
```

A workflow pin of a downloaded tool carries the SHA-256 of its release file on the line after
`version`. The `custom.shellcheck` and `custom.hadolint` datasources read that file's digest from
GitHub's release API, so one update moves the version and the hash. An update that keeps the version
and changes the hash means someone replaced the release's files, so it waits for a reviewer, as do
the database preset's pgBackRest and apko hashes.

```yaml
# renovate: datasource=custom.hadolint depName=hadolint/hadolint
version: "2.15.1"
sha256: "c7187db94eeeeca956519a6af171adc31453941a1e777961f6e680f697c8c507"
```

A Go module waits three days after its release. A security fix skips the wait, through GitHub's
vulnerability alerts and OSV.

An npm package waits three days as well. That wait stays at or above pnpm's own `minimumReleaseAge`,
so Renovate opens no update that pnpm still holds back. The workspaces leave pnpm's value at its
built-in default of one day, and exempt the first-party scopes through `minimumReleaseAgeExclude`.

Docker images do not wait. A release Renovate cannot date never clears a wait, and Docker Hub lists
at most 1,000 tags to an anonymous client, so Renovate has no date for node or golang.

A first-party version skips every release-age gate. Any workflow run of a repository can publish its
packages, so the auto-approver merges a first-party version only with its release proof: an
attestation over its bytes from the producer's `release.yaml`, or its `main.yaml` where that file
builds the release images, at the version's tag, and an immutable Release from the org's release App. Compose files and Dockerfiles pin first-party images by digest,
so a moved tag changes nothing a consumer runs. A composite-action input default gets its digest by
hand once, and its manager then moves the digest with the tag.

Each service's Go module, npm client and images update in one PR, because a module must ship with
its matching images. Renovate runs every artifact update in a grouped branch with the configuration
of its first upgrade by name, usually an image, so these groups carry both `go mod tidy` and
`pnpm dedupe` for their members. The same applies to the golang image in the `go toolchain` group
and the Playwright image pin in `playwright runtime`.

The `go` directive in `go.mod` reads its versions from the golang image's alpine tags, not from
go.dev. Docker Hub publishes a Go release a day or more after go.dev does, and the image builds with
`GOTOOLCHAIN=local`, so a directive ahead of the image fails every image build. The directive and
the image therefore move together, once the image exists.

A workflow that runs in the Playwright container annotates the image, so its tag follows npm's
`playwright` releases:

```yaml
container:
  # renovate: datasource=npm depName=playwright
  image: mcr.microsoft.com/playwright:v1.63.0-noble
```

The registry publishes no release dates, so the preset disables Renovate's docker lookup for this
image, and an unannotated tag never updates. An annotated tag clears the same npm release-age gate
as the package and lands in the same commit.

The package manager refreshes an npm lockfile, so a cooldown on transitive packages belongs in the
package manager, such as pnpm's `minimumReleaseAge`. Renovate's own `minimumReleaseAge` does not cover
lockfile maintenance.

| Class       | Additional configuration                                                                                                            |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `service`   | Podman Compose and isolated Go tool modules; standard service regeneration; database dependency detection.                          |
| `library`   | Isolated Go tool modules, standard linter/test-tool updates, npm deduplication and peer-dependency updates. Includes the stack CLI. |
| `platform`  | npm deduplication and peer-dependency updates.                                                                                      |
| `workflows` | Common base.                                                                                                                        |
| `infra`     | Common base; deployment-specific policy remains in the repository.                                                                  |
| `meta`      | Common base for organization configuration repositories.                                                                            |

## Protobuf regeneration

A repository that generates protobuf code with a `buf.mod` tool module adds the `protobuf` preset
beside its class, pinned to the same release:

```json
{
  "extends": [
    "github>a-novel-kit/workflows//renovate/service#v1.87.2",
    "github>a-novel-kit/workflows//renovate/protobuf#v1.87.2"
  ]
}
```

When a root `go.mod` update moves `google.golang.org/protobuf`, the preset runs
`go tool -modfile=buf.mod buf generate` in the update branch, so the generated code stays in step with
the generator. The repository's `allowed_commands` must permit it. The preset is opt-in, because a
class does not say whether a repository generates protobuf code, and the command fails without
`buf.mod`.

## Runner configuration

The shared action loads its operator settings from `generic-actions/renovate/config.json`. The
repository's `renovate.json`, which extends its class preset, is its only update policy:

```yaml
- uses: a-novel-kit/workflows/generic-actions/renovate@v1.87.2
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    app_private_key: ${{ secrets.DEPENDENCY_BOT_PRIVATE_KEY }}
    client_id: ${{ vars.DEPENDENCY_BOT_CLIENT_ID }}
```

The `repository_config` input is deprecated and ignored.

The environment supplies credentials, the current repository, logging and the caller's overrides.
The runner JSON holds the install behavior, the credential-forwarding templates and the default
command allowlist. `allowed_commands` replaces that allowlist: an empty input keeps the default, and
`[]` disables post-upgrade commands. Presets request regeneration tasks, and the allowlist decides
which of them run.

## Local configuration

Keep nonstandard architecture or registry choices, compatibility exceptions and repository-specific
generation paths in the consumer. Matching package rules merge in order, repository rules after
presets. Remove local rules and managers that the class preset carries, since they would apply twice.

The service and library classes share `go-tools`, which matches each Go tool modfile in any
directory, runs its post-upgrade commands in that directory, and isolates each Go tool module in its
own branch. The service class includes `database`, which updates apko and pinned APK packages and groups
PostgreSQL runtime packages. Its pgBackRest and apko managers update a version and its
SHA-256 together: pgBackRest's source archive, and apko's `checksums.txt`, which covers the
release binary of every architecture. Both accept only stable releases with a matching asset and
valid digest. The custom datasources use Renovate's experimental custom datasource support.

The database preset points APK lookups in `builds/database.apko.yaml` at
`https://packages.wolfi.dev/os?arch=x86_64`, so a standard Wolfi service needs only the class preset.
The rule stays inactive until a service adopts the Wolfi image, and other APK files keep their own
registries. A consumer on another registry or architecture overrides `registryUrls` for that file and
datasource, with `arch=aarch64` for ARM64.

## Changing a preset

A preset change reaches a repository in two Renovate runs: the first proposes the bump of the pinned
workflows release, and the next regenerates the repository's branches under the new preset.

- **Hold a bad release with `allowedVersions`**, a range that excludes that one release, and say in
  the rule's description when to drop it.
- **Leave pnpm overrides to `node-actions/audit`.** Renovate is disabled for the `pnpm.overrides`,
  `overrides` and `pnpm-workspace.overrides` dependency types. A security update still moves an
  override whose value is itself vulnerable, to the minimal fixed version.
- **Let one manager read a pinned line.** A repository's regex manager that matches a `version:` line
  but not its digest wins the replacement: the update moves the tag, keeps the old digest, and the job
  runs the old image under the new label. A repository manager matches only what the base preset does
  not read, such as a prefixed `tflint_version`.

### One branch carries one configuration

Renovate runs a branch's artifact updates with the configuration of its first upgrade by `depName`.
`matchFileNames` does not scope `goGetDirs`, `postUpgradeTasks` or `postUpdateOptions` within a
branch, so a modfile sharing a branch can impose its options on another and silently drop
`go mod tidy`.

- **Give every Go tool modfile its own `additionalBranchPrefix`**, such as `golangci-lint-`,
  `gotestsum-`, `govulncheck-`, `buf-` or `mockery-`. Never add a modfile to
  `gomod.managerFilePatterns` without one: `tests/renovate.test.mjs` fails when one is missing.
- **The `go-tools` rules match their modfile in any directory** and run its post-upgrade commands
  there (`workingDirTemplate: "{{{packageFileDir}}}"`), so a module in a subdirectory, such as the
  stack's `cli/`, needs no copy of them. The same tool's modfile in two directories shares one branch,
  which takes its configuration from the first upgrade on it.
- **A group spanning managers carries the union of options on its group rule**, such as a service's
  module, images and npm client. `postUpdateOptions` concatenates across rules, while `goGetDirs`,
  `postUpgradeTasks` and `groupName` take the last matching rule.
- **A group that must keep its npm members sits after the npm `javascript dependencies` catch-all**,
  as the service groups and `a-novel-kit uikit` do. The catch-all takes the npm minors and patches of
  every group above it. `nodelib` ships only npm packages and its rule sits above the catch-all, so
  its minors and patches join the `javascript dependencies` pull request, and only a major opens the
  `nodelib` group.
- **A group never waits for a member that is not yet published.** When one version must exist in two
  registries, as the `go` directive must exist as a golang alpine image, have one dependency read the
  other's releases with `overrideDatasource`, `overridePackageName` and `extractVersion`. A release
  age only guesses the lag, and the group splits whenever the other member arrives first.

### Indirect Go requirements

Renovate's gomod manager disables `// indirect` requirements. Enable one only where staying behind
breaks something:

- The Bun group enables its dialects, which must match the core version.
- `golang.org/x/tools` is enabled in `golangci-lint.mod` and `mockery.mod`. Type-checking tools read
  the compiler's export data through it, and a Go patch release can raise that format, which fails
  `generated-go` with `export data version N is greater than maximum supported`.
- `osvVulnerabilityAlerts`, with `vulnerabilityAlerts.enabled`, opens a `[security]` pull request for
  a vulnerable indirect module, and only for that one, once per modfile.

### Release age

- **A security fix skips every gate.** `vulnerabilityAlerts` is mergeable, so the base preset's object
  keeps Renovate's default `minimumReleaseAge: null`, and both GitHub and OSV alerts force that object
  onto their update. Never set a release age inside it. Neither source covers the Go toolchain, so a
  gate on the `go` directive or the golang image would hold every Go security release.
- **A release without a timestamp never passes a gate.** Under the default
  `minimumReleaseAgeBehaviour: timestamp-required`, Renovate never creates its branch. GHCR and MCR
  images, lockfile maintenance, and the images and runners a workflow names carry none, so keep the
  gate off them.
- **Lockfile maintenance obeys only pnpm's shorter release age**, so it moves a range past the version
  the group's pull request still offers. Inside one lockstep group, such as `vitest monorepo`, every
  repository uses one specifier form: all exact, or all the same range. A preset
  `rangeStrategy: "pin"` cannot enforce it: its pin update and the group's own update collide in one
  branch, the pin wins, and the group splits the family the other way.

### Release files pinned by hash

- **Each tool has a custom datasource** in `renovate/base.json` that reads its file's `digest` from
  GitHub's releases API, and lists only the releases that carry one. A new tool adds its own, modeled
  on `shellcheck` and `hadolint`, and joins the one-hour `github-releases` delay, which
  `tests/renovate.test.mjs` checks.
- **A digest update waits for a reviewer.** It keeps the version and changes the bytes, so someone
  replaced the release's files. The digest review rule matches `custom.regex` as well as
  `github-actions`.
- **Prove a new datasource** with a scratch repository pinned one release back, as
  [Proving a rule](#proving-a-rule) shows: the lookup moves the version and the digest together.

## Validation

`tests/renovate.test.mjs` covers the shipped managers and policy. The `lint-renovate` CI job runs
Renovate's strict configuration validator on every preset and on the runner configuration, with the
Renovate action version production uses. It resolves each preset's full inheritance from the tested
commit.

Before a release, check the consumer overrides that meet a changed policy: group precedence, local
exceptions, command permissions, duplicate managers and preset-tag updates.

### Proving a rule

A green Renovate pull request does not prove a rule, because branch order changes the outcome. Run the
pinned Renovate CLI against a scratch repository holding the relevant manifests, with the preset as
its `renovate.json`:

```bash
LOG_LEVEL=debug LOG_FORMAT=json GITHUB_COM_TOKEN="$(gh auth token)" \
  renovate --platform=local --dry-run=lookup > renovate.log
jq -r 'select(.msg | test("flattened updates")) | .msg' renovate.log
```

Compare it with a run without the rule. The `packageFiles with updates` entry shows each dependency's
`updates`, `pendingChecks` and `branchName`.

- Before adding a release age, find the releases Renovate cannot date. Each debug entry containing
  `do not have a releaseTimestamp` names some, and none of them ever clears the gate.
- To prove a bypass or an exemption, stretch the gate to `3650 days`. Every ordinary update then stays
  pending, so an update that comes out ready passed through the bypass.
