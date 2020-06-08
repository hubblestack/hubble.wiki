# Merge Forward

Where possible, please submit new PRs against the earliest applicable version branch. That is, a bugfix for 4.0.x should be submitted as a PR against the 4.0 branch. We can then copy the fix forward to 4.1 and develop branches with a simple merge forward.

Any new features should target develop as the base branch. There may be exceptions or good reasons why a new feature should target a release branch. If it seems obvious or necessary that a feature would need to be backported to a release branch, please describe the reasons in the PR description.

PRs can be backported to older release branches if it is later discovered this is necessary; but the process often involves a time consuming cherry-pick phase that we'd rather avoid.

# Linting and Testing

Where possible, please make sure the unit tests cover your new feature or bugfix and that the new tests pass. Please also make sure no other tests begin failing due to your new code. Please also make sure any files changed in your PR pass the linting (as described in our pylintrc in the repo).

Most likely we won't be able to merge a PR that doesn't lint well or pass the unit tests.

We have a jenkins process that runs linting and testing against all new PRs. When it's working (most of the time) it should attach comments to the end of the PR.

# Clean Pull Requests

When your new feature or bugfix is complete and it's just about time to submit it; please be kind and rebase before you submit. If you've never rebased before, the simplest way to proceed is with a `git pull --rebase upstream branchname`. The first goal is just to make sure your new changes are submitted against the most current state of things in the repo. During the rebase you may encounter conflicts that it's certainly better for the author to resolve than a maintainer. The second goal is to tell the right story.

A Pull Request isn't just a bucket where you toss commits chum and detritus. It should be a short list of changes with comments that tell the story of why the change exists and what's happening in the PR. Before your initial upload, be sure to at least consider issuing`git rebase -i upstream/branchname`. Get those 'typo' and 'oops' comments out of there and squash them down into logical commits with (at the very least) a subject line that makes sense.

Lastly, please make sure your PR is free of any merge commits, revert commits or other history changes that could be hidden or removed with a rebase. These sorts of maintenance commits have no place in a PR -- there are exceptions, but they are exceedingly rare.