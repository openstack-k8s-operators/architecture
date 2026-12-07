# Getting a change into 18-stable

`main` is the current RHOSO development branch and `18-stable` is the RHOSO 18
maintenance branch. See the [branch strategy](branches.md) for how the branches
relate.

Use this page when a change has merged to `main` and is also needed in RHOSO 18.
Changes that are only needed in RHOSO 18 should be PR'd to `18-stable` directly
instead; do not send them to `main`.

If you anticipate that your PR should be cherry picked then please say so in
the PR. Please do not ask [core maintainers](../../OWNERS) to
cherry pick your patch; we will be happy to review it and help merge it once
the cherry-pick PR has been submitted using one of the methods below.

## Method 1

Add a comment like the following to the PR you wish to cherry pick.
```
/cherrypick 18-stable
```
The [openshift-cherrypick-robot](https://github.com/openshift-cherrypick-robot)
will then attempt to create a new PR of the original PR (after it merges) with
a cherry-pick of the same patch into `18-stable`. There are
[examples](https://github.com/openstack-k8s-operators/architecture/pull/395#issuecomment-2352668300)
of this in previous PRs in this repository.

If there is a [merge conflict](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line),
then method 1 will not work and you will need to use method 2.

## Method 2

If you can send a PR to this repository then you can create a cherry
pick using the `git` command line tools without requiring any
additional privileges. For example, the following produces a
cherry-pick within a personal fork of the architecture repository.
```
git remote add upstream git@github.com:openstack-k8s-operators/architecture.git
git fetch upstream
git switch -c cherry-pick-<topic>-to-18-stable upstream/18-stable
git cherry-pick -x <commit hash>
git push origin cherry-pick-<topic>-to-18-stable
```
You should then be able to use the github web interface to create the
PR against `18-stable`. The `-x` option records the original commit in the
commit message. If you cherry-pick by hand, add
`(cherry picked from <commit hash>)` to the bottom of your commit message.

Do not push directly to `18-stable` (it is protected) and do not merge `main`
into it. Cherry-pick only the individual commits that are needed for RHOSO 18.

## Older release branches

`18.0-frN` and `18.0.0-proposed` are historical release snapshots. If a change
is still required there, use the same methods with that branch as the target.
New RHOSO 18 work belongs on `18-stable`.
