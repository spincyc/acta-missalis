# The Gilbertine Rite (Woolley 1921–1922 Vol. II): complete strict Canon Missae constituent

This is an isolated, bounded reconstruction from registered source owners.
It is not a promulgation, a complete missal, or an asserted historical revision.
The Git timestamp follows `year-shift-10000-v1` (historical year + 10,000; true year = displayed year - 10,000).
Target date: 1922 Vol. II publication (Woolley 1921–1922 HBS LX; main text Lincoln MS 115 ca. 1175–1200 collated with Cambridge St John's MS 239 ca. 1260).
Witness date: 1921–1922.
Whole reconstruction review date: 2026-12-03.

Read reconstruction.json, coverage.json, sources.json and each provenance record
before interpreting the clause-line text files. Serialization reuses the act
history's mechanical ventilate function and changes only whitespace. Provenance
retains the exact source-body hash separately from the serialized text hash.
Unknown acquisition or omitted coverage
does not mean a prayer was historically absent. These branches claim no text
inheritance from one another or from the separate normative act graph.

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
