---
name: upgrade-dependencies
description: Upgrade every dependency in a project's manifests to its newest release, regenerate the lockfiles, make the mechanical code changes the upgrades need, and commit on main once the user confirms the report. Stops on breaking changes that need judgment and reports them. Use only when the user asks for it by name.
disable-model-invocation: true
---

# Upgrade dependencies

Upgrade every dependency listed in the project's manifests to its newest
release, regenerate the lockfiles, and make the code changes the upgrades
require. Make only mechanical changes. When an upgrade needs a decision, keep
that dependency at its current version, finish the others, and report it to
the user. Commit only after the user confirms the report.

## Find the manifests

The upgrade is committed on `main`. When the current branch is not `main`,
say so and stop.

Find every dependency manifest in the repository, including workspace members,
and the lockfile beside each. Take the package manager from the lockfile.
Leave toolchain pins, such as `rust-toolchain.toml` or `.python-version`, and
CI action versions alone.

Read the project's instructions for the commands that run its tests,
formatter, linter, and type checker. When a manifest or lockfile has
uncommitted changes, say so and stop, because the report could not separate
them from the upgrade.

## List the outdated dependencies

For each dependency, record its current constraint, its locked version, and
its newest release. The newest release is the latest stable version. Consider
a prerelease only when the manifest already requires one. Mark each upgrade as
breaking when it crosses a major version, or a minor version below 1.0.

## Read the changes

For each breaking upgrade, read the changelog, release notes, or migration
guide for every release between the locked and newest versions. Find them in
the package's repository or registry page. Read the notes for other upgrades
when the project's checks fail after them.

Sort each breaking change that affects the project's code or configuration
into one of two kinds.

- **Mechanical.** The notes give a one-to-one replacement, such as a renamed
  function, a moved import, or a changed signature with a stated equivalent.
- **Needs a decision.** Anything else, including:
  - a change in behavior;
  - an API removed with no replacement;
  - a configuration option whose meaning changed;
  - a conflict with another dependency's version requirements, including peer
    dependencies;
  - a minimum toolchain or runtime version above what the project declares;
  - a change the notes describe too vaguely to apply with certainty.

Search the project's code for every use of each changed API before deciding.
A breaking change the project does not use needs no change.

A dependency with any change that needs a decision is blocked. Keep it at its
current constraint. When other dependencies must move with it, such as plugins
that require a matching framework version, keep them at their current
constraints too and report them as one group.

## Upgrade

Raise the constraints of every unblocked dependency to its newest release, in
the manifest's existing style. Keep an exact pin exact, and keep a caret or
tilde range as that kind of range. Regenerate each lockfile with the project's
package manager, and do not edit a lockfile by hand. Then apply the mechanical
changes.

Before editing a file other than a manifest or lockfile, check that it has no
uncommitted changes, so that the commit holds only the upgrade. When it has
some, treat the dependency that needs the edit as blocked.

## Check

Run the project's tests, formatter, linter, and type checker. Fix a failure
when a documented change explains it and the fix is mechanical. Otherwise,
find the upgrade that causes it and treat that dependency as blocked. Revert
its upgrade and its code changes, regenerate the lockfile, and run the checks
again.

## Ecosystem notes

- **npm.** `npm outdated` lists newest releases. Resolve a peer dependency
  conflict by blocking a dependency, not with `--force` or
  `--legacy-peer-deps`.
- **Cargo.** `cargo update` stays within the existing constraints, and
  `cargo upgrade` is not installed. Edit `Cargo.toml` and then run
  `cargo update`. `cargo search` and crates.io give the newest releases.
- **uv.** `uv lock --upgrade` leaves the lower bounds in `pyproject.toml`
  unchanged. Edit those bounds, then run `uv lock --upgrade`. PyPI gives the
  newest releases.
- **Workspaces.** Cargo, npm, and uv workspaces share one lockfile. Upgrade a
  dependency shared by several members in all of them together, and
  regenerate the lockfile once.

## Report

When nothing is blocked and the checks pass, report:

- a table with one row per upgraded dependency, giving its old and new
  versions;
- for each dependency that needed code changes, the changes and links to the
  notes that call for them;
- the result of each check.

When anything is blocked, report each blocked dependency or group first,
before the table. Give its current and newest versions, the change that needs
a decision with a link to its notes, the code it affects, and the options you
see. Then report the upgrades that went through as above.

End the report by asking the user to confirm the commit, and wait for an
answer.

## Commit

When the user confirms, stage the manifests, the lockfiles, and the files you
edited, by path. Leave every other change in the working tree out of the
commit. Commit on `main` with the message "Upgrade dependencies" and no body.
Do not push.

When the user asks for changes instead, make them, run the checks again, and
report again before committing.
