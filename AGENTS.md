# Agent Instructions

This repository is a Cloudflare Worker that marks GitHub notifications done when
they need no human attention. [README.md](README.md) describes its behavior and
setup; keep it accurate when behavior changes.

## Language

Use English for everything published to GitHub: repository files, code comments,
commit messages, branch names, and the titles, descriptions and comments of pull
requests and issues. Do not translate existing content only to change its
language. Preserve intentional localizations, locale-specific fixtures, quoted
source text, and data whose exact wording is required for correctness.

## Development

`mise install` installs the pinned tools, and mise installs Bun dependencies
automatically (see [Dependencies](#dependencies)). Outside CI, the postinstall
hook in `mise.toml` also runs `hk install --mise`, which installs the git hooks.
Commit through the pre-commit hook, which runs the hk checks on the staged files
before CI does; do not bypass it with `git commit --no-verify` or `HK=0`.

| Task | Command |
| --- | --- |
| Lint and format with fixes | `mise run check` |
| Lint without fixes | `mise run check --lint` |
| Unit tests | `mise run test` |
| Build the production Worker | `mise run worker:build` |
| Validate the build without uploading | `mise run worker:dry-run` |

Tasks live in [`mise.toml`](mise.toml) under `[tasks]`. Put a file task in
`mise-tasks/`, which mise loads by default, instead of adding a `tasks.toml` or
`[task_config] includes` (risu, 2026-12-18).

`check` and `test` first generate Worker types with `cf workers types`. The
Lint and Test jobs in [`ci.yml`](.github/workflows/ci.yml) keep the artifact
cache of that task between runs with mise-action's `cache_tasks`.
Pushes to `main` save it and pull requests only restore it, so a pull request
cannot write outputs that later runs reuse. Worker Deploy does not enable it,
so a production deploy never restores task outputs.

### Dependencies

Only the mise deps provider `[deps.bun]` in [`mise.toml`](mise.toml) installs
the `package.json` dependencies. With `auto = true`, `mise run` and `mise exec`
run `bun install --frozen-lockfile` first and skip it while `bun.lock` and
`package.json` are unchanged and `node_modules` exists, including in CI.

- Keep the built-in provider and set only what differs from its defaults. Here
  that is `auto` and the frozen `run`; the default sources and outputs already
  match this repository.
- Do not add an install task, an install command inside a task, or a CI step
  such as `mise deps` or `bun install` before `mise run`. Run `mise deps`
  explicitly only when no earlier `mise run` or `mise exec` in the same job has
  installed the dependencies: before a step that needs `node_modules` without
  going through mise, or before a step that runs with `--no-deps`.
- `[deps]` and the task artifact cache on `worker:generate-types` are
  experimental in mise, so `experimental = true` stays in `[settings]` while the
  repository uses either; without it, the cached task fails.
- [`bunfig.toml`](bunfig.toml) makes Bun resolve only versions published at
  least one day ago, transitive dependencies included, when `bun add`, `bun
  update` or a Renovate lock update resolves a new version; the frozen install
  keeps what `bun.lock` pins. It exempts `@risu729/tsconfigs`, which the shared
  Renovate preset updates right after a release.

The npm tools in `mise.toml`, such as TypeScript, are not `package.json`
dependencies. mise installs them with its built-in aube, the default
`npm.package_manager`, because only aube verifies the npm provenance that
`mise.lock` records for them. Their dependency locks live in `.mise/locks/`;
commit them together with `mise.lock`.

## Deployment

Merging to `main` deploys production when the change touches the Worker.
[`worker-deploy.yml`](.github/workflows/worker-deploy.yml) runs on pushes to
`main` that touch one of its `paths` (sources, scripts, migrations, Worker
configuration, `mise.toml`, `package.json`, `bun.lock` and the
workflow itself; not `mise.lock`). It repeats the checks and tests, validates
the build, creates missing Queues, applies pending D1 migrations from
[`migrations/`](migrations), and deploys. Migrations run before the new Worker,
so a migration must keep the currently deployed Worker working. The workflow
installs mise and the tools with `cache: false`, like the release jobs of the
shared configuration repositories, so a deploy never restores a cache entry
that another workflow run wrote.

## Change Workflow

- Keep one scope per pull request.
- Branch from the latest `main`, or from a prerequisite PR's branch when
  stacking under the global agent rules. Do not push to `main` directly.
- Write commit messages and PR titles as Conventional Commits, for example
  `fix: retry notifications changed during evaluation` or
  `chore(deps): update dependency hk to v2.12.0`.
- Pull requests are squash-merged. GitHub uses the PR title as the squash commit
  subject only for multi-commit PRs; a single-commit PR keeps its commit
  subject, and the commit body is the concatenated commit messages, not the PR
  description. When merging, set the squash commit subject to the PR title.
- Every PR not opened by Renovate, including documentation-only PRs, needs a
  review by a reviewer that did not write the change (for an agent-authored PR,
  a separate review agent) before merging. Address each finding and summarize
  the review in the PR description.
- Before merging, wait for all CI jobs. Check the required jobs on the final
  PR head and the separate CodeQL rule. Investigate unexpected skips. Never
  skip, disable or weaken a test or check to get CI green.
- When adding, removing or renaming validation jobs, update the required
  contexts in [infra](https://github.com/risu729/infra) in the same rollout.
- The optional `Audit mise tools` job runs on PRs that change mise TOML
  files, `mise.lock` or the audit workflow, on every push to `main`, daily
  and on manual dispatch. It checks supported project tools against
  OSV. Review warnings and code scanning alerts when adding or updating
  tools. Findings do not block merging. An incomplete audit fails the job.
  Use `mise upgrade --vulnerable` to update affected tools.
- Do not write an ADR, code or a PR for a design still under discussion with the
  owner. Propose it to the owner first and start only after explicit approval.
- Branches of merged PRs are deleted automatically. Delete branches of closed or
  abandoned PRs and other stale branches you created; leave `renovate/*`
  branches to Renovate.
- In another repository, merge only what the handbook's
  [repository ownership][repository-ownership] page allows (risu, 2026-12-20),
  under that repository's own review, CI and release rules.
- Merging to `main` can deploy production (see [Deployment](#deployment)).

## Configuration Defaults

Do not set a configuration option to the value its tool already uses. Leave it
unset unless the repository needs a different value. This applies to every tool
configuration here, including `.github/renovate.json5`, `mise.toml`, `hk.pkl`,
`tsconfig.json`, `vitest.config.ts` and `wrangler.config.ts`. Check the default
in the tool's source at the version in use (see [External
Tools](#external-tools)), not in its documentation.

A value equal to the default is still needed when it overrides a different value
from an extended preset or an earlier rule, for example a Renovate
`packageRules` entry that restores a default changed by [the shared
preset](https://github.com/risu729/renovate-config). Keep such a value and say
in a comment what it overrides.

The default must be the same in every tool version the repository allows, such
as each mise version from `min_version`. When an older allowed version has a
different default, raise the minimum in the same change or keep the value.

## Design Decisions

Record every design decision in this repository. Nothing should live only in a
chat, an issue thread or agent memory.

- Large decisions get an ADR at `docs/adr/NNNN-kebab-case-title.md`, numbered
  from `0001`, with Status, Context, Decision and Consequences sections. The
  status of a new ADR is `Accepted (YYYY-MM-DD)`, since designs under discussion
  are not written down yet. A replaced ADR stays in place with its status set to
  `Superseded by NNNN`.
- Smaller decisions go in the `docs/` page, README section or AGENTS.md section
  that owns the behavior.
- Rules for agents live in this file only. Do not add `CLAUDE.md` or other
  agent-specific instruction files.
- Recorded decisions are the current design and stay in force until a change is
  approved. They are not proof that the design is right: when a better design
  exists, propose it with its reasoning.

## External Tools

This repository depends heavily on mise, hk, Renovate, Bun and Cloudflare's `cf`
and `wrangler` CLIs. When their behavior matters and is unclear, read their
source code at the version in use (`mise.toml`, `mise.lock`, `package.json` and
`bun.lock`) instead of guessing or relying on documentation alone. Cite the file
and line you relied on, as a permalink at the tag or commit of that version (or
the npm package version when there is no tag), in the PR or document that
depends on it.

Every mise configuration here that installs a tool with the npm backend, as
`npm:<package>` or through a registry shorthand that `mise.lock` resolves to
`backend = "npm:..."` also configures `node`. mise can
install these packages without node (with its embedded aube by default) and
uses node only when the configuration already has it
([`get_dependencies`][mise-npm-deps]). The installed command still runs the
package's script with the first `node` on PATH: the embedded aube writes a shim
that runs `exec node <script>` ([`generate_posix_shim`][aube-posix-shim]), and
bun links the script with its `#!/usr/bin/env node` shebang. Without node in
the configuration the tool runs on whatever node the runner or machine has,
which can be older than the package's `engines.node`.

## Related Repositories

The shared configuration repositories release independently; consumers pin a
released version, and Renovate updates the pin.

- [renovate-config](https://github.com/risu729/renovate-config) provides the
  Renovate preset. Consumers extend it in `.github/renovate.json5`, for example
  `extends: ["github>risu729/renovate-config#3.23.2"]`.
- [hk-config](https://github.com/risu729/hk-config) provides hk `presets.pkl`
  and `helpers.pkl`. Consumers amend and import them in `hk.pkl` by tagged URL,
  for example
  `https://raw.githubusercontent.com/risu729/hk-config/v3.1.0/presets.pkl`.
- [tsconfigs](https://github.com/risu729/tsconfigs) provides the npm package
  `@risu729/tsconfigs`. Consumers pin it in `package.json`, for example
  `"@risu729/tsconfigs": "3.0.1"`, and extend it from `tsconfig.json`.
- [wrangler-deploy-action](https://github.com/risu729/wrangler-deploy-action)
  provides a GitHub Action that deploys prebuilt Cloudflare Workers with `cf`.
  Like the shared configurations, it releases independently. Callers reference
  the exact release tag, for example
  `uses: risu729/wrangler-deploy-action@v4.2.0`, their
  `.github/workflows/actions.lock` records its commit, and Renovate updates
  both.

[dotfiles](https://github.com/risu729/dotfiles),
[github-notification-cleanup](https://github.com/risu729/github-notification-cleanup)
and [fuyugomori](https://github.com/risu729/fuyugomori) consume all three shared
configurations and call wrangler-deploy-action.
[railnet](https://github.com/risu729/railnet) consumes the shared configurations
and calls wrangler-deploy-action. wrangler-deploy-action uses renovate-config
and hk-config. The shared configuration repositories also consume each other:
renovate-config uses hk-config and tsconfigs, tsconfigs uses renovate-config and
hk-config, and hk-config uses renovate-config.

The shared configuration repositories and wrangler-deploy-action also have
other consumers. Before changing one, follow its AGENTS.md.

## Renovate Pull Requests

The handbook decides [who acts on an update][repository-ownership] and describes
the [daily review][daily-review]. The Repos project maintains this repository,
so it handles every update here.

Renovate automerges what its settings allow; do not merge those PRs by hand. For
a major update, or a grouped PR containing one (risu, 2026-12-20):

- Read the release notes and changelog, and the source at the new version when
  they are unclear. Check how the update affects this repository.
- When it needs a code or configuration change, or brings a feature worth
  adopting, make the change in a separate PR. Include the update itself there
  when both must land together.
- Merge it once nothing is left to change, following the merge rules in
  [Change Workflow](#change-workflow).

Never push to a Renovate branch, or close or reopen its PR; request a rebase
from Renovate instead.

The [shared preset][preset] (consumers pin a release of it, so check the pinned
tag when it differs from `main`) waits one day after a timestamped release
(`minimumReleaseAge`), except for `risu729/**` and `@risu729/**` packages. It
automerges minor, patch, pin, digest and lock file maintenance updates, and
every update of mise itself, including majors, since mise uses CalVer. Renovate
enables GitHub auto-merge on them, so GitHub merges each one once the required
checks pass (Renovate's default `platformAutomerge: true`). A Renovate PR
that stays open usually has a failing check or is a major update.

When a Renovate PR fails, find the root cause instead of retrying. The same
update often lands in several of risu729's repositories at once, for example a
shared dev tool such as hk, oxlint or mise. Check the same update in the other
repositories, fix the cause once, and apply the same fix to every affected
repository where [repository ownership][repository-ownership] assigns the update
to Repos. When the cause is in a shared configuration repository, fix it there
with a `fix:` or `feat:` commit so that a release is published; consumers
receive it through the Renovate update of their pin.

[repository-ownership]: https://github.com/risu729/handbook/blob/main/agents/repository-ownership.md
[daily-review]: https://github.com/risu729/handbook/blob/main/agents/scheduled-tasks.md
[preset]: https://github.com/risu729/renovate-config/blob/main/src/default.json5
[mise-npm-deps]: https://github.com/jdx/mise/blob/v2026.11.8/src/backend/npm.rs#L1039-L1046
[aube-posix-shim]: https://github.com/aubepkg/aube/blob/v2.10.0/crates/aube-linker/src/sys.rs#L1093-L1124
