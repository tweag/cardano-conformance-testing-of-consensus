# Integration: Upstreaming code back to consensus

This document sketches the integration workflow to get the work living in fork `tweag:ouroboros-consensus-testing` upstreamed to `IntersectMBO:ouroboros-consensus`.
For reference you can look at [issue 99 of this repository](https://github.com/tweag/cardano-conformance-testing-of-consensus/issues/99).

There are 3 relevant branches:

-  `conformance-testing` branch on [tweag:ouroboros-consensus-testing](https://github.com/tweag/ouroboros-consensus-testing), rooted at release tag 10.5.1, where **work** actually happens.
- `ctc/logical` branch on [tweag:ouroboros-consensus-testing](https://github.com/tweag/ouroboros-consensus-testing), rooted at release tag 10.5.1, where we **cherry-pick, split, rebase and squash** our `conformance-testing` commits (our original PRs) so that hey have a nice history, meaning:
   1. Each commit is *atomic*, i.e. builds succesfully and has all the relevant changes that implement something specific.
   2. The commit description accurately reflect its contents. For this the original PR descriptions are merged and edited.
- `main` branch on [IntersectMBO:ouroboros-consensus](https://github.com/IntersectMBO/ouroboros-consensus) or [tweag/ouroboros-consensus](https://github.com/tweag/ouroboros-consensus) if you don't have the necessary permissions (make sure to sync that fork before migrating work there!).
  We cheery pick the latest set of commits from `ctc/logical` and fix the conflicts.
  With `jj` we can just `jj duplicate` those commits, and then run a `jj fix` with fourmolu fix tool enabled (see config below) before solving the conflicts;
  `jj fix` sequentially applies diff-aware reformatting in such a way that no new conflicts are introduced (and some may even be reduced/eliminated).

```toml
# jj config file, ~/.config/jj/config.toml on linux

[fix.tools.fourmolu]
command = [
  "fourmolu",
  "--mode",
  "stdout",
  "--check-idempotence",
  "--stdin-input-file",
  "$path",
]
patterns = ["glob:'**/*.hs'"]
```

Diagramatically:

```
       _ version tag _
      /       |       \
     /        |        \
   C.1        |         |
    |   \     |         |
    |    >>> C.1'       |
    |   /  /  |         |
   C.2    /   |        main
    |    /    |         |
   C.3 --     |         |
    |    \    |         |
    |     \   |         |
   C.4  ---  C.2' ---> PR1✨
    |         |         |
   C.5       C.6'       |
    |  \   /  |         |
    |    X    |         |
    |  /   \            |
   C.6       C.5'   --> PR2✨
conformance  ctc/     upstream
 -testing     logical
```

The rationale:

1. Work happens as PRs in `conformance-testing`, where we do internal reviews and focus on getting stuff done. We should do it as *clean* as possible to ease the *logical* arranging step.
2. We need to make sure all commits are atomic (given the `ouroboros-consensus` specified git process), and this can involve some convoluted `git` operations (which are eased a lot by `jj` chops). The purpose of `ctc/logical` is to be the ground for the editorial work.
3. In order to open a compliant PR, we need to rebase/cherrypick the resulting commits onto upstream main. Depending on cadence and dependencies, we can decide to stack our PRs or target main directly.

The last step seems to get a lot of benefit form the atomicity of the commits in `ctc/logical`. We probably are the only folks touching this code, and indeed:
in one occasion, after rebasing by means of `jj duplicate`, doing a simple `jj fix` got the conflicts down from 15 conflicted files to 1 with just teeny-tiny conflict left!
