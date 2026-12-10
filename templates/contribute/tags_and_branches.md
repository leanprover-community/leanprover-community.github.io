# The Lean Github ecosystem

Documentation of the branches, tags, and CI workflows relevant for making pull requests to Lean, Batteries, and
Mathlib.

* [Things you need to know](#things-you-need-to-know) is relevant for everyone
* [Tags and branches](#tags-and-branches) is for "experts only" who are making or fixing
  breaking changes in Lean, or who want to understand the inner workings of Mathlib CI.

## Things you need to know

* If you are making a pull request to `leanprover/lean4` which may involve breaking changes,
  please rebase your PR onto `downstream-green` and label it `downstream`.
  This will create an adaptation PR in `leanprover/downstream-lean4`.

* If you are making a pull request to `leanprover-community/mathlib4`,
  please make it from a fork. Mathlib's `.olean` cache now works with PRs from forks.

## Tags and branches

### `leanprover/lean4`

* Development occurs on the `master` branch.
* Stable releases and release candidates have tags, e.g. `v4.2.0` or `v4.3.0-rc1`.
  * To use one of these releases in a project, your `lean-toolchain` file should contain e.g. `leanprover/lean4:v4.2.0`.
* Stable releases usually arrive near the middle of the month, and are often identical to the last release candidate.
* The first release candidate of the next version is released immediately after the stable release.
* Each version has a `releases/v4.X.0` feature branch, which may contain cherry-picked or backported commits from `master`.
  Release candidates are cut from this branch.
* We cut a regular nightly release from `master`, which has a tag like `nightly-2023-11-01` on the `leanprover/lean4-nightly` repository.
  * To use a nightly release in a project, your `lean-toolchain` file should contain e.g. `leanprover/lean4:nightly-2023-11-01`.
    (Note that it should not be `leanprover/lean4-nightly:nightly-2023-11-01`, because `elan` applies some magic wisdom here.)
  * A nightly may be *revised* by manually triggering the release workflow. Revised nightlies
    have tags of the form `nightly-YYYY-MM-DD-revK` (with K starting at 1) on `leanprover/lean4-nightly`.
    To use a revised nightly in a project, your `lean-toolchain` file should contain e.g.
    `leanprover/lean4:nightly-2023-11-01-rev1`.
    Revised nightlies are ordered after the base nightly: base < rev1 < rev2 < next day's nightly.
    The Mathlib nightly testing infrastructure handles revised nightlies automatically.
* There is a `nightly` branch on `leanprover/lean4`
  which follows the most recent commit which was used to construct a nightly release.
* Every PR automatically receives a toolchain after it builds successfully.
  The PR will then have label `toolchain-available`.
  To use PR #NNNN in a project, your `lean-toolchain` file should contain `leanprover/lean4-pr-releases:pr-release-NNNN`.
* For any PR that potentially breaks packages like Batteries or Mathlib, use a `downstream-lean4` adaptation PR.
  * Base your PR off of the `downstream-green` branch and label it `downstream`.
    This creates an adaptation PR for your PR in `leanprover/downstream-lean4`
    where you can check for and fix breakages before your PR is merged.
  * If you have write access to `leanprover/downstream-lean4` but have insufficient permissions to edit labels in your original PR,
    you can comment `downstream` on your original PR instead and CI will add the label.
  * If you don't have write access to `leanprover/downstream-lean4`, you can request access on zulip in the
    [`ecosystem infrastructure` channel](https://leanprover.zulipchat.com/#narrow/channel/536994-ecosystem-infrastructure).

### `leanprover-community/batteries` (aka 'Batteries')

* Development occurs on `main`.
* Batteries uses the latest stable release or release candidate in its `lean-toolchain`.
  * Because we release `v4.X+1.0-rc1` immediately after releasing `v4.X.0`,
    Batteries is only very briefly on stable releases.
* The first commit on `main` which uses a new toolchain is tagged with the version number of that
  toolchain (e.g. `v4.2.0`).
* There is a branch `stable` which follows the `v4.X.Y` tags.
* Batteries has a branch `bump/v4.X.0` for the upcoming stable release of Lean,
  * which contains adaptations for breaking changes that have been approved by the maintainers
  * and which will be using a `leanprover-lean4:nightly-YYYY-MM-DD` toolchain.
* Batteries has a branch `nightly-testing` which
  * uses a recent nightly release (this is updated automatically)
  * has all commits from `main` merged into it automatically
  * may have any changes from `bump/v4.X.0` merged into it manually
  * may have any other commits, including unreviewed ones, required to keep the `nightly-testing`
    branch working against recent nightly releases.
* Failures in CI on the `nightly-testing` branch are reported by a bot to zulip [in the `nightly-testing-batteries` channel](https://leanprover.zulipchat.com/#narrow/channel/595626-nightly-testing-batteries/topic/Batteries.20status.20updates/with/592700605).
* Success in CI on the `nightly-testing` branch results in the creation of a tag
  `nightly-testing-YYYY-MM-DD` to match that commit, if this tag does not already exist.
  * Thus if `nightly-testing-YYYY-MM-DD` exists, we know that on it:
    * the `lean-toolchain` is `leanprover/lean4:nightly-YYYY-MM-DD`, and
    * CI succeeds.
* It is always allowed to merge `bump/v4.X.0` into `nightly-testing`, but not conversely.
  (Changes to `bump/v4.X.0` have been reviewed, but changes to `nightly-testing` may not have been.)
* When it is time to update Batteries to a new Lean rc1,
  *hopefully* all that is required is to make a new PR
  consisting of squash merging `bump/v4.X.0` to `main`.
* Each Batteries PR gets a draft Mathlib PR that tests Mathlib against it.
  See [Mathlib Adaptations](https://github.com/leanprover-community/batteries#mathlib-adaptations) in the Batteries README.

### `leanprover-community/mathlib4` (aka 'Mathlib')

* Development occurs on `master`.
* The points above about the toolchain, the version tags, and the `stable` branch of Batteries also apply to Mathlib.
* PRs to Mathlib should be made from forks. Mathlib's `.olean` cache now works with PRs from forks.
* Mathlib has a branch `bump/v4.X.0` for the upcoming Lean release candidate `v4.X.0-rc1`. It lives at `leanprover-community/mathlib4`.
  See [Mathlib nightly and bump branches](#mathlib-nightly-and-bump-branches) below.
* The [`leanprover/downstream-lean4`](https://github.com/leanprover/downstream-lean4) repository adapts Mathlib to the nightly releases of Lean.
  It replaces the `nightly-testing` branch of Mathlib.
* The `bump/v4.X.0` branch of Mathlib may use the `nightly-testing`, `nightly/v4.X.0` or `bump/v4.X.0` branch of a dependency, as required.
  Most dependencies now use `nightly/v4.X.0`, which is a bump branch without review. Batteries uses `bump/v4.X.0`.
* The fork `leanprover-community/mathlib4-nightly-testing` holds the `nightly-testing` branch and the `nightly-testing-YYYY-MM-DD` tags
  that Mathlib used before `downstream-lean4`. The fork is archived.

### Mathlib nightly and bump branches

Every month there is a new Lean release.
Mathlib follows the release candidates as well as the stable releases, and aims to update to each of them as soon as possible.
To make this process as smooth as possible, we follow the following procedure:

* The `bump/v4.X.0` branch lives at `leanprover-community/mathlib4` and uses nightly toolchain releases of Lean.
  In other words, the `lean-toolchain` file on that branch contains something like `leanprover/lean4:nightly-2026-11-19`.
  The version number is that of the upcoming release candidate: `bump/v4.X.0` prepares `v4.X.0-rc1`.
  - This branch should always build without errors.
  - Changes to this branch are reviewed by the Mathlib maintainer team.
  - This branch is protected: only release managers and the `downstream-lean4` bot can push to it.
  - The purpose of this branch is to prepare a parallel version of Mathlib's `master` branch that builds on the upcoming version of Lean.
    Once the first release candidate of that version is released, the `bump/v4.X.0` branch is merged into `master`.
    This merge is essentially atomic, since the diff has already been reviewed via the export PRs. (See below.)
* [`leanprover/downstream-lean4`](https://github.com/leanprover/downstream-lean4) builds Mathlib against each nightly release of Lean.
  Adaptations to changes in Lean are developed there.
  `downstream-lean4` keeps its copy of Mathlib up to date with Mathlib's `master`, so the adaptations apply to current Mathlib.
  The diagram below leaves out this update.
* When `downstream-lean4` has a successful Mathlib build, its bot merges `master` into `bump/v4.X.0`.
  It then opens an "export PR" against `bump/v4.X.0` with the accumulated adaptations.
  - The title of this PR is `chore: downstream-lean4 adaptations for nightly-YYYY-MM-DD`.
    Its diff contains only the adaptations, the toolchain update, and the dependency update.
  - A bot posts each new export PR in the
    ["downstream-lean4 PRs" topic](https://leanprover.zulipchat.com/#narrow/channel/595625-nightly-testing-mathlib/topic/downstream-lean4.20PRs)
    of the `nightly-testing-mathlib` channel on Zulip.
  - This PR should be reviewed by the Mathlib maintainer team to Mathlib's usual standards, and is merged with `bors r+`.
    It is the first full Mathlib review of the adaptations.
  - Only one export PR is open at a time. New adaptations reach `bump/v4.X.0` only after that PR is merged or closed.
  - If there aren't any new adaptations, the bot doesn't open an export PR. So not every merge of `master` leads to an export PR.
* All changes reach `bump/v4.X.0` through export PRs.
  - To request a change, open an issue or a PR in `downstream-lean4`, or ask in the "downstream-lean4 PRs" topic on Zulip.
    The fix is made in `downstream-lean4` and reaches the bump branch in the next export PR.
  - If a problem blocks the merge of an export PR, say so on the export PR and in that Zulip topic.
    A maintainer then closes the export PR. After the fix, the bot opens a new one.
  - To help with adaptations, open a PR in `downstream-lean4`.
  - Do not open PRs against `bump/v4.X.0`: the next export PR would revert them.
  - PRs to `master` are unaffected. `master` reaches the bump branch automatically.
* When the first release candidate `v4.X.0-rc1` is released, a PR into `master` merges `bump/v4.X.0` and updates the toolchain.
  After this merge, a new `bump/v4.X+1.0` branch is created from `master`.
* A later release candidate and the stable release `v4.X.0` do not use a bump branch.
  For each of them, a PR from a new branch of `master` updates the toolchain.
* Mathlib's daily CI checks also run on the newest commit of `bump/v4.X.0` that has a successful build.
  The results are posted in the [`nightly-testing-mathlib` channel](https://leanprover.zulipchat.com/#narrow/channel/595625-nightly-testing-mathlib) on Zulip.

The following image shows this procedure.

<img src="img/tags_and_branches.svg" alt="How Mathlib adapts to a new Lean release: the branches and the flow of changes between them" width="100%"/>
