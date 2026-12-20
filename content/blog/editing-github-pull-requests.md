+++
title = "How to edit someone else's pull request on GitHub"
date = 2026-12-20
+++

A while ago I found a blog post by Sam Sycamore [^1] that nicely explained a convenient workflow for editing other people's pull requests. However, that blog seems to have disappeared and the Wayback Machine also doesn't have it, so I decided to do a writeup for future reference.

Say your project has received an awesome pull request to fix a long-standing bug. Nice! There are a few changes you'd like to make, but for the most part it's good to go. However, the author seems to have disappeared and they are not responding to your comments. Luckily, GitHub has a feature that lets maintainers modify pull requests on their repositories. The pull request author can disable this, but usually, it's enabled. With this feature, you as a maintainer can push commits to the PR's branch on the contributor's fork.

First, we need to add the contributor's fork as a remote:
```console
$ git remote add contributor https://github.com/contributor/repo.git
```
So now you have:
```console
$ git remote -v
origin	https://github.com/you/repo.git (fetch)
origin	https://github.com/you/repo.git (push)
contributor	https://github.com/contributor/repo.git (fetch)
contributor	https://github.com/contributor/repo.git (push)
```

Then fetch the contributor's branches and check out the pull request branch, say `fix-bug`:
```console
$ git fetch contributor
$ git checkout -b contributor-fix-bug contributor/fix-bug
```

After making the desired changes and committing them, you can push those changes using:
```console
$ git push contributor contributor-bug:fix-bug
```

GitHub's [official docs](https://docs.github.com/en/pull-requests/how-tos/commit-changes/committing-changes-to-a-pull-request-branch-created-from-a-fork) mention another way to do this, cloning the contributor's fork and pushing through that, but I feel like that's not as convenient.

[^1]: [Original link](https://tech.sycamore.garden/add-commit-push-contributor-branch-git-github) (now offline)
