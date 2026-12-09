# Contributing to workflows

Every repository of the `a-novel` and `a-novel-kit` organizations builds its CI from this one.
Composite actions package the steps of a job, reusable workflows package whole jobs, and
[Renovate presets](./docs/renovate-presets.md) carry the shared dependency policy. A repository
references them by path, pinned to a release tag, instead of copying CI logic.

This guide covers what is specific to `workflows`. Read the [README](./README.md) first: it says how
callers pin and call each action. The [developer guide](https://a-novel-kit.github.io/stack/)
sets up the platform, its [Workflows](https://a-novel-kit.github.io/stack/practices/workflows) page
covers the caller workflows every repository writes, and the
[architecture](https://a-novel-kit.github.io/stack/architecture/#tooling)
places this repository in the tooling layer.

## Where things live

| Path                              | Holds                                                                       |
| --------------------------------- | --------------------------------------------------------------------------- |
| `<group>/<name>/action.yaml`      | One composite action, with its scripts beside it or in its group directory. |
| `.github/workflows/*-run.yaml`    | The reusable workflows other repositories call.                             |
| `.github/workflows/`, other files | This repository's own CI and release, and its governance callers.           |
| `renovate/`                       | The Renovate presets, one per repository class plus shared parts.           |
| `docs/migrations/`                | One guide per release that asks callers to change something.                |
| `tests/`                          | The regression suites for the actions, workflows and presets.               |

The groups are `build-actions`, `generic-actions`, `github-pages-actions`, `go-actions`,
`node-actions`, `publish-actions` and `security-actions`.

GitHub shows each action's `name` and `description` to its callers, and the README catalog copies them
by hand. Update the README in the same change.

## Versioning

One `v*` tag releases every action, workflow and preset together. A maintainer cuts a release from
**Actions** → **release** → **Run workflow**; release-core sizes the bump from the commits since the
last tag. The run executes `publish-actions/release-core` in the protected `release` environment.
Never run it to test a change: its `dry_run` input shows what a cut would do.

An action that calls a sibling references it by tag, as `a-novel-kit/workflows/<group>/<name>@<tag>`,
so a release always runs its own siblings. A relative `./` path would resolve against the caller's
checkout, which holds no such action. The release rewrites those pins to its new tag, together with
the versions in the README, the presets guide and this repository's own `renovate.json`. A Renovate
pull request bumping `a-novel-kit/workflows` inside this repository means a self-reference escaped
that stamp.

A script that several actions share loads through `$GITHUB_ACTION_PATH`, as the security actions load
`security-actions/run-scan.mjs`. The runner downloads the whole repository at the action's tag, so a
Bash step sources a helper beside the action folders with
`source "$GITHUB_ACTION_PATH/../landing.sh"`, under a `# shellcheck source=/dev/null` directive. The
landing actions source `generic-actions/landing.sh` for the kill-switch predicate and the paginated
pull request search, and review-gate and revoke-labels read the fleet's privileged labels from
`generic-actions/privileged-labels.txt`. A deprecated name stays as an alias that runs its successor,
until the next major removes it.

A third-party action is pinned to its release commit, as `owner/repo@<sha> # vX.Y.Z`, because many
of these actions run beside an App's private key, and a moved tag must not change what they run.
`pnpm lint` rejects any other form in an action manifest, and Renovate keeps the pins current.

A change that callers must act on, such as a renamed input or a new preferred path, adds to
`docs/migrations/NEXT.md`, which the release names after its version and indexes.

## Writing an action

```yaml
name: board-write
description: >
  One-line purpose, then the rationale a caller needs. This text is the README catalog entry.

inputs:
  client_id:
    required: true
    description: What it is and why the action needs it.
  dry_run:
    required: false
    default: "false"
    description: When "true", log the change that would be made without writing it.

outputs:
  changed:
    description: '"true" if the field was mutated.'
    value: ${{ steps.write.outputs.changed }}

runs:
  using: composite
  steps:
    - name: Write the field
      id: write
      shell: bash
      env:
        PROJECT_ID: ${{ inputs.project_id }}
      run: |
        set -euo pipefail
        ...
```

- **Name inputs in `snake_case`, each with a `description`.** GitHub prints it, and the README copies
  it, so an inaccurate one spreads.
- **Pass booleans as the strings `"true"` and `"false"`.** An action has no boolean input type.
- **Declare `shell: bash` on every `run:` step.** A composite action has no default shell, and a step
  without one fails to load.
- **Pass values into a script through `env:`**, and read them as shell variables. A value
  interpolated into the script body would run as code.
- **Start each script with `set -euo pipefail`.** Report a failure with `::error::`, so it shows as an
  annotation, and write the results an operator reads to `$GITHUB_STEP_SUMMARY`.
- **Stop an action through an output.** A composite action has no early return: an `exit 0` ends
  only its own step. A guard sets an output, and every later step carries an `if:` on it, as
  `derive-status` threads `halted` into both of its `board-write` steps.
- **Mint the narrowest App token the step needs.** `actions/create-github-app-token` takes
  `permission-*` inputs, such as `permission-organization-projects: write`, which bounds a leaked token
  to one operation. When the reads span the organization but a write lands in one repository, mint
  the write as its own token with `repositories:`, as `merge-gate` does for its check.
- **Read every list in one call.** Both organizations share a token's rate limit. Read with
  `--paginate` and `per_page=100`, or one GraphQL query, then filter with one `jq`. The REST default
  page holds 30 items.
- **Record a zizmor exception on the line it flags**, as `# zizmor: ignore[<audit>] <reason>`, such as
  the `owner:` line of an organization-wide token. A `run: |` line takes the comment for its whole
  block. The config's `ignore` list matches file names, and every manifest is called `action.yaml`.

### Contexts an action cannot read

GitHub evaluates every `${{ }}` of the manifest when it loads the action: input descriptions, `run:`
strings and the Bash comments inside them. An action has no `vars`, `secrets`, `needs`, `matrix` or
`strategy` context, so one such expression anywhere in the file fails every caller with
`Unrecognized named-value`. The contexts it reads are `inputs`, `github`, `steps`, `runner`, `env`
and `job.container`, with `toJSON()`, `always()`, `success()` and `failure()`.

To document a caller's syntax, write the context as plain text. The `kill_switch` descriptions of
`merge-gate` and `board-write` name the `vars` context that way, without `${{ }}`.

The pull request that introduces such an expression stays green: this repository's governance callers
stay on the previous release, and its `main.yaml` loads from the branch only the actions its own jobs
run (`setup-node`, `lint-shell`, `lint-workflows` and `scan-secrets`). The break surfaces when a
consumer pins the new tag, which once took `merge-gate` offline in both organizations until the next
patch. `pnpm lint` therefore parses every composite manifest for these
contexts (`.github/scripts/lint-action-manifests.mjs`), and the required `lint-js` job runs it.

### Checkouts

An action a job runs alone (the lint and check actions, `docker`, `publish-api-docs`) checks the
repository out first, with `persist-credentials: false`, as `lint-go` does. A job without a checkout
would otherwise scan an empty workspace and pass, so `tests/action-behavior.test.mjs` lists these
actions: add a new one there. That checkout removes untracked files, so an action that inspects what
earlier steps left, or needs the caller's history, reads the job's own checkout instead:
`check-changes`, `check-append-only`, `refresh-apko-locks`, `compose-up`, and `test-go` with
`skip_setup`.

### Tool pins

Check every tool an action installs against a pin its release cannot rewrite. Whoever can replace a
release's files can replace the checksum published beside them too.

- **A Go tool installs with `go install <module>@v<version>`**, which builds the source Go's checksum
  database recorded, as `scan-secrets` builds gitleaks and `refresh-apko-locks` builds apko. The step
  sets `GOPROXY: "https://proxy.golang.org|direct"`: `go install` never retries, and the pipe sends a
  proxy error to the module's origin, which the checksum database still checks. Every Go step that
  fetches modules sets it too.
- **A downloaded binary passes `sha256sum --check` before it runs.** A custom datasource in the base
  Renovate preset moves the hash with the version, as the
  [presets guide](./docs/renovate-presets.md#release-files-pinned-by-hash) describes.
- **A container image runs by digest**, as `<tag>@sha256:<digest>`, as in `lint-semgrep` and
  `lint-workflows`.

The default sits in the `env` of the step that fetches the tool, as an annotated `version:` key,
followed by `sha256:` for a downloaded binary. Those are the keys the base Renovate preset's workflow
regex reads, so Renovate moves the default here, and the step falls back to it when the caller passes
no `version`. `tests/renovate.test.mjs` checks that the regex reads exactly these defaults.

### Design notes behind the catalog

- **An image is releasable only once its attestation verifies.** `docker` fails the job after a push
  without SLSA provenance for the exact digest. When one is missing, fix the build path and publish a
  fresh SemVer release. Never backfill an attestation or move a tag.
- **`lint-go` never fails on a vulnerability.** The vulnerability database changes without a commit,
  and each Go security release flags the standard library until Renovate moves the `go` directive, so
  a gate would turn every repository red at once. The warnings reach the daily CI digest instead.
- **The security actions run offline**, so nothing outside the repository can stall them, which a
  required check needs.

## Reusable workflows

A reusable workflow, `.github/workflows/<name>-run.yaml` on `workflow_call`, packages whole jobs with
their own `permissions` and `secrets:` block. Inside it, `./` resolves against the caller's checkout,
so its nested actions are pinned by tag like any remote action. Its checks report as
`<caller-job> / <inner-job>`, which no required check matches, so a required check never sits behind
one.

## Governance engines

The governance workflows each repository carries, such as `gates.yaml` and
`auto-approve-dependabot.yaml`, are thin callers of the reusable workflows and actions here. Each
repository owns its callers and its `.github/CODEOWNERS`, so a change to a caller lands in every
repository that carries it, and an engine change ships once, in a release.

- **A workflow that reads a governance key runs the default branch's copy**, which no pull request can
  rewrite. `pull_request`, `pull_request_review` and `merge_group` run the pull request's own copy, so
  the gates take `pull_request_target`. `pr-relay.yaml`, which holds no permission and no secret,
  carries reviews and merge groups to them through `workflow_run`.
- **A relay run is only a wake-up signal.** `generic-actions/relay-context` admits a real review or
  merge group and reads the pull request's current head through the API. A job on these triggers never
  checks out or runs pull request code.
- **The `governance` environment holds the keys**, and a job names it with `deployment: false`. It
  admits only the refs the rulesets guard, so a feature branch that brings back an old workflow reads
  no key.
- **A dispatch that must stay with admins or maintainers runs `generic-actions/require-role` in
  every job that writes**, as `backport-run.yaml` does in `create-line` and `backport`. "Re-run this
  job" skips the jobs the chosen one needs, so a gate in an earlier job never sees the re-runner.
  `require-role` checks `github.triggering_actor`, because `github.actor` still names the original
  dispatcher on a rerun, and the role name, because the legacy permission field reports Maintain as
  `write`. A `workflow_run` inherits the upstream run's triggering actor. A dispatch with the workflow
  token runs as `github-actions[bot]`, which the check refuses: never exempt it, since any writer's
  branch workflow can dispatch as it.
- **A label approval binds one head.** A gate reads labels live through the API, and ignores them on
  a `synchronize` payload, since a rerun replays its original event. The label's removal after a push
  runs in a job holding `pull-requests: write`, and the label change runs the gate again.
- **`approve-pr` admits an admin**, core included through its organization role, and only for a pull
  request that same triggering actor opened. It fails closed.
- **A bot commits through GitHub's API.** The rulesets require signed commits, and GitHub signs only
  what an App creates through its API with no custom author. Build the commit with the Git Data API
  (`git/trees`, `git/commits`, then the ref), as `refresh-apko-locks` does. When only git can make
  the change, push it, then recreate the commit from its pushed tree, as `backport-run.yaml` does with
  a cherry-pick.
- **A bot's branch stays out of `renovate/`.** Renovate prunes the branches under its prefix that its
  configuration does not produce, and closes their pull requests. The Dependencies App's own pull
  requests use `chore/deps/`, which `notify.yaml` watches like Renovate's branches.

## Governance design rules

- **Land together or not at all.** Every landing mechanism enforces an Epic's atomic landing, or
  compensates for a violation of it.
- **The sweep is the floor, level-triggered.** The event-driven workflows are a fast path.
  `reconcile-board-run` derives the board and the `merge-gate` and `epic-freeze` checks again from the
  current state every 15 minutes, so a lost event delays a result and never loses it. Add no stateful
  shortcut: a decision reads the state as it is now, never a record of past events.
- **Fail toward holding.** When a gate cannot read what it needs, it holds the pull request. A search
  with a malformed `merged:` or `closed:` qualifier answers zero rows and no `errors` array, the same
  as an empty result, and an empty `merged` bucket would read as "nothing landed" and lift a freeze.
  Validate every interpolated value to an exact form, a full ISO-8601 instant for a date, and drop an
  unusable one for the unscoped query: over-detecting is safe, a silent all-clear is not.
- **Halting is fail-safe and cooperative.** The kill switch stops the automation, and revoking the App
  is for a real compromise. Recover a partial landing forward before rolling it back: a rollback is the
  last resort, and an admin approves it.
- **Poll from the last success.** GitHub starts scheduled workflows hours late. A poll reads the
  window since its caller's last successful run, as `notify-stuck-run` does, so a late or missed tick
  is caught up rather than lost. A workflow that must run on time trades `schedule:` for a Cloud
  Scheduler dispatch, as the guide's
  [Triggers](https://a-novel-kit.github.io/stack/practices/workflows#triggers) describes.

## Scripts and tests

Write scripts outside YAML as JavaScript modules (`.mjs`) for Node.js 24. A run block may use Bash.
Pass every input to it through `env:`, so a caller's value stays data.

The suites run on Node's built-in test runner. The Drive suites also need GNU `tar`, and the browser
suite needs Chromium:

```bash
pnpm install
pnpm exec playwright install chromium
a-novel test --type=pnpm -y
```

On a host without Chromium's system libraries, run the browser suite in the Playwright image of the
pinned version. The runner under test calls pnpm, so the container installs the pinned one first:

```bash
playwright="$(node -p "require('./package.json').devDependencies.playwright")"
pnpm="$(node -p "require('./package.json').packageManager")"
podman run --rm -v "$PWD:$PWD:z" -w "$PWD" -e PNPM="$pnpm" \
  "mcr.microsoft.com/playwright:v$playwright-noble" \
  sh -c 'npm install --global "$PNPM" && node --test tests/drive-browser.test.mjs'
```

`pnpm lint` checks formatting and that no composite manifest names a context it cannot read. CI also
audits the workflows with zizmor (`lint-workflows`) and shellchecks the Bash every run block ships
(`lint-shell` with `run_steps`), which extracts each block into its own file first. Its extraction
step needs `yq` v4:

```bash
tmp="$(mktemp -d)"
RUN_STEPS='*-actions/*/action.yaml .github/workflows/*.yaml' RUNNER_TEMP="$tmp" GITHUB_OUTPUT="$tmp/output" \
  bash -c "$(yq '.runs.steps[] | select(.name == "extract run steps") | .run' generic-actions/lint-shell/action.yaml)"
shellcheck "$tmp"/run-steps.*/*.sh
```

`scan-secrets` runs this branch's gitleaks action over the working tree, with the shipped baseline.

`tests/helpers.mjs` reads run blocks from the parsed YAML and gives each test an isolated workspace and
command stubs. The suites run the shipped code itself, with stubbed network commands, so no fixture
drifts. Prefer tests of a complete step's behavior, and extract a function only when the full step
would add unrelated setup. Keep a case for each distinct failure and security boundary, and leave out
assertions that restate configuration or repeat another test's outcome.

### Proving a change

- **Prove a refactor of an untested step against the old one.** Extract both `run:` scripts, stub the
  network commands (`gh`, `curl`, `gcloud`) with scripts that log their arguments, and compare the
  output, the step summary, the outputs and the call logs across scenarios. For a loop bound by a
  deadline, stub `sleep` and shorten the deadline in both copies.
- **A change to a shared action is proven by a consumer.** This repository's own pull request CI does
  not run most actions: a consumer pinning the released tag does.

## Pitfalls

- **A `pnpm <script>` step after a step that rewrote `pnpm-workspace.yaml`.** pnpm's verify-deps hook
  runs a frozen `pnpm install` before the script, which aborts with
  `ERR_PNPM_LOCKFILE_CONFIG_MISMATCH` when an earlier step, such as `pnpm audit --fix=override`, left
  the lockfile stale. `npm_config_frozen_lockfile: "false"` does not reach that install. Run
  `pnpm i --no-frozen-lockfile` first.
- **An artifact another job downloads, uploaded without `overwrite: true`.** A rerun's upload can
  carry a lower ID than an earlier attempt's, and `download-artifact` keeps the highest. The coverage
  uploads in `test-go`, `test-node` and `test-playwright` set it.
- **A cached image build that a secret should change.** BuildKit leaves secrets out of cache keys, and
  `docker` restores the layer cache the default branch writes, so a tag's build can reuse a layer built
  without the secret and skip the step it drives. A caller whose secret changes a step sets
  `cache: "false"`.

## Questions?

[Open an issue](https://github.com/a-novel-kit/workflows/issues) with the logs and the environment
details.
