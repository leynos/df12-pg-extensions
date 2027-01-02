# Developers guide

## Boundaries

Three artefacts have a contract with the consumer hook in
`pg-embed-setup-unpriv`, and changing any of them means changing the hook:

- **Archive layout**: regular files under `lib/` (one level) and
  `share/extension/` only. `scripts/archive_rules.py` is the publisher-side
  implementation; the hook carries the same rules.
- **Manifest schema**: `schema_version` 1 as produced by
  `scripts/build_manifest.py`. Adding a field is compatible; renaming or
  removing one, or changing the matching keys (`postgresql`, `target`, `file`,
  `sha256`, `files`), is a new schema version.
- **Asset names**: `<package>-<version>-pg<postgresql>-<target>.tar.gz` and
  the `.sha256` sidecars, from `Config.archive_name`.

## Configuration model

`extensions.toml` is the single source of truth, parsed by
`scripts/pgx_config.py` into frozen dataclasses:

| Table                | Dataclass                                           | Notes                                                                   |
| -------------------- | --------------------------------------------------- | ----------------------------------------------------------------------- |
| `[postgresql]`       | `Config.postgresql_versions`, `Config.releases_url` | Theseus releases and their download base                                |
| `[targets.<triple>]` | `Target`                                            | `runner` label and container `platform`                                 |
| `[build]`            | `Config.build_image`                                | Digest-pinned image; must contain `@sha256:`                            |
| `[smoke]`            | `SmokeLeg`                                          | The one leg pull requests build end to end                              |
| `[[extensions]]`     | `Extension`                                         | Pinned by `tag` and `commit`; `smoke_sql` runs after `CREATE EXTENSION` |

Every value is validated on load and any problem raises `ConfigError`; scripts
and tests never fall back to a default for a missing key.

## Scripts

| Script                          | Runs where | Purpose                                                                                                                     |
| ------------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| `scripts/matrix.py`             | runner     | Emits the build matrix (`{"include": [...]}`) or the smoke leg (`--smoke-leg`) as `key=value` lines                         |
| `scripts/build_extension.sh`    | runner     | Resolves the image from `extensions.toml`, forwards the leg's environment, runs the container                               |
| `scripts/build_in_container.sh` | container  | Fetches and verifies Theseus, checks out the pinned commit, builds with PGXS, packages `lib/` and `share/extension/`        |
| `scripts/smoke_test.sh`         | runner     | Installs an archive into a fresh Theseus tree and runs `CREATE EXTENSION` plus `smoke_sql`                                  |
| `scripts/build_manifest.py`     | runner     | `build`, `verify` and `check-archive`; `collect_extensions` is clock-free, the timestamp is injected by the `build` command |
| `scripts/release_metrics.py`    | runner     | Prints one bounded `release_verification` line per verification job outcome, refusing any label outside its closed set      |

Environment contract. Required by `build_extension.sh` and supplied by a matrix
leg (or the `--smoke-leg` output) with no fallback: `EXT_NAME`, `EXT_PACKAGE`,
`EXT_VERSION`, `EXT_REPOSITORY`, `EXT_TAG`, `EXT_COMMIT`, `PG_VERSION`,
`TARGET`, `PLATFORM`, `ARCHIVE`, `THESEUS_RELEASES_URL` and `MAX_GLIBC`.
Defaulted by the wrapper when unset: `BUILD_IMAGE` (read from `[build].image` in
`extensions.toml`), `DIST_DIR` (`dist`), `DOCKER` (`docker`; set `podman`
locally) and `SOURCE_DATE_EPOCH` (`0`, for reproducible tar mtimes). The
wrapper exports the required set plus `DIST_DIR`, `MAX_GLIBC`,
`THESEUS_RELEASES_URL` and `SOURCE_DATE_EPOCH` into the container, where
`build_in_container.sh` requires all of them again.

Release metrics. The `audit` and `smoke` jobs in `release.yml` each end with a
recording step that runs
`release_metrics.py --operation <op> --result <result>
--error-category <category>`
under `always()` and appends the line to the step summary as well as the log.
The line reads
`release_verification operation=<op> result=<result> error_category=<category>`.
Every label comes from a closed set: `OPERATIONS` (`audit`, `smoke`), `RESULTS`
(`pass`, `fail`) and `ERROR_CATEGORIES` (`none`, `draft_not_visible`,
`download_failed`, `verification_failed`, `smoke_failed`). A passing result
carries `none` and a failing one carries a real category; `metric_line` raises
`MetricError` for any other combination or label, and `main` reports the
refusal on standard error and exits 2, so the recording step fails rather than
emit a label a dashboard cannot aggregate. Tags, archive names and error text
stay in the job log and never become labels.

## Container build requirements

The build image is `almalinux:9`, pinned by index digest. The Theseus
`postgres` binary references glibc symbol versions up to `GLIBC_2.34`; an
extension built on a newer base could reference `GLIBC_2.36` symbols and then
fail to load on a host (RHEL 9, Ubuntu 22.04) that runs the server fine. So the
base must stay at or below 2.34 (almalinux:9 is at 2.34; debian:11 at 2.31
would also do, but its package mirrors were archived in August 2026) and
`[build].max_glibc` records the floor; `build_in_container.sh` reads every
shared object's `GLIBC_*` versions with `objdump` and fails above it. The build
passes `OPTFLAGS=""` (pgvector defaults to `-march=native`) and `with_llvm=no`
(the Theseus tree was configured with LLVM, and PGXS would otherwise emit
bitcode into `lib/bitcode/`, which the layout rules refuse). Only `lib/*.so`,
`<name>.control` and `<name>--*.sql` are packaged; headers are dropped.

Updating the image digest: run
`skopeo inspect --raw docker://almalinux:9 | sha256sum` (or read
`docker-content-digest` from the registry) and put the index digest in
`[build].image`.

## Workflows

- `ci.yml` (pull requests, `workflow_dispatch`): both jobs run on
  `ubicloud-standard-2`, except that a pull request from a fork (which cannot
  obtain an Ubicloud runner) or one Dependabot opened (hosted minutes cost
  nothing on a public repository, and the pull request's author is tested, not
  `github.actor`, which is whoever triggered the run) falls back to
  `ubuntu-latest` (`ubuntu-24.04` for `smoke-build`, whose PostgreSQL 17 needs
  `libxml2.so.2`); a Dependabot pull request therefore builds cold. Setting the
  repository variable `UBICLOUD_RUNNERS` to `off` sends every run to the same
  hosted arm; while it is unset, nothing changes. A `checks` job runs
  `make check-fmt`, markdownlint, the pinned `install-yaml-lint` action,
  `make lint MDLINT=true` (shellcheck, ruff, yamllint and actionlint; the
  markdownlint action has already linted the Markdown) and `make test`; a
  `smoke-build` job builds the configured smoke leg, checks the archive, and
  runs the smoke test.
- `release.yml` (tag push `v*`, one run per ref): `prepare` validates the
  tag and derives the matrix; `create-release` opens a draft; `build-assets`
  builds and uploads each archive and sidecar; `manifest` re-downloads every
  archive, builds `manifest.json` and uploads it with its sidecar; `audit`
  re-downloads everything and runs `verify`; `smoke` loads each archive into
  its PostgreSQL; `publish` undrafts only after `audit` and every `smoke` leg
  pass.

Every `uses:` is pinned to a commit SHA, checkouts never persist credentials,
and no runner step installs a tool or builds from source.

### Release permissions, and why reading a draft needs `write`

`release.yml` declares `contents: read` at the workflow level and raises
individual jobs to `contents: write`. The rule is not "write where the job
writes". It is:

> Every job that runs a `gh release` subcommand needs `contents: write`,
> including the jobs that only read.

A draft release is invisible to a token holding only `contents: read`. The API
reports it as absent rather than refusing access, so `gh release download`
prints `release not found` and the job cannot tell an unpublished release from
a missing one. Reading a draft, not writing to one, is what needs the scope.

This is not theoretical. The `v1.0.0` release failed on exactly this: all six
archives and the manifest were built and uploaded by the write-scoped jobs, and
then `audit` and all six `smoke` legs failed against the draft they existed to
verify, six legs out of six, while `manifest` had succeeded on the same command
shape eleven seconds earlier.

| Job              | Runs a `gh release` subcommand | Scope                     |
| ---------------- | ------------------------------ | ------------------------- |
| `prepare`        | no                             | inherits `contents: read` |
| `create-release` | yes, `create`                  | `contents: write`         |
| `build-assets`   | yes, `upload`                  | `contents: write`         |
| `manifest`       | yes, `download` and `upload`   | `contents: write`         |
| `audit`          | yes, `download` only           | `contents: write`         |
| `smoke`          | yes, `download` only           | `contents: write`         |
| `publish`        | yes, `edit`                    | `contents: write`         |

`prepare` is the job that keeps this from collapsing into "write everywhere",
and the contract holds it read-only for that reason.

The verification jobs are deliberately not fed their assets through
`upload-artifact` instead, which would let them run read-only. `audit` exists
to re-download what is actually on the release rather than trust what the build
produced, and `smoke` exists to load the published artefact. Passing build
outputs sideways would leave both jobs green while deleting the property each
is there to assert.

`tests/test_release_permissions_contract.py` holds this rule over every job:
any job running a `gh release` subcommand must declare `contents: write`. An
earlier form of the contract required write "iff the job mutates the release",
which read naturally, matched the author's intent, and passed on the
configuration that fails every release.

## Tests

`make test` runs pytest with Hypothesis twice. The first pass,
`python -m pytest -q`, collects the files below. The second,
`python -m pytest -q --doctest-modules scripts`, collects the docstring
examples in `scripts/`, which the first pass does not see. They are separate
commands because a single invocation carrying both would count as one gate to a
contract reading the recipe by command line.

The first pass collects:

- `tests/test_pgx_config.py`: configuration parsing and every rejection.
- `tests/test_archive_rules.py`: path classification (exhaustive cases plus
  property tests) and member validation.
- `tests/test_build_manifest.py`: manifest building, missing and unexpected
  archives, sidecars, tampering, the clock-free collection.
- `tests/test_matrix.py`: matrix derivation and the smoke leg.
- `tests/test_workflow_contracts.py`: the workflow and script contracts.
  Each matches a `run:` command, a `uses:` pin, a runner label or a script
  token, and one test runs `scripts/build_extension.sh` against a fake `docker`
  to prove the container invocation. When adding a contract, mutate the
  protected line once and confirm the test fails.
- `tests/test_yaml_lint_contract.py`: the YAML lint gate. The judgement
  functions are driven against fixtures first (a dropped `--strict`, a lost
  pathspec, a bypassed failure, an installer after the gate), then applied to
  the real Makefile and workflow. The boundary tests run `make yamllint` and
  `make actionlint` in throwaway Git repositories with stand-in tools to prove
  the tracked-files-only list and that a tool failure fails the target, and,
  when `yamllint` is installed, with the real tool and the estate configuration.
- `tests/test_makefile_gates_contract.py`: the Make recipes CI invokes, read
  as commands rather than as text, so that two gates collapsed into one command
  line fail rather than satisfying both descriptions.
- `tests/test_release_permissions_contract.py`: the token scope every job
  that runs a `gh release` subcommand must carry.
- `tests/test_release_draft_access.py`: the release workflow's own download
  blocks, lifted out and run under each token scope against a stand-in for
  `gh`. It proves what happens on the workflow side of the GitHub boundary, not
  that a draft is invisible to a read-scoped token; the `v1.0.0` runs are the
  evidence for that.
- `tests/test_release_metrics.py`: the closed label sets, and the refusal
  of a result and category that disagree.
- `tests/test_release_outcome_classification.py`: the release workflow's
  own outcome-recording blocks, lifted out and run under each way a
  verification job can end. A block that cannot emit its metric leaves a
  failure with no aggregatable record, so the cases assert the line rather than
  the exit status alone.

## Local prerequisites

`python3` at 3.12 or newer for the `matrix`, `manifest` and smoke commands
(`pyproject.toml` declares `requires-python = ">=3.12"`; the scripts use
`tomllib` and only the standard library), `uv` for ruff and pytest (`make test`
pins the interpreter to 3.13 through `uv run --python 3.13`), `shellcheck`,
`markdownlint-cli2`, `yamllint` and `actionlint`, and Docker or Podman for a
local build (`DOCKER=podman`). `make all` runs every gate.

`make lint` runs `yamllint --strict` over every Git-tracked `*.yml` and
`*.yaml` file, and `actionlint` over the workflows, which also runs
`shellcheck` over their `run:` scripts. CI installs all three through
`leynos/shared-actions/.github/actions/install-yaml-lint`, pinned to yamllint
1.38.0, actionlint 1.7.12 and shellcheck 0.11.0; install the same versions
locally, for example `uv tool install yamllint==1.38.0` and the actionlint
release archive, so local and CI results agree. Run both from the repository
root: yamllint resolves `.yamllint.yml`, which extends `.yamllint-estate.yml`
(the estate base, copied verbatim), against the working directory.
`.github/actionlint.yaml` declares the `ubicloud-*` runner labels the jobs use;
without it actionlint reports them as unknown.

### Command environment

Table: Inputs the scripts and commands read.

| Input     | Command                 | Meaning                                                                                                                                                                                                                                                                                                        |
| --------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PG_PORT` | `smoke_test.sh`         | Port the smoke cluster listens on. Optional: when unset a random port between 20000 and 39999 is chosen. Whichever is used must be a decimal number between 1024 and 65535, and the script exits 2 with a message when it is not. Set it when a port has already been reserved, or to make a run reproducible. |
| `DOCKER`  | `build_in_container.sh` | Container runtime; `podman` substitutes for the default `docker`.                                                                                                                                                                                                                                              |

`build_manifest.py` loads `extensions.toml` only for the commands that use it.
`build` and `verify` describe the release and need it. `check-archive` reports
on the archives named on its command line and says nothing about the release,
so it never reads the configuration and does not fail when the configuration is
absent or malformed.

## Mutation testing

`.github/workflows/mutation-testing.yml` runs mutmut daily over what changed,
and over everything when started by hand, through the shared `shared-actions`
workflow. It is informational: a surviving mutant points at a test gap and
blocks nothing.
