# The Gilbertine Rite (Woolley 1921–1922 Vol. II): complete strict Canon Missae constituent

This is a complete snapshot within its explicitly reviewed native extent.
See coverage.json for whole-book versus constituent coverage and exclusions.
Git parents exist only where the exact binding has an evidence authorization receipt.
Every snapshot materializes its own verified literal text; no parent text is inherited.
The Git timestamp follows `year-shift-10000-v1` (historical year + 10,000; true year = displayed year - 10,000).
Historical date bounds and their event role remain in reconstruction.json.

## Visual Git Diffing

Text files use clause-per-line serialization (`act-history-ventilate/v1`) at semantic liturgical paths.
- Aligned witness (`bremen-1511-canon-missae`, 15 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/bremen-1511-canon-missae version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`dominican-1550-canon`, 14 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/dominican-1550-canon version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`dominican-1553-canon`, 14 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/dominican-1553-canon version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`dominican-1603-canon`, 14 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/dominican-1603-canon version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`dominican-1604-canon`, 14 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/dominican-1604-canon version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`gregorian-wilson-1915-canon-missae`, 14 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/gregorian-wilson-1915-canon-missae version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`liege-1499-canon-missae`, 15 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/liege-1499-canon-missae version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`paris-1481-canon-missae`, 15 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/paris-1481-canon-missae version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`roman-1570-canon-missae`, 15 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/roman-1570-canon-missae version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`roman-1604-canon-missae`, 15 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/roman-1604-canon-missae version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`roman-1635-canon-missae`, 15 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/roman-1635-canon-missae version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`stowe-warner-1915-canon-missae`, 15 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/stowe-warner-1915-canon-missae version/gilbertine-woolley-1921-canon-missae -- text/`
- Aligned witness (`tarazona-1500-canon-missae`, 15 shared semantic path(s); comparison only, not parentage): `git diff --word-diff=color version/tarazona-1500-canon-missae version/gilbertine-woolley-1921-canon-missae -- text/`

## Commit-Graph & `git gc` Warning

BEFORE YOU RUN `git gc` ON A CLONE OF THIS, TURN THE COMMIT-GRAPH OFF:

    git config gc.writeCommitGraph false

The repository this tool writes carries that setting, and LOCAL CONFIG DOES NOT
TRAVEL WITH A CLONE, so yours does not. This is the one hazard here that cannot
be fixed for you from this end, which is why it is written on the artifact.

`git gc` writes a commit-graph by default. A commit-graph stores a commit date
in 34 bits -- a ceiling near the year 2514 -- and every stamp here is its act's
date plus 10000 years, some eighteen times past that ceiling, so every one of
them wraps. What you get afterwards:

    git fsck --strict            exits non-zero and reports EVERY commit, as
                                 `commit date for commit <oid> in commit-graph
                                 is <wrapped> != <stamp>`
    git rev-list --date-order    reads the wrapped dates, and puts a commit of
                                 1570 ahead of one of 1962

No object is damaged and nothing is lost -- a commit-graph is a cache. Deleting
objects/info/commit-graph and objects/info/commit-graphs/ from the git directory
(under .git/ in an ordinary clone) restores both the fsck and the ordering, and
gc with the setting above leaves them alone. But a reader who runs ordinary
maintenance and then reads the output gets a repository their own tools call
corrupt and a date order that is wrong, with no warning from git.
