# eastern-liturgies: The Syro-Malabar Catholic Qurbana

Part of the unified derived repository `spincyc/acta-missalis` (https://github.com/spincyc/acta-missalis).
It is a replaceable build artifact generated from Triptych's tracked inventories
under `src/sources/inventories/`:

    eastern-liturgies-acts-v1.toml

A commit is normally an ACT -- a promulgation, revision, reform, rubrical code
or exemption -- and cites its instrument. A printing is normally NOT an act:
printings are witnesses, under `witnesses/`, and hang beneath the history.

THE ONE EXCEPTION DECLARES ITSELF. Where no act has been located for a missal
that survives, the printing stands as a station and its commit subject begins
`[printed]`. That is a WEAKER claim than every other commit here.

READ THE TRUE HISTORICAL DATES FROM THE SUBJECT LINE, TRAILERS, OR STAMP − 10,000.
Every commit subject begins with the act's true date (e.g. `1570-07-14`), which
also rides in the `Act-date:` trailer and in `acts/`.

TIMESTAMP POLICY (`year-shift-10000-v1`):
Git rejects pre-1970 commit timestamps (`fsck --strict` reports `badDate`, and
GitHub refuses negative Unix epochs on push). Every commit timestamp here is
therefore the true promulgation/event date shifted forward by +10,000 years
(exactly 25 Gregorian 400-year cycles, preserving exact month, day, leap day,
and weekday: `1570-07-14` -> `11570-07-14`, `1962-06-23` -> `11962-06-23`,
`1970-03-26` -> `11970-03-26`), with monotonic `+1s` tie-breaking along same-day
parent edges.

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

NOTHING IN THIS SLICE IS WITHHELD, AND AN EMPTY LINE IS NOT A WITHHOLDING.
Counted from the rows, the rows that withhold their words:


Every unit file here carries whatever words the record holds for it,
so where a file shows none, the record holds none: nobody has read them, or
there are none to read.

Other slices this tool emits DO withhold, and where they do, the line that
would carry the words reads `[text withheld: <the reason>]` instead.
No file in this repository carries that banner, and its absence is a fact
about this slice rather than a silence of the generator.

THE RIGHTS THIS SLICE RECORDS, AND WHAT THEY ARE NOT.
Rights are recorded on WITNESSES -- the printings and editions the readings were
taken from -- and not on acts: an act is an event and carries no rights of its
own. Counted from the rows, of 64 witnesses here:

    holy-see-post-1929  8
    public-domain       40
    restricted          13
    unresolved          3

The readings this project has NOT established a right to redistribute are
named rather than left to be counted:

Recorded `holy-see-post-1929`, each with the act it attests:

    1940-rome-vulgata-chrysostom    russian-vulgata-1940
    1942-rome-ruthenian-liturgikon  ruthenian-1942-liturgikon
    1942-rome-vulgata-sluzhebnik    russian-vulgata-1942
    1944-rome-ruthenian-ordo        ruthenian-1944-ordo
    1945-geez-vatican-missal        geez-vatican-missal-1945
    1952-rome-hieratikon            greek-rome-1950-1952-hieratikon
    1953-rome-vulgata-supplement    russian-vulgata-1953
    1985-rome-eldarov               bulgarian-eldarov-1985

Recorded `restricted`, each with the act it attests:

    1931-blaj-liturghier              romanian-blaj-1931
    1933-ljubljana-slovenian          krizevci-ljubljana-1933
    1949-nyiregyhaza-extract          hungarian-extract-1949
    1965-trieste-slovenian            krizevci-slovenian-1965
    1967-grottaferrata-arberesh       italo-arberesh-1967
    1971-coptic-rome-khulagi          coptic-rome-khulagi-1971
    1976-presov-slovak-liturgikon     slovak-liturgikon-1976
    1978-pittsburgh-levkulic          pittsburgh-levkulic-1978
    1987-malankara-trivandrum-takso   malankara-takso-1987
    1999-lungro-faithful              italo-lungro-1999
    2006-jounieh-melkite              melkite-liturgy-book-2006
    2006-pittsburgh-divine-liturgies  pittsburgh-revised-2007
    2024-geez-joint-missal            geez-joint-missal-2024

Recorded `unresolved`, each with the act it attests:

    1934-malankara-pampakuda-takso  malankara-pampakuda-1934
    1936-chaldean-mosul-dominican   chaldean-mosul-1936
    1946-malabar-alwaye-taksa       malabar-alwaye-1946

READ THE BASIS, NOT THE LABEL. Every file under witnesses/ carries the
`rights basis` on which this project recorded that value. The value is this
project's own conclusion about its own use, under the law of the United States.
It is not a licence issued to you, not a determination for your jurisdiction,
and not a warranty that the conclusion is right; some of these bases are weaker
than others, and doubts this project holds about its own are recorded in the
decision record named below rather than settled here.

SO THIS REPOSITORY IS NOT A PUBLICATION CLEARANCE FOR ANYTHING IN IT, and least
of all for the works behind the witnesses recorded `holy-see-post-1929` and `restricted` and `unresolved`.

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

Runs from the 1599 Synod of Diamper (preceded by pre-Diamper Vat. sir. 66) through Rome Propaganda 1774-1775, 1845 exemplar, Mannanam 1898 / Puttenpalli 1906, Alwaye 1946, Pius XII's 26 June 1957 approval, Congregation Instruction Prot. 947/48 of 20 January 1962, the 1968 experimental Malayalam text, Decree Prot. N. 955/65 of 19 December 1985 (Raza inaugurated 8 Feb 1986), 3 April 1989 Taksa approval, the 2018 definitive restorations of Nestorius and Theodore, and Decree Prot. No. 0775/2021 of 8 September 2021 (uniform mode effective 28 November 2021).
