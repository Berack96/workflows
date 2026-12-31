# workflows

My personal GitHub workflows: reusable workflows (`workflow_call`) for PR titles, tests, security checks, security
fixes, releases and deploys, generic enough for any repository.

- [Usage](#usage)
- [`pr-title.yml`](#pr-titleyml): format of the PR titles
- [`test.yml`](#testyml): lint and tests
- [`security.yml`](#securityyml): security checks
- [`security-fix.yml`](#security-fixyml): draft PR with the fixes of failed security checks
- [`release.yml`](#releaseyml): tags and GitHub releases
- [`deploy.yml`](#deployyml): deploy to a GitHub environment
- [`sync.yml`](#syncyml): PR syncing shared agent skills/subagents
- [Examples](#examples)

## Usage

A job calls a workflow with `uses`, pinned to a version, and grants it the permissions it needs (listed for each
workflow). The releases of this repository are immutable: a tag `vX.Y.Z` cannot move, so it is as safe as a commit, and
`security.yml` accepts it (see [zizmor](#securityyml)). Dependabot updates it.

```yaml
jobs:
  title:
    uses: Berack96/workflows/.github/workflows/pr-title.yml@vX.Y.Z
```

The workflows contain all their scripts: nothing is loaded from this repository at another ref, so the pinned version
is all that runs. Inputs with several values (commands, paths) take one per line.

This repository is public: any repository can call it.

### Settings of the calling repositories

[`settings/`](settings) has the GitHub settings these workflows expect, applied by an admin with
`settings/apply.sh <owner>/<repo>` (`gh` and `jq`) on a new repository, and again to align an old one. Not a workflow:
the `GITHUB_TOKEN` cannot change settings and rulesets.

- [`settings.json`](settings/settings.json): only squash merges, with the PR title as subject and an empty body, and
  the branch deleted after the merge.
- Immutable releases, for `release.yml`.
- GitHub Actions can create pull requests, for `security-fix.yml`.
- [`ruleset.json`](settings/ruleset.json), the ruleset `Main` of the default branch: no deletion, no force push,
  linear history, only squash PRs, and the checks `Title / Title` and `Test / Checks` required. If a ruleset with the
  same name exists it is updated. In the UI: **Settings → Rules → Rulesets → New ruleset → Import a ruleset**.

The name of a required check is `<name of the caller job> / <name of the job of the workflow>`: the ones of the ruleset
hold only for callers with the job names of the [examples](#pr-tests-and-security-checks). A repository without tests,
or with other checks, passes a copy of the ruleset as second argument. A check skipped on a draft PR has the name of
the caller job only (`Test`): a draft stays pending until it is marked ready.

## `pr-title.yml`

Checks the title of a PR, which becomes the subject of the squash commit and decides the next version in
`release.yml`. With `!` in the title, the description must have a [`## Breaking changes`](#breaking-changes) section
that is not empty. Permissions: none.

| Input | Default | |
| --- | --- | --- |
| `pattern` | `^(feat\|fix\|perf\|refactor\|docs\|test\|build\|ci\|style\|revert\|chore)(\([^)]+\))?!?: .+` | Bash regex the title must match |

A separate workflow from the tests, with the `edited` event: editing the title or the description re-runs only this
check. A newer event of the same PR cancels the check still waiting or running: only the last title counts.

## `test.yml`

Runs the lint and test commands of the caller, after preparing tools and cache. The steps run in bash on every system,
Windows included. Permissions: `contents: read`.

| Input | Default | |
| --- | --- | --- |
| `run` | required | Commands of lint and tests (bash) |
| `pre-run` | | Commands that prepare the tests, before `run`, in a step of their own (bash) |
| `runs-on` | `ubuntu-latest` | Runner: a label (`windows-latest`, `self-hosted`) or a JSON list (`["self-hosted", "linux"]`) |
| `services` | `{}` | Service containers (a database…), as the JSON of [`jobs.<id>.services`](https://docs.github.com/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idservices) |
| `env` | | Environment variables of the whole job, `NAME=value`; set before mise, so they can configure it (`MISE_DISABLE_TOOLS`) |
| `mise` | `false` | Install the tools of the repository's mise config |
| `mise-version` | `2026.11.3` | Mise version used to run repository tools |
| `cache` | | Paths kept between runs (`actions/cache`), one cache per system and architecture |
| `cache-key` | | Glob of the files whose hash is the key of the cache, e.g. `**/Cargo.lock`; empty for a new cache each run, restored from the latest |
| `cache-save` | `true` | Save the caches of the paths and of mise. `false` only restores them: for the PRs, when a workflow on the default branch saves the same cache |
| `skip-docs` | `false` | Skip the tests on PRs that change only `.md` files: the job passes, with a notice that says so, and uploads no artifact |
| `artifact` | | Name of an artifact uploaded after the tests, for the next jobs (kept one day) |
| `artifact-path` | | Files of the artifact |

A database for the tests:

```yaml
    with:
      services: |
        {"postgres": {"image": "postgres:18-alpine", "ports": ["5432:5432"],
          "env": {"POSTGRES_USER": "test", "POSTGRES_PASSWORD": "test"},
          "options": "--health-cmd pg_isready --health-interval 5s --health-retries 10"}}
```

## `security.yml`

Security checks: each one can be turned off, e.g. `python: false` when the Python code does not go to production. The
dependency checks run only for the ecosystems tracked in the repository, and any known vulnerability fails them. All
the checks run even after a failed one. Permissions: `contents: read`, `pull-requests: write`.

| Input | Default | Check |
| --- | --- | --- |
| `secrets` | `true` | Committed secrets, in the files of the commit (gitleaks) |
| `actions` | `true` | GitHub Actions workflows (zizmor, high severity) |
| `iac` | `true` | Dockerfiles and other infrastructure as code (Trivy, high and critical; honors `.trivyignore` / `.trivyignore.yaml` at the repo root) |
| `rust` | `true` | Each workspace (the outermost `Cargo.toml`) and each `Cargo.lock` (cargo-deny: all its checks with a `deny.toml`, without it all but the licenses). A library without `Cargo.lock` gets one at the latest versions |
| `python` | `true` | `uv.lock`, `poetry.lock`, `Pipfile.lock`, `pdm.lock`, `requirements.txt` (OSV-Scanner) |
| `javascript` | `true` | `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock` (OSV-Scanner) |
| `java` | `true` | `pom.xml`, `gradle.lockfile` (OSV-Scanner; Gradle needs dependency locking) |
| `go` | `true` | `go.mod` (OSV-Scanner) |
| `images` | `true` | The `image` of each service of the Compose files (`compose.yaml`, `compose.yml`, `docker-compose.yaml`, `docker-compose.yml`), only outside PRs: high and critical CVEs with a fix (Trivy; honors the same ignore files as `iac`: `expired_at` in `.trivyignore.yaml` makes an exception temporary) |
| `base-images` | `false` | The image of each `FROM` of the Dockerfiles (`Dockerfile`, `*.Dockerfile`, `Dockerfile.*`), like `images`. `security-fix.yml` updates them with its own `base-images` |
| `fail-on-images` | `true` | Fail the job when `images` finds vulnerabilities (`false` keeps them as a warning `⚠️` in the summary and sets the `images-vulnerable` output) |

| Output | |
| --- | --- |
| `images-vulnerable` | `true` when scanned container images have vulnerabilities, empty otherwise |

The images are scanned only outside PRs (on the schedule of the caller, or by hand): each one is pulled, and its CVEs
do not depend on the changes of a PR. An image not pinned (`latest` or no tag) or with a variable in its reference
gets a warning; the second one is not scanned. A scan that fails without results (network, rate limit of the registry)
is a warning too, not a failed check. Only public images.

The report, a table of the results with the output of the failed checks, is always in the run summary. On a PR it is
also a comment: created when a check fails, then updated by the next runs, also when they pass. From a fork the token
cannot comment, and the report stays in the summary.

zizmor uses the config of the caller (`.github/zizmor.yml`, `zizmor.yml`), if there is one. Without it, this one: the
workflows of this repository pinned by version, everything else by hash. A caller with a config of its own adds the
policy to it to pin these workflows by version:

```yaml
rules:
  unpinned-uses:
    config:
      policies:
        "Berack96/workflows/*": ref-pin
        "*": hash-pin
```

## `security-fix.yml`

After failed security checks (`needs` on the job of `security.yml`, `if: failure()`, or
`if: failure() || needs.security.outputs.images-vulnerable == 'true'` when `fail-on-images: false`): a draft PR with a
single commit on top of the branch of the run, always on the same branch, so the PR is updated and never opened twice.
Permissions: `contents: write`, `pull-requests: write`.

1. OSV-Scanner finds the vulnerable packages of all the lockfiles (`.gitignore` is respected).
2. The ones of the built-in ecosystems are updated, only them and as far as the version ranges of the manifests allow.
   A failed update does not stop the others.
3. `update-command` runs, for everything else.
4. Each image of the Compose files (and of the `FROM` of the Dockerfiles, with `base-images`) with high or critical CVEs
   (with a fix, not in the Trivy ignore file) moves to the newest tag of its track: same major, same number of version
   parts, same suffix apart from its numbers (`1.27.3-alpine` → `1.28.0-alpine`, `4.0.1-ls9` → `4.1.0-ls12`). The digest
   is updated too, if the reference has one. The new tag is used when it has fewer advisories than the current one.
   Otherwise a reference with a digest moves to the current digest of its own tag, published again in the meantime, under
   the same condition; if that does not help either, the image is listed as not fixable yet. A tag that does not start
   with a number (`bookworm-slim`) has no track: only its digest is updated. A
   [config file](#images-excluded-or-pinned) excludes an image or keeps it on a version.
5. Every image of the same files without a digest gets the one of its tag, vulnerable or not: `node:22-alpine` →
   `node:22-alpine@sha256:…`, `nginx` → `nginx:latest@sha256:…`. The digest is the one of the index, for all the
   platforms. Left out: the images of the services with `build`, the references with a variable and the excluded images.
   An image missing from the registry is a warning. The image of a service with `build` does not move to a newer tag
   either.
6. A second scan tells which packages are fixed. The PR lists all of them and the images, with links to their
   advisories (capped per cell to stay within GitHub's PR body limit). An image is not fixed while a Compose file or a
   Dockerfile still has its old reference, also without `base-images`.

| Lockfile | Update |
| --- | --- |
| `Cargo.lock` | `cargo update -p <name>@<version>` |
| `package-lock.json` | `npm update --package-lock-only --ignore-scripts <name>` |
| `bun.lock` | `bun update --ignore-scripts <name>` |
| `pnpm-lock.yaml` | `pnpm update --lockfile-only --ignore-scripts <name>` |
| `uv.lock` | `uv lock --upgrade-package <name>` |

| Input | Default | |
| --- | --- | --- |
| `branch` | `fix/security` | Branch of the PR |
| `update-command` | | Command (bash) for the other ecosystems, after the built-in updates. `$VULNERABLE` is a file with a `<lockfile> <name> <version> <advisories>` line per vulnerable package; the files it changes go in the commit |
| `base-images` | `false` | Update the images of the `FROM` of the Dockerfiles too: to set together with `base-images` of [`security.yml`](#securityyml). References with a variable are left out |
| `mise` | `false` | Install the tools of the repository's mise config, for `update-command` |
| `mise-version` | `2026.11.3` | Mise version to install and validate before running updates |
| `mention` | | Who to notify (e.g. `@user`): at the top of the PR body, and in a comment when a run finds advisories not in the PR yet |
| `open-empty-pr` | `true` | Open or update a PR with an empty commit even when nothing can be updated automatically (`false` skips empty PRs, useful with `fail-on-images: false`) |

A digest fixes no vulnerability, and the PR lists the added ones apart. An image with a digest, `latest` included, no
longer follows its tag: a pull or a build gets the same image until the reference changes. The digests are added only
when this workflow runs, after failed checks: in a repository without vulnerabilities the images stay as they are.

If nothing changed (a committed secret, a vulnerability without a fix) the commit is empty and the PR reports the
failure, with the link to the run (unless `open-empty-pr: false`, in which case no empty PR is opened). The branch is
pushed only when its content changes. A PR already marked ready for review is left alone: a push made with the token of
the workflow would not re-run its CI, which starts when the PR is marked ready. The updates and `update-command` run
without the token; the tools of the updates (uv, bun, pnpm) are installed before, with it, only for the vulnerable
lockfiles.

The fixes go in a workflow without `pull_request`, like the [weekly example](#weekly-security-checks-with-the-fixes):
on a PR the job would show up among the checks as skipped, and its base would be `<n>/merge`, not a branch.

### Images excluded or pinned

`.github/security-fix.yml` (or `.yaml`) in the calling repository, for the images that must not follow their whole
major. Optional: without it the images follow the rules above.

```yaml
images:
  # Stays on 29.9.x: moves to 29.9.4-dind, never to 29.10.0-dind.
  - image: docker
    version: "29.9"
    reason: 29.10 does not start on Sysbox
    expired_at: 2027-06-30
  # Stays on the LTS: 24.10 is in the same major.
  - image: ubuntu
    version: "24.04"
  # Never updated.
  - image: ghcr.io/owner/app
```

| Key | |
| --- | --- |
| `image` | Required. Name as written in the Compose files and Dockerfiles, without tag and digest; the rule holds for all its tags, one rule per image |
| `version` | Only the tags of this version, in quotes (`"29.9"`); without it the image is excluded from the updates and gets no digest. A tag of another version is not updated, nor is a digest it already has |
| `reason` | Why, shown in the PR |
| `expired_at` | From this date (UTC) the rule is ignored, with a warning in the run |

These images are still scanned and listed in the PR with their advisories and their rule, and `security.yml` still
reports them: to hide an advisory use `.trivyignore.yaml`. A malformed file (invalid YAML, unknown or duplicate keys,
wrong values) or both file names at once fail the job before any update; a rule that matches no image is a warning.

## `release.yml`

Tags and GitHub releases of one **environment**: preview, release, beta, a mod loader, a project of a monorepo… An
environment is the template of its tags, and each call creates the tags of one environment:

- without `from` it tags the commit of the run: the pushed one, or the head of the branch when started by hand. A run
  on a commit the branch has already moved past does nothing.
- with `from` it promotes a tag of another environment: same commit, no rebuild, with the files of its GitHub release.
  The tag must be on the branch and after the latest tag of this environment; with `from-workflow`, that workflow must
  have passed on its commit, since anyone with write access can push a tag.

Release tags are annotated with the UTC time of the Action run. This makes GitHub list a promoted release after the
preview tag it came from, even though both tags point to the same commit.

Without `path` the tags are of the whole repository. Started by hand, only an admin of the repository can run it. The
branch is the one of the run. Re-running a failed run is safe: tags and releases already created are checked and kept.
Permissions: `contents: write`, `pull-requests: read`, `actions: read`.

| Input | Default | |
| --- | --- | --- |
| `tag` | `v{X}.{Y}.{Z}` | [Template](#tag-templates) of the tags this run creates |
| `release-tag` | | Template of the release tags, base of `{X}.{Y}.{Z}` and of the notes; empty when this run creates them (only with `github-release: release`) |
| `from` | | Template of the tags to promote; empty to tag the commit of the run |
| `from-tag` | | Tag to promote; empty for the latest of `from` on the branch |
| `from-workflow` | | Workflow file (`preview.yml`) that must have passed on the commit of the tag to promote, up to its job calling this workflow |
| `github-release` | `release` | [GitHub release](#github-releases) of the tags: `release`, `prerelease` or `none` |
| `path` | | [Directories and files of the project](#projects-and-dependencies) in a monorepo |
| `deps` | | `cargo`, `gradle`, `node` or `uv`: adds to `path` the workspace packages its projects depend on, and the shared build files |
| `deps-root` | `.` | Directory of the workspace that `deps` reads, e.g. `native` |
| `paths-command` | | Command (bash) whose output, one path per line, is added to `path`: for the dependencies `deps` cannot find |
| `artifact` | | Artifacts whose files are attached to the GitHub release: a name, or a glob like `build-*` for the ones of a matrix; files with the same name overwrite each other, and with `from` the ones of the promoted release |
| `assets-tag` | `false` | Put the tag in the names of the attached files ([details](#tag-in-the-file-names)) |
| `assets-notes` | | Text added to the release notes when there are attached files |
| `cliff-config` | | git-cliff config of the release notes, a path in the repository; empty for the bundled one |
| `major` | `false` | Bump `{X}` whatever the commits say: the way to [`1.0.0`](#breaking-changes) |
| `dry-run` | `false` | Only compute the tag, in the `tag` output, without creating tags and releases: for a build that needs its version |
| `expect-tag` | | Tag the run must create, the one of the dry run: it fails if another tag came in between |
| `prune` | `false` | With `from`, delete the tags of `from` before the promoted one, once released ([details](#pruning-preview-tags)) |
| `prune-keep` | `0` | Without `from`, keep only this many tags of `tag` on the branch, the newest ones; `0` deletes none ([details](#pruning-preview-tags)) |
| `moving-tag` | | Tag with a fixed name, moved to the commit of the run ([details](#moving-tags)) |

| Output | |
| --- | --- |
| `tag` | Tag of the run; empty when there is none: the branch has moved past the commit, or nothing changed in `path` |
| `sha` | Commit of the tag |

Tags created with the `GITHUB_TOKEN` do not start other workflows (`on: push: tags`, `on: release`): a build or a
deploy is a job before or after the release, with `needs` and its outputs.

### Tag templates

| Placeholder | Value |
| --- | --- |
| `{X}`, `{Y}`, `{Z}` | Next version after the latest release (`release-tag`), from the commits after it (of `path` only): `!` in the title bumps X (Y in `0.x`), `feat` or a [breaking changes section](#breaking-changes) Y, anything else Z; from `0.0.0` without releases |
| `{YYYY}`, `{YY}`, `{MM}` | Year, short year and month of the commit, in UTC |
| `{N}`, `{NN}`, `{NNN}`… | Counter from 1 among the tags with the same other values, zero-padded to the number of `N` |

| Template | Tags |
| --- | --- |
| `v{X}.{Y}.{Z}` (default) | `v1.6.3` |
| `v{YYYY}.{MM}-preview.{NNN}` | `v2026.05-preview.007` |
| `v{X}.{Y}.{Z}-beta.{N}` | `v1.7.0-beta.2` |
| `v{YY}.{MM}.{N}` | `v26.05.3` |
| `web@{X}.{Y}.{Z}` | `web@1.6.3` |
| `api@{YY}.{MM}-build.{N}` | `api@26.05-build.50` |
| `fabric-26.3@{X}.{Y}.{Z}` | `fabric-26.3@1.6.3` |

A template must give a different tag to each commit: with only dates, add a `{N}`.

GitHub lists the releases by the name of their tags read as versions, not by date: a pre-release `preview-…` goes
below every `v1.2.3`, even when it is the newest. A preview template like `v{YYYY}.{MM}-preview.{NNN}` stays above the
releases, and holds no version of a release: a preview tag never becomes wrong, whichever one is promoted. With
`v{X}.{Y}.{Z}-rc.{N}` instead, promoting an older candidate leaves the newer ones with the number of a release
already out.

**Variants.** A template other than `release-tag`, like `fabric-26.3@{X}.{Y}.{Z}` with `release-tag: v{X}.{Y}.{Z}`,
on a commit that already has its release takes the same version: a job creates `v1.5.0`, the next ones
`fabric-26.3@1.5.0` and `neoforge-26.3@1.5.0`. A variant added later starts from the current version, not from
`0.0.1`. With `path`, a variant whose files did not change gets no tag: one numbering, and a release only for the
variants that changed.

### Breaking changes

A `## Breaking changes` section in the description of the PR says what breaks and what to do. The title says how much
it weighs, and the strongest bump among the commits after the latest release wins:

| Level | PR title | `## Breaking changes` | Bump from `1.0.0` | Bump in `0.x` |
| --- | --- | --- | --- | --- |
| Major | Any type with `!` (`feat!:`, `fix(api)!:`) | Required by [`pr-title.yml`](#pr-titleyml) | X | Y |
| Minor | Any type without `!` | Present | Y, also for a `fix` | Y |
| None | Any type without `!` | Absent or empty | Y for `feat`, Z for the others | Y for `feat`, Z for the others |

The section ends at the next `#` or `##` heading. HTML comments, a line that only closes an issue (`Closes #12`) and
the `🤖 Generated with` footer are not part of it. Any other text counts, "None" too: without breaking changes, leave
the section out.

No commit leads from `0.x` to `1.0.0`: `major: true` does, whatever the commits say. It has no effect on a commit that
already has its tag. With a dry run before the release, pass it to both.

Each run stores the section of the PRs merged after the latest release in a
[git note](https://git-scm.com/docs/git-notes) on their commit, under `refs/notes/breaking`, empty when there is none.
Version and release notes only read from there, so editing a PR after that changes nothing. A dry run stores nothing. A
note already there is never overwritten; to correct one by hand, before the release:

```bash
git fetch origin refs/notes/breaking:refs/notes/breaking
git notes --ref=breaking edit <commit>
git push origin refs/notes/breaking
```

### Projects and dependencies

In a monorepo each project is an environment, with its directories and files in `path`. Only their commits count for
`{X}.{Y}.{Z}` and the notes, and without `from` no tag is created if none came after the latest tag of the
environment. With `deps` the packages it depends on are found from the files of the workspace, without running the
build tools:

| `deps` | Packages | Dependencies | Shared files |
| --- | --- | --- | --- |
| `cargo` | `workspace.members` of `Cargo.toml` | `[dependencies]`, `[dev-dependencies]`, `[build-dependencies]`, also of `[target.*]` | `Cargo.toml`, `Cargo.lock`, `rust-toolchain(.toml)`, `.cargo` |
| `gradle` | `include` of `settings.gradle(.kts)`, with their `projectDir` | `project(":x")` and `projects.x` in their `build.gradle(.kts)` | root build and settings files, `gradle.properties`, `gradle`, `buildSrc`, `build-logic` |
| `node` | `workspaces` of `package.json`, `pnpm-workspace.yaml` | `dependencies`, `devDependencies`, `peerDependencies`, `optionalDependencies` | `package.json`, `pnpm-workspace.yaml`, the lockfiles of npm, bun, yarn and pnpm |
| `uv` | `tool.uv.workspace.members` of `pyproject.toml` | `dependencies`, `optional-dependencies`, `dependency-groups` | `pyproject.toml`, `uv.lock`, `.python-version` |

The dependencies of the dependencies count too. A change in a shared file gives a tag to every project, even if it
touches only one of them. Anything else (a `mise.toml`, a Dockerfile) goes in `path`, or in the output of
`paths-command`: it runs at the root of the repository, without the token of the job, and its tools must already be
there. The log of the run lists all the paths.

### GitHub releases

`github-release: release` creates a release for each tag, `none` only tags. With `prerelease` there is at most one
pre-release per environment: the one of its latest tag after the latest release (`release-tag`). Each new tag gets a
new pre-release and the older ones are deleted; the runs promoting from it update only its notes. In a chain like
alpha → beta → release, the alpha pre-release left behind by a release goes away at the next alpha run. An
environment handles only the pre-releases of its own template: after a change of template, the last pre-release of the
old one is left behind, and goes away by hand.

Files are attached only when a release is created, later only title and notes change: immutable releases work. A
re-run that finds the release already created does not add its files. A promoted tag gets the files of its
pre-release, if it is still there: only the latest tag of an environment has one. In their names the promoted tag
becomes the new one: `app-v2026.11-preview.003.zip` of `v2026.11-preview.003` is `app-v1.2.0.zip` in `v1.2.0`. A file
that holds the version in its content is rebuilt by a job before the promotion, with a dry run for the version, and
passed in `artifact`: it replaces the file with the same name of the pre-release, and the others stay.

#### Tag in the file names

With `assets-tag: true` every attached file has the tag of the run in its name, so that the downloads of two versions
do not overwrite each other. The tag goes before the platform (`windows`, `linux`, `macos`, `x64`, `arm64`…), if the
name has one, or else before the extension:

| File | Tag | Attached as |
| --- | --- | --- |
| `CivGame-windows.zip` | `v2026.12-preview.030` | `CivGame-v2026.12-preview.030-windows.zip` |
| `api.tar.gz` | `v1.2.0` | `api-v1.2.0.tar.gz` |
| `app-v1.2.0.zip` | `v1.2.0` | `app-v1.2.0.zip` |
| `app.zip` | `web@1.2.0` | `app-web-1.2.0.zip` |

- A promotion replaces the promoted tag with the new one, and adds the new one to the names without it: the preview
  does not need the option. When the preview has it, set it on the promotion too: a tag with special characters
  (`web@…`, `web/…`) is recognized only this way.
- In the names, the characters of the tag other than letters, digits, `.`, `_`, `+` and `-` become `-`.
- Two files that would get the same name stop the run before it creates the tag.
- Only the names change, not the contents: a `SHA256SUMS` or an updater manifest keeps the old names. A fixed link like
  `releases/latest/download/app.zip` no longer works.

### Pruning preview tags

Preview tags are a temporary history: once one is released, the ones before it are not needed anymore. With
`prune: true` a promotion deletes the tags of `from` reachable from the promoted commit, except:

- the promoted one, and the ones after it or on other branches;
- the ones of the current period, with the same `{YYYY}`, `{YY}`, `{MM}` as today: `{N}` goes on from them, and
  deleting them would give their names again. Without dates in the template, the newest one stays, for the same reason;
- the ones that still have a GitHub release.

Without promotions, the preview tags still grow by one on each push. With `prune-keep: 3` a run without `from`, after
its tag and pre-release, deletes the tags of `tag` reachable from its commit but the newest 3, of any period: the
newest one always stays, so `{N}` goes on from it. The ones on other branches and the ones with a GitHub release stay
too. A deleted tag can no longer be promoted with `from-tag`.

### Moving tags

`moving-tag: preview` (or `release`) moves a tag with that name to the commit of the run, or to the promoted one
with `from`: one stable ref for what follows an environment from outside, like a script on a server or a compose file
read at a ref. It is only a tag, without notes, files or a GitHub release, and pruning does not touch it. It fails if
the name matches `tag`, `release-tag` or `from`.

The tag moves at the end of the run, only when the run has a tag: not on a dry run, nor when the branch has moved on or
nothing changed in `path`. It only goes forward: the re-run of an old promotion leaves it where it is. If the move is
refused, for example by a ruleset on tags, the run ends with a warning: the tag and the release of the run stay.

A `git fetch --tags` does not update a tag that has moved: who follows it uses `git fetch --force --tags`.

### Release notes

The release notes start with the text of the [breaking changes](#breaking-changes), also with a `cliff-config`; a
commit with `!` and no section shows its title there. Then they list the titles of the commits since the latest
release, of `path` only in a monorepo (git-cliff, conventional commits), each with the link to its PR and sorted by
scope, the scope in bold: Features (`feat`), Fixes (`fix`), Performance (`perf`) and the others in a collapsed section.
Then the link to the full changelog and the contributors, collapsed.

## `deploy.yml`

Deploys a commit to a [GitHub environment](https://docs.github.com/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments):
it checks out the commit, prepares the tools, builds and starts a docker compose project if there is one, and runs
the deploy commands of the caller. The environment, created at
the first run, keeps the history of the deploys and can have protection rules (required reviewers, allowed branches).
One deploy at a time per environment: the next one waits, the one in progress is never cancelled. The commands run
without the token and without secrets: a self-hosted runner reads them from its own files. Permissions:
`contents: read`.

| Input | Default | |
| --- | --- | --- |
| `environment` | required | GitHub environment, e.g. `production` |
| `ref` | | Commit or tag to deploy, e.g. the `sha` output of `release.yml`; empty for the commit of the run |
| `run` | | Commands of the deploy (bash); with `compose`, run after it (the migrations of a database). At least one of the two |
| `compose` | | Compose files of the project to build and start, `-f` of `docker compose`; empty for no compose |
| `project` | name of the repository | Name of the compose project, `-p` of `docker compose` |
| `env-file-var` | | Environment variable of the runner with the path of the `.env` of the deploy |
| `env-example` | `.env.example` | File of the repository with every variable the `.env` must have; not checked if missing |
| `wait-timeout` | `300` | Seconds `docker compose up --wait` waits for the services to be running and healthy |
| `runs-on` | `ubuntu-latest` | Runner: a label (`self-hosted`) or a JSON list (`["self-hosted", "linux"]`) |
| `env` | | Environment variables of the whole job, `NAME=value`; set before mise, so they can configure it |
| `mise` | `false` | Install the tools of the repository's mise config |
| `mise-version` | `2026.11.3` | Mise version used to run repository tools |

With docker compose, on a self-hosted runner:

1. The `.env` of the deploy is a file of the runner, out of git and GitHub, with its path in an environment variable of
   the runner (`env-file-var`). Every variable of `env-example` must be in it, or the deploy stops before starting.
2. `docker compose -p <project> -f <compose> --env-file <.env> build`, then `up -d --wait`: the deploy fails if a
   service does not become running, or healthy if it has a healthcheck, within `wait-timeout`.
3. `run` with the variables of the `.env` (`NAME = value` read as `NAME=value`), e.g. the migrations.

## `sync.yml`

Syncs shared agent skills/subagents from a central repository in a single PR on a fixed branch. Does nothing when
everything is already up to date. Permissions: `contents: write`, `pull-requests: write`. The pinned versions of these
workflows are updated by Dependabot instead (see the [example](#sync-shared-agent-skills)).

| Input | Default | |
| --- | --- | --- |
| `source` | `Berack96/agent-skills` | Source repository (`owner/repo`) for skills/agents; empty to skip |
| `ref` | `main` | Branch or tag of the source repository |
| `paths` | `skills:.agents/skills`<br>`skills:.claude/skills` | `source:target` directory pairs to sync, one per line |
| `symlink` | `true` | When a source has more than one target, the later targets become relative symlinks to the first one; `false` copies to every target (needed on Windows checkouts without `core.symlinks`). A symlinked target replaces the directory, local files included |
| `exclude` | | Relative paths or rsync patterns (one per line) preserved in the target directories |
| `branch` | `chore/sync` | Branch of the PR |
| `title` | `chore: sync agent skills` | Title of the PR and commit |
| `draft` | `false` | Open the PR as a draft |

| Secret | |
| --- | --- |
| `token` | PAT or GitHub App token (`contents: write`, `pull-requests: write`). Needed to read a private `source`, or for the CI to run on the PR (a PR opened with `github.token` does not trigger workflows); defaults to `github.token` |

## Examples

### PR: tests and security checks

```yaml
name: PR

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

permissions: {}

concurrency:
  group: pr-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    name: Test
    if: ${{ !github.event.pull_request.draft }}
    permissions:
      contents: read
    uses: Berack96/workflows/.github/workflows/test.yml@vX.Y.Z
    with:
      mise: true
      cache: |
        ~/.cargo/registry
        ~/.cargo/git
        target
      cache-key: "**/Cargo.lock"
      env: |
        CARGO_TERM_COLOR=always
      pre-run: |
        mise run setup
      run: |
        mise run lint
        mise run test

  security:
    name: Security
    if: ${{ !github.event.pull_request.draft }}
    permissions:
      contents: read
      pull-requests: write
    uses: Berack96/workflows/.github/workflows/security.yml@vX.Y.Z
    with:
      python: false
```

### PR title

```yaml
name: Title

on:
  pull_request:
    types: [opened, edited, synchronize, reopened, ready_for_review]

permissions: {}

jobs:
  title:
    name: Title
    if: ${{ !github.event.pull_request.draft }}
    uses: Berack96/workflows/.github/workflows/pr-title.yml@vX.Y.Z
```

### Weekly security checks, with the fixes

Every Monday; another cadence is another `cron` (e.g. `"0 3 * * *"`, every night).

```yaml
name: Security

on:
  schedule:
    - cron: "0 6 * * 1"

permissions: {}

jobs:
  security:
    name: Security
    permissions:
      contents: read
      pull-requests: write
    uses: Berack96/workflows/.github/workflows/security.yml@vX.Y.Z

  fix:
    name: Fix
    needs: security
    if: failure()
    permissions:
      contents: write
      pull-requests: write
    uses: Berack96/workflows/.github/workflows/security-fix.yml@vX.Y.Z
    with:
      mise: true
      mise-version: "2026.11.3"
      # Go is not built in.
      update-command: |
        grep '^go.mod ' "$VULNERABLE" | while read -r _ name _; do go get "$name@latest"; done
        go mod tidy
```

### Preview on each push, release by hand

`.github/workflows/preview.yml`:

```yaml
name: Preview

on:
  push:
    branches: [main]

permissions: {}

jobs:
  build:
    name: Build
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      # ... builds dist/app.zip
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: dist
          path: dist
          retention-days: 1

  release:
    name: Pre-release
    needs: build
    permissions:
      contents: write
      pull-requests: read
      actions: read
    uses: Berack96/workflows/.github/workflows/release.yml@vX.Y.Z
    with:
      tag: v{YYYY}.{MM}-preview.{NNN}
      release-tag: v{X}.{Y}.{Z}
      github-release: prerelease
      artifact: dist
      assets-notes: Built for linux x86_64.
```

`.github/workflows/release.yml`:

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: Preview tag to release (empty for the latest)
        required: false
      major:
        description: Bump the major version (the way to 1.0.0)
        type: boolean

permissions: {}

jobs:
  release:
    name: Release
    permissions:
      contents: write
      pull-requests: read
      actions: read
    uses: Berack96/workflows/.github/workflows/release.yml@vX.Y.Z
    with:
      from: v{YYYY}.{MM}-preview.{NNN}
      from-tag: ${{ inputs.tag }}
      from-workflow: preview.yml
      major: ${{ inputs.major }}
```

### Only a release, by hand, then a deploy

```yaml
on:
  workflow_dispatch:

jobs:
  release:
    name: Release
    permissions:
      contents: write
      pull-requests: read
      actions: read
    uses: Berack96/workflows/.github/workflows/release.yml@vX.Y.Z

  deploy:
    name: Deploy
    needs: release
    if: needs.release.outputs.tag != ''
    permissions:
      contents: read
    uses: Berack96/workflows/.github/workflows/deploy.yml@vX.Y.Z
    with:
      environment: production
      ref: ${{ needs.release.outputs.sha }}
      runs-on: self-hosted
      env: |
        RELEASE_TAG=${{ needs.release.outputs.tag }}
      mise: true
      compose: docker-compose.yml
      # `GESTIONALE_ENV_FILE=/srv/gestionale/.env` in the environment of the runner.
      env-file-var: GESTIONALE_ENV_FILE
      wait-timeout: 360
      run: |
        mise run migrate
```

### A build that needs its version, on several systems

A dry run gives the tag, the build uses it (in the jar, in `Cargo.toml`), the release creates it and checks it is
still the same:

```yaml
jobs:
  version:
    name: Version
    permissions:
      contents: write
      pull-requests: read
      actions: read
    uses: Berack96/workflows/.github/workflows/release.yml@vX.Y.Z
    with:
      dry-run: true

  build:
    name: Build
    needs: version
    if: needs.version.outputs.tag != ''
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    permissions:
      contents: read
    steps:
      # ... builds dist/ with the version of ${{ needs.version.outputs.tag }}
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: build-${{ matrix.os }}
          path: dist
          retention-days: 1

  release:
    name: Release
    needs: [version, build]
    permissions:
      contents: write
      pull-requests: read
      actions: read
    uses: Berack96/workflows/.github/workflows/release.yml@vX.Y.Z
    with:
      expect-tag: ${{ needs.version.outputs.tag }}
      artifact: build-*
```

### A monorepo: one environment per project

A preview tag for each project that changed, with the dependencies from Gradle: a change in `common` gives one to both
loaders, a change in `fabric` only to Fabric:

```yaml
on:
  push:
    branches: [main]

jobs:
  preview:
    name: Pre-release
    strategy:
      matrix:
        loader: [fabric, neoforge]
    permissions:
      contents: write
      pull-requests: read
      actions: read
    uses: Berack96/workflows/.github/workflows/release.yml@vX.Y.Z
    with:
      tag: ${{ matrix.loader }}-preview-{YYYY}.{MM}-build.{NNN}
      release-tag: ${{ matrix.loader }}@{X}.{Y}.{Z}
      github-release: prerelease
      path: |
        ${{ matrix.loader }}
        mise.toml
      deps: gradle
```

### Variants with one numbering: a mod for several loaders

The version of the mod for the whole repository, then a release for each loader that changed, with that same
version: `v1.5.0`, `fabric-26.3@1.5.0`, and `neoforge-26.3@1.5.0` only if NeoForge or `common` changed:

```yaml
on:
  workflow_dispatch:

jobs:
  version:
    name: Version
    permissions:
      contents: write
      pull-requests: read
      actions: read
    uses: Berack96/workflows/.github/workflows/release.yml@vX.Y.Z
    with:
      dry-run: true

  build:
    name: Build
    needs: version
    strategy:
      matrix:
        loader: [fabric, neoforge]
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      # ... builds dist/ with the version of ${{ needs.version.outputs.tag }}
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: ${{ matrix.loader }}
          path: dist
          retention-days: 1

  # Only the tag of the mod: the releases are the ones of the loaders.
  tag:
    name: Tag
    needs: [version, build]
    permissions:
      contents: write
      pull-requests: read
      actions: read
    uses: Berack96/workflows/.github/workflows/release.yml@vX.Y.Z
    with:
      release-tag: v{X}.{Y}.{Z}
      github-release: none
      expect-tag: ${{ needs.version.outputs.tag }}

  release:
    name: Release
    needs: tag
    strategy:
      matrix:
        loader: [fabric, neoforge]
    permissions:
      contents: write
      pull-requests: read
      actions: read
    uses: Berack96/workflows/.github/workflows/release.yml@vX.Y.Z
    with:
      tag: ${{ matrix.loader }}-26.3@{X}.{Y}.{Z}
      release-tag: v{X}.{Y}.{Z}
      path: ${{ matrix.loader }}
      deps: gradle
      artifact: ${{ matrix.loader }}
```

### Sync shared agent skills

```yaml
name: Sync

on:
  schedule:
    - cron: "0 6 * * *"
  workflow_dispatch:

permissions: {}

jobs:
  sync:
    name: Sync
    if: vars.AGENT_SKILLS_SYNC == 'true'
    permissions:
      contents: write
      pull-requests: write
    uses: Berack96/workflows/.github/workflows/sync.yml@vX.Y.Z
    secrets:
      token: ${{ secrets.SYNC_TOKEN }}
```

The sync runs only with the repository variable `AGENT_SKILLS_SYNC` set to `true` (**Settings → Secrets and variables
→ Actions → Variables**): otherwise the job is skipped and uses no runner minutes. Each run takes a few seconds (billed
as one minute on private repositories). The pinned `@vX.Y.Z` versions of these workflows are updated by Dependabot,
in `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    groups:
      actions:
        patterns: ["*"]
```

## This repository

The `ci-*.yml` workflows run the workflows above on this repository itself: PR title, security checks (on PRs, and
weekly with the fixes on `main`), preview tags `vYYYY.MM-preview.NNN` on `main`, releases `vX.Y.Z` by hand, and the
daily sync of its own agent skills.
