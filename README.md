# Cowed — 2021 build (comparison branch)

> **This branch is a comparison aid, not history.** The 2021 build did not
> derive from the exact tree on `main`. This commit was constructed so the two
> preserved builds can be diffed against each other, which git cannot otherwise
> do — they were archived as separate trees with no common ancestor.

**See what changed between the two builds:**
https://github.com/dreamhub-archive/cowed/compare/main...2021-build

`main` holds the 2014 snapshot — the fuller build, 135 source files and five
maps. This branch holds the 2021 rebuild: fewer maps, a reorganised codebase,
and MySQL-backed persistence in place of BYOND's save files.

Because the trees were reorganised (`code/` became `coding/`, with a separate
`alog_src/` for admin logging), the diff reports much of the project as removed
and re-added. That reflects the reorganisation, not deletion of the game.

The 2021 build is also published in its own right, with its own description and
README, at https://github.com/dreamhub-archive/cowed-2021

**Browse either with sprite previews:**
https://archive.atomixentertainment.org/cowed
