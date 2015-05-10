Inspired by [NVie](http://nvie.com/posts/a-successful-git-branching-model/).

# Branches

### master

Master contains the latest release.

### dev

Dev contains the latest finished features (from the feature branches).

### [feature-branches]

Each feature branch contains a specific feature.

## Work flow

When creating a new feature, a new branch for that feature is created.
When the feature is finished, it is merged via a pull request with the dev branch.

For each release (delivery/deadline), the dev branch is merged to the master branch.