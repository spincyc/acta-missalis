# roman-holy-week: Uses exempted by Quo primum

Part of the unified derived repository `spincyc/acta-missalis` (https://github.com/spincyc/acta-missalis).
It is a replaceable build artifact generated from Triptych's tracked inventories
under `src/sources/inventories/`:

    roman-holy-week-acts-v1.toml

A commit is normally an ACT -- a promulgation, revision, reform, rubrical code
or exemption -- and cites its instrument. A printing is normally NOT an act:
printings are witnesses, under `witnesses/`, and hang beneath the history.

THE ONE EXCEPTION DECLARES ITSELF. Where no act has been located for a missal
that survives, the printing stands as a station and its commit subject begins
`[printed]`. That is a WEAKER claim than every other commit here.

READ THE TRUE HISTORICAL DATES FROM THE SUBJECT LINE AND TRAILERS.
Every commit subject begins with the act's true date (e.g. `1570-07-14`), which
also rides in the `Act-date:` trailer and in `acts/`.

TIMESTAMP POLICY (`synthetic-chronological-epoch-v1`):
Git rejects pre-1970 commit timestamps (`fsck --strict` reports `badDate`), and
raw +10,000-year shifted timestamps overflow Git's 34-bit commit-graph date field
(ceiling near year 2514), breaking `git gc` and `git rev-list --date-order`.
To stay 100% clean under `git gc`, `git commit-graph write --reachable`, and
`git fsck --strict`, this published repository encodes each commit timestamp as
`2000-01-01T00:00:00Z + 60s * (historical_day_since_0001-01-01)` (monotonic on
same-day parent edges). `git log --date-order` therefore preserves true historical
chronology without overflowing any Git data structure.

NOTHING IN THIS SLICE IS WITHHELD, AND AN EMPTY LINE IS NOT A WITHHOLDING.
Counted from the rows, the rows that withhold their words:

    0 of 38 units
    0 of 42 departures

Every unit file here carries whatever words the record holds for it,
so where a file shows none, the record holds none: nobody has read them, or
there are none to read.

Other slices this tool emits DO withhold, and where they do, the line that
would carry the words reads `[incipit withheld: <the reason>]` instead.
No file in this repository carries that banner, and its absence is a fact
about this slice rather than a silence of the generator.

THE RIGHTS THIS SLICE RECORDS, AND WHAT THEY ARE NOT.
Rights are recorded on WITNESSES -- the printings and editions the readings were
taken from -- and not on acts: an act is an event and carries no rights of its
own. Counted from the rows, of 9 witnesses here:

    public-domain  8
    unresolved     1

The readings this project has NOT established a right to redistribute are
named rather than left to be counted:

Recorded `unresolved`, each with the act it attests:

    missale-romanum-later-composite-pre-1955-body  editio-typica-1920

READ THE BASIS, NOT THE LABEL. Every file under witnesses/ carries the
`rights basis` on which this project recorded that value. The value is this
project's own conclusion about its own use, under the law of the United States.
It is not a licence issued to you, not a determination for your jurisdiction,
and not a warranty that the conclusion is right; some of these bases are weaker
than others, and doubts this project holds about its own are recorded in the
decision record named below rather than settled here.

SO THIS REPOSITORY IS NOT A PUBLICATION CLEARANCE FOR ANYTHING IN IT, and least
of all for the works behind the witnesses recorded `unresolved`.

Whether a slice emitted by tools/act-history may be published at all is decided
in the Triptych repository, at

    src/sources/inventories/act-history-repository-publication-v1.toml

on that record's terms and not on this file's. Making a copy of it private does
not change that answer: the rule that record applies asks whether the bytes
entered a repository and a build product, not who may read them afterwards.

NOTHING MOVES BETWEEN THIS REPOSITORY AND ANOTHER BY A GIT OPERATION.

Not into it and not out of it. Do not fetch, pull, merge, rebase, cherry-pick,
submodule or subtree-merge between this repository and the Triptych repository
that generated it, in EITHER direction, and do not do it between this repository
and ~/git/lt-hist or anything under it. THE ONLY ADMISSIBLE MOVEMENT OF CONTENT
IS EXTRACTION OF NAMED FILES FROM A WORKING TREE, one file at a time, chosen
deliberately.

The reason is not tidiness and it is specific. ~/git/lt-hist/build/roman-
liturgy-history is itself a git repository -- 25 commits narrating a text corpus
version by version -- and it carries versions this project has EXCLUDED on
rights grounds, in commits whose messages assert that those versions were
implemented, under front matter a rights audit forbids from travelling at all.
One `git fetch`, `git merge`, `git cherry-pick` or subtree merge would import
those objects, and it would be IRREVERSIBLE: deleting a file in a later commit
does not remove it from the history, and every clone taken before a rewrite
keeps it.

That is why the prohibition runs both ways rather than only inward. A workflow
that operates repositories beside the main one is exactly the workflow in which
`git remote add` and `git fetch <path>` stop being deliberate acts and become
ordinary gestures, and the mistake an ordinary gesture makes here is the one
that cannot be taken back.

The audit that ruled on lt-hist is, in the Triptych repository,

    src/sources/inventories/lt-hist-rights-audit-v1.toml

and its words are: "The generated repository must not be fetched, merged,
cherry-picked, submoduled, or subtree-merged. Any fold-in extracts named files
from the working tree."

That ruling stands unchanged and is narrowed by nothing written here. This
paragraph restates it, in its own terms, for the repository you are holding.

Quo primum did not abolish every other use. It excepted those whose institution
was approved by the Apostolic See or whose custom had been kept above two hundred
years, and said of them in terms that it took their manner of celebrating away by
no means. Those uses -- among them the Ambrosian, the Lyonese, and the uses of
the Dominicans, Carmelites and Carthusians -- kept their own Holy Week and never
returned to this line. This tracer holds no witness for any of them, so the line
has its birth act and nothing after it. An empty branch that is honestly empty
is the point: the fork is in the record because an act put it there, and its
emptiness measures what this corpus holds, not what happened.
