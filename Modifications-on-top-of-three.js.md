Our fork of three.js includes various additions and modifications. This wiki page aims to document them to make future upgrades easier.

The current version of our fork is based on top of [three.js r111](https://github.com/MozillaReality/three.js/tree/r111). To make it easier to inspect our changes to three.js, I've created a set of patch branches, each of which contains a distinct set of additions or modifications. The branches are chained such that each branch builds on top of the previous one.

- UBO support
  - Diff: https://github.com/MozillaReality/three.js/compare/r111...patch-001-ubo
  - Source PRs:
    - https://github.com/mrdoob/three.js/pull/15562
- VAO support:
  - Diff: https://github.com/MozillaReality/three.js/compare/patch-001-ubo...patch-002-vao
  - Source PRs: 
    - https://github.com/MozillaReality/three.js/pull/37 
    - https://github.com/mrdoob/three.js/pull/16287
- GLTFLoader createParser:
  - Diff: https://github.com/MozillaReality/three.js/compare/patch-002-vao...patch-003-createParser
  - Source PRs: 
    - https://github.com/MozillaReality/three.js/pull/2
- KTX and Basis:
  - Diff: https://github.com/MozillaReality/three.js/compare/patch-003-createParser...patch-004-ktx-basis
  - Source PRs:
    - https://github.com/MozillaReality/three.js/pull/51
- Miscellaneous:
  - Diff: https://github.com/MozillaReality/three.js/compare/patch-004-ktx-basis...patch-005-misc
  - Source commits and PRs:
    - https://github.com/MozillaReality/three.js/commit/f3115d3239d1aa045a64a1c82cf459e
    - https://github.com/MozillaReality/three.js/commit/d83c538124aa603ad2cd6dda1ada520
    - https://github.com/MozillaReality/three.js/pull/8
    - https://github.com/MozillaReality/three.js/pull/10
    - https://github.com/MozillaReality/three.js/pull/21
    - https://github.com/MozillaReality/three.js/pull/23
    - https://github.com/MozillaReality/three.js/pull/29
    - https://github.com/MozillaReality/three.js/pull/32
    - https://github.com/MozillaReality/three.js/pull/39
    - https://github.com/MozillaReality/three.js/pull/40
    - https://github.com/MozillaReality/three.js/pull/43
    - https://github.com/MozillaReality/three.js/pull/44
    - https://github.com/MozillaReality/three.js/pull/46

## How these branches were created

These patch branches were essentially reverse-engineered from our current hubs/master branch. I started with the base r111 tag and then used `git merge --no-ff --no-commit hubs/master` and then `git reset` to pull in the changes from hubs/master. I then manually separated the changes into these patch branches by comparing changed files to known PRs, occasionally using `git blame` or `git log -S` to trace modifications to their source commits and PRs when necessary. I used `git add --patch` to interactively stage changes relevant to the particular patch. In some cases the staging failed, since changes between patches were hard to separate, in which case I manually edited the file to only include the changes required for that particular patch, and then repeated the initial `git merge` command to continue the next patch. All this manual work should only need to be done this one time and can be used as the basis for the one of the maintenance strategies below.

### Notes:

- As you can see, the final patch branch contains a mix of miscellaneous commits and PRs. My initial aim with the patch branches was to create diffs that were mostly independent and of a readable size, as such it didn't seem important to separate all of the individual feature sets in the last miscellaneous patch branch into their own patch branches, since that last patch branch is already of a reasonable size. We may choose to future separate that last patch branch if we feel its necessary.
- You'll notice that the last patch branch contains some individual commits. These commits were part of larger merges and never had a PR of their own.
- You'll also notice that there are gaps in the list of PRs in the final patch branch. In some cases, the final set of changes in our current hubs/master branch ended up obsoleting or overriding older PRs. As noted in the last upgrade PR, we have reverted older changes to GLTFLoader and GLTFExporter and have also reverted multiview changes. That explains some of the missing PRs.
- One anomaly I came across is that the ImageBitmapLoader changes in [#21](https://github.com/MozillaReality/three.js/pull/21) seem to have gone missing. It's unclear if they were deliberately removed, or accidentally lost.
- What's important with these patch branches is that the final branch matches what's currently in hubs/master. (This is [not quite true](https://github.com/MozillaReality/three.js/compare/patch-005-misc..hubs/master) because I omitted some minor mechanical changes, formatting changes, and changes that can be generated with the final build step, but it is generally correct).
- We can also just decide to use the patch branches I created here as informative sources for inspection, and just start with the existing hubs/master branch before adopting one of the strategies below to create any new patch or upgrade branches.

## Strategies for continued maintenance of these changes

There may be several approaches we can use to continue to maintain this fork:

<!-- ascii diagrams created with https://asciiflow.com/ -->

### Independent patch branches

In this approach, we start with a base tag or branch that is a release from upstream (e.g. r111) and then we maintain separate patch branches on top of that base for each of the major sets of changes. We then integrate all the patch branches into a final branch which we use in Hubs. The downside to this approach is that we would have to update each branch independently and we would likely have to deal with merge conflicts after each update during the integration step.

```
       ┌──► patch-001-foo ──┐
       │                    │
       ├──► patch-002-bar ──┤
base ──┤                    ├──► integration
       ├──► patch-003-baz ──┤
       │                    │
       └──► patch-004-fiz ──┘
```

### Chained patch branches

Similar to the above approach, we start with a base tag/branch from upstream, but instead of having each branch be independent of each other, we chain the branches such they build on top of each other in a particular order. The final patch branch effectively becomes the integration branch that we use in Hubs. When we want to upgrade three.js, we start by merging the upgrade into the first patch in the chain and merge forwards through the chain until we get to the final patch branch. Any new patches will build on top of the last patch branch. The benefit of this approach is that we should only have to worry about merge conflicts between patch branches once per branch, however we would still need to update each branch starting from the base on the next upgrade.

```
base ──► patch-001-foo ──► patch-002-bar ──► patch-003-baz ──► patch-004-fiz ──► integration
```

### Chained patch branches, chained updates

Drawing from the previous strategy, this approach avoids having to upgrade the patch chain from the first patch. Instead upgrades are applied on a branch based on the last patch branch. Any new patches are based on top of the last upgrade branch or patch branch. The benefit of this approach is that we don't have to upgrade each branch in the chain and new patches should just naturally build off the last upgrade. This seems like the best strategy.


```
base ──► patch-001-foo ──► patch-002-bar ──► patch-003-baz ──► patch-004-fiz ──► upgrade ──► patch-005-buz ──► integration
```