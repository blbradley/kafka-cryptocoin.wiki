* Create a branch from `develop` named `release-version`.
* Create a PR from `release-version` with base branch `master`.
* Make edits to docs, changelog, and Travis build as required in this PR.
* Run `sbt release` while in `release-version`.
* Create a branch from `release-version` named `release-next-snapshot-version`. *
* Run `git reset --hard HEAD~` on branch `release-version`. *
* Push `release-version` and merge.
* Rebase `release-next-snapshot-version` on `master`. *
* Create a PR from `release-next-snapshot-version`.
* Merge `release-next-snapshot-version`.

\* Should automate these steps in `sbt-release`.
