# Acta Missalis — Catholic Eucharistic Liturgical History in Git

**Repository:** [`spincyc/acta-missalis`](https://github.com/spincyc/acta-missalis)  
**Interactive Web Reader:** [Triptych Missal Timeline](https://spincyc.github.io/triptych/history/) (canonical site: [`mystago.gy/history/`](https://mystago.gy/history/))  
**Canonical Source Repository:** [`spincyc/triptych`](https://github.com/spincyc/triptych)

`spincyc/acta-missalis` is a **derived, replaceable parallel Git repository** built
mechanically by `tools/act-history publish-repo` from Triptych's tracked inventories and
checked original-language witnesses. It brings together the normative act histories of
the Latin Missal and Eastern Catholic liturgies, independently collated public-domain
liturgical texts across Catholic Western and Eastern rites, verified edition-lineage
chains, and the full chronological book-state atlas — in a form natively inspectable
with `git log`, `git diff`, and `git merge-base`.

> **Replaceable Build Artifact:** Every commit in this repository is regenerated
> deterministically from `spincyc/triptych` (`src/sources/inventories/`). Corrections
> replace this derived repository in full by force-push under written replaceability
> authority recorded in `spincyc/triptych:PROJECT-WORK.md` (2026-12-03). The canonical
> record of work is `spincyc/triptych`, where non-rewrite history discipline applies
> undiminished.

## At a Glance

- **Mapped Liturgical Traditions:** 289 across 10 rite families and 11 geographic regions
- **Chronological Book Stages:** 837 stages in 45 dossiers (`atlas:atlas/stages/`)
- **Checked Original-Language Native Editions:** 47 (`version/*`, `witness/*`, and `atlas:editions/`)
- **Evidence-Backed Multi-Commit Lineage Chains:** 5 (`lineage/*`)
- **Bounded Reconstructions & Text Sets:** 61 (`reconstruction/*`)
- **Normative & Printed Act Stations:** 395 across 3 liturgical slices (`main`, `acts/roman-holy-week/*`, `acts/latin-missal/*`, `acts/eastern-liturgies/*`)
- **Bounded Witness Comparisons:** 61 (`atlas:atlas/comparisons.json`)
- **Cross-Tradition Research Relationships:** 92 (`atlas:atlas/relationships.json`)

## Rite Families (10)

| Rite Family | Slug | Mapped Traditions | Documented Stages | Checked Native Editions |
| --- | --- | ---: | ---: | ---: |
| Roman & Curial | `roman-curial` | 37 | 98 | 5 |
| Western Local Uses | `western-local-uses` | 156 | 276 | 10 |
| Religious Orders | `western-religious-orders` | 26 | 120 | 11 |
| Western Non-Roman Rites | `western-non-roman` | 10 | 50 | 1 |
| Byzantine | `byzantine` | 24 | 122 | 4 |
| Alexandrian | `alexandrian` | 10 | 28 | 3 |
| Armenian | `armenian` | 4 | 29 | 3 |
| East Syriac | `east-syriac` | 4 | 35 | 4 |
| West Syriac | `west-syriac` | 5 | 45 | 6 |
| Missionary & Personal Uses | `modern-missionary` | 13 | 34 | 0 |

## Geographic Regions (11)

| Region | Slug | Mapped Traditions | Documented Stages |
| --- | --- | ---: | ---: |
| Rome & Italy | `rome-italy` | 25 | 150 |
| France & Low Countries | `france-low-countries` | 103 | 202 |
| Britain & Ireland | `british-isles` | 14 | 43 |
| Iberia | `iberian-peninsula` | 17 | 40 |
| Central & Northern Europe | `central-northern-europe` | 72 | 134 |
| Eastern Europe & Balkans | `eastern-europe-balkans` | 15 | 76 |
| Levant & Near East | `levant-near-east` | 8 | 58 |
| Mesopotamia, Persia & Caucasus | `mesopotamia-caucasus` | 7 | 47 |
| Egypt & Horn of Africa | `egypt-horn-of-africa` | 11 | 29 |
| South & East Asia | `south-east-asia` | 9 | 39 |
| Americas, Africa & Global | `americas-global` | 8 | 19 |

## Repository Layout & Branch Guide

| Ref / Path | Contents |
| --- | --- |
| `main` (default `HEAD`) | Promulgated Roman Missal act-history DAG (36 individual promulgation commits on `main`, 1562–2013 + 6 interim/sibling `typica--*` branch stations; exact alias `acts/latin-missal/typica`), carrying this guide (`README.md`), `LICENSE`, and `THIRD_PARTY.md` identically on every commit so diffs stay purely liturgical |
| [`atlas`](https://github.com/spincyc/acta-missalis/tree/atlas) | Chronological stage atlas (`atlas/`) and browseable checked original-language texts (`editions/<rite-family>/<id>/`) |
| `acts/latin-missal/<line>` | Latin Missal act-history DAG (202 stations across 20 lines, 1133–2024; parallel uses and post-1970 `usus-antiquior` remain parallel per Rule 2) |
| `acts/eastern-liturgies/<line>` | Eastern Catholic liturgical act-history DAG (181 stations across 23 Byzantine, Alexandrian, Armenian, West Syriac, and East Syriac lines, 1526–2024; canonical unions and erections distinguished from altar-book revisions) |
| `acts/roman-holy-week/<line>` | Roman Holy Week act-history tracer (12 stations across 2 lines, 1570–1962) |
| `typica`, `exempt-uses` | Compatibility aliases pointing to `acts/roman-holy-week/{typica,exempt-uses}` |
| `act/<slice>/<act-id>` (tags) | Per-act tags across `roman-holy-week`, `latin-missal`, `eastern-liturgies` |
| `lineage/<chain-id>` | Evidence-backed multi-commit lineage chain tips (`git log --stat -p lineage/<chain-id>`) |
| `version/<id>` & `witness/<id>` (tags) | Independently collated native-text witnesses; Git parents exist only where an independently verified `eucharistic-text-parentage` receipt authorizes them |
| `reconstruction/<id>` | Isolated-root branches for every bounded text set and native constituent |

## Evidence-Backed Lineage Chains (`lineage/*`)

Every Git parent edge below is authorized by an independently reviewed, hash-pinned `eucharistic-text-parentage` receipt (`text_inheritance: false`; each commit materializes its own checked witness text).

| Lineage Branch | Rite Family | Verified Chain | Explore History |
| --- | --- | --- | --- |
| [`lineage/armenian-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/lineage/armenian-badarak-anaphora) | `armenian` | `armenian-1677-badarak-anaphora` → `armenian-1823-badarak-anaphora` | `git log --stat -p lineage/armenian-badarak-anaphora` |
| [`lineage/mozarabic-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/lineage/mozarabic-benedictio-panis) | `western-local-uses` | `mozarabic-1500-benedictio-panis` → `mozarabic-1755-benedictio-panis` | `git log --stat -p lineage/mozarabic-benedictio-panis` |
| [`lineage/mozarabic-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/lineage/mozarabic-ordo-missae) | `western-local-uses` | `mozarabic-1500-ordo-missae` → `mozarabic-1755-ordo-missae` | `git log --stat -p lineage/mozarabic-ordo-missae` |
| [`lineage/roman-canon-missae`](https://github.com/spincyc/acta-missalis/tree/lineage/roman-canon-missae) | `roman-curial` | `roman-1570-canon-missae` → `roman-1604-canon-missae` → `roman-1635-canon-missae` | `git log --stat -p lineage/roman-canon-missae` |
| [`lineage/syriac-anaphora`](https://github.com/spincyc/acta-missalis/tree/lineage/syriac-anaphora) | `west-syriac` | `syriac-1843-anaphora` → `syriac-1922-anaphora` | `git log --stat -p lineage/syriac-anaphora` |

## Ready-to-Run `git diff --word-diff=color` Examples

Clone this repository and run word-level diffs directly across centuries, rites, and regions:

```bash
git clone https://github.com/spincyc/acta-missalis.git
cd acta-missalis
git config gc.writeCommitGraph false  # required before git gc (+10,000-year dates)
```

```bash
# Roman Canon evolution (Paris 1481 → Rome 1570 → Rome 1604 → Rome 1635)
git diff --word-diff=color version/paris-1481-canon-missae version/roman-1570-canon-missae -- text/

# Roman Canon post-Tridentine revisions (1570 → 1604)
git diff --word-diff=color version/roman-1570-canon-missae version/roman-1604-canon-missae -- text/

# Roman Canon Clement VIII to Urban VIII (1604 → 1635)
git diff --word-diff=color version/roman-1604-canon-missae version/roman-1635-canon-missae -- text/

# Dominican Rite Canon across sixteenth/seventeenth-century revisions (1550 → 1604)
git diff --word-diff=color version/dominican-1550-canon version/dominican-1604-canon -- text/

# Cistercian Rite Canon comparison (Paris 1606 vs Paris 1657)
git diff --word-diff=color version/cistercian-1606-canon version/cistercian-1657-canon -- text/

# Hispano-Mozarabic Benedictio panis (Toledo 1500 → Rome 1755, verified lineage)
git diff --word-diff=color version/mozarabic-1500-benedictio-panis version/mozarabic-1755-benedictio-panis -- text/

# Hispano-Mozarabic Ordo Missae (Toledo 1500 → Rome 1755 → Toledo 1804)
git diff --word-diff=color version/mozarabic-1500-ordo-missae version/mozarabic-1804-ordo-missae -- text/

# Byzantine Greek Anaphora of St. John Chrysostom (Rome 1754 vs Rome 1873)
git diff --word-diff=color version/byzantine-1754-chrysostom-anaphora version/byzantine-1873-chrysostom-anaphora -- text/

# Armenian Badarak Anaphora (1642 vs Venice 1823)
git diff --word-diff=color version/armenian-1642-badarak-anaphora version/armenian-1823-badarak-anaphora -- text/

# East Syriac / Chaldean Anaphora of Addai & Mari (Rome 1767 vs Mosul 1901)
git diff --word-diff=color version/chaldean-1767-addai-mari version/chaldean-1901-addai-mari -- text/

# East Syriac cross-regional: Chaldean 1901 vs Syro-Malabar Puttenpalli 1906
git diff --word-diff=color version/chaldean-1901-addai-mari version/syro-malabar-1906-addai-mari -- text/

# Maronite Anaphora (Rome 1594 vs Beirut 1908)
git diff --word-diff=color version/maronite-1594-anaphora version/maronite-1908-anaphora -- text/

# West Syriac Catholic Anaphora (Rome 1843 vs Sharfeh 1922)
git diff --word-diff=color version/syriac-1843-anaphora version/syriac-1922-anaphora -- text/

# Early Western Latin Canon: Gregorian Hadrianum vs Stowe Missal
git diff --word-diff=color version/gregorian-wilson-1915-canon-missae version/stowe-warner-1915-canon-missae -- text/

# Iberian pre-Tridentine Canon: Tarazona 1500 vs Rome 1570
git diff --word-diff=color version/tarazona-1500-canon-missae version/roman-1570-canon-missae -- text/

# Walk verified multi-commit lineage chains:
git log --stat -p lineage/armenian-badarak-anaphora
git log --stat -p lineage/mozarabic-benedictio-panis
git log --stat -p lineage/mozarabic-ordo-missae
git log --stat -p lineage/roman-canon-missae
git log --stat -p lineage/syriac-anaphora

# Inspect promulgated Roman Missal history on `main`, divergence with `usus-antiquior`, and 1955 Holy Week rename detection:
git log --oneline --graph main acts/latin-missal/usus-antiquior
git show -M act/latin-missal/maxima-redemptionis-1955
git merge-base main acts/latin-missal/usus-antiquior
```

## Checked Original-Language Native Editions (`version/*` & `atlas:editions/`)

| Version ID | Rite Family | Historical Date | Languages | Units | Verified Parents | Browse on `atlas` |
| --- | --- | --- | --- | ---: | --- | --- |
| [`coptic-1736-basil-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/coptic-1736-basil-anaphora) | `alexandrian` | 1736 Rome publication (colophon 3 Baunah / 13 June 1736) | `cop` | 8 | _isolated root_ | [`editions/alexandrian/coptic-1736-basil-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/alexandrian/coptic-1736-basil-anaphora/README.md) |
| [`tuki-1736-arabic-creed`](https://github.com/spincyc/acta-missalis/tree/version/tuki-1736-arabic-creed) | `alexandrian` | 1736 publication | `ar` | 1 | _isolated root_ | [`editions/alexandrian/tuki-1736-arabic-creed`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/alexandrian/tuki-1736-arabic-creed/README.md) |
| [`geez-1914-apostles-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/geez-1914-apostles-anaphora) | `alexandrian` | Ethiopian year 1907 (1914/15) Asmara imprint; approbation 25 Feb 1913, imprimatur 12 Apr 1913 | `gez` | 6 | _isolated root_ | [`editions/alexandrian/geez-1914-apostles-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/alexandrian/geez-1914-apostles-anaphora/README.md) |
| [`armenian-1642-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/armenian-1642-badarak-anaphora) | `armenian` | 1642 Rome publication (following 1636 review certificate) | `hy` | 6 | _isolated root_ | [`editions/armenian/armenian-1642-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/armenian/armenian-1642-badarak-anaphora/README.md) |
| [`armenian-1677-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/armenian-1677-badarak-anaphora) | `armenian` | 1677 Rome Propaganda Fide publication (Biblioteca Angelica bound copy, bibliography entry 103) | `hy` | 6 | _isolated root_ | [`editions/armenian/armenian-1677-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/armenian/armenian-1677-badarak-anaphora/README.md) |
| [`armenian-1823-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/armenian-1823-badarak-anaphora) | `armenian` | 1823 Venice San Lazzaro publication | `hy` | 6 | `armenian-1677-badarak-anaphora` | [`editions/armenian/armenian-1823-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/armenian/armenian-1823-badarak-anaphora/README.md) |
| [`byzantine-1738-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/byzantine-1738-chrysostom-anaphora) | `byzantine` | April 1738 printing (AM 7246 / AD 1738; Rome Propaganda Fide attributed by BnF catalogue) | `grc` | 10 | _isolated root_ | [`editions/byzantine/byzantine-1738-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/byzantine/byzantine-1738-chrysostom-anaphora/README.md) |
| [`byzantine-1754-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/byzantine-1754-chrysostom-anaphora) | `byzantine` | 1754 Rome publication | `grc` | 10 | _isolated root_ | [`editions/byzantine/byzantine-1754-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/byzantine/byzantine-1754-chrysostom-anaphora/README.md) |
| [`byzantine-1873-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/byzantine-1873-chrysostom-anaphora) | `byzantine` | 1873 Rome publication | `grc` | 10 | _isolated root_ | [`editions/byzantine/byzantine-1873-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/byzantine/byzantine-1873-chrysostom-anaphora/README.md) |
| [`byzantine-barberini-336-brightman-1896-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/byzantine-barberini-336-brightman-1896-chrysostom-anaphora) | `byzantine` | 1896 Oxford Clarendon critical edition (mediating 8th-century MS Vatican Barberini gr. 336) | `grc` | 10 | _isolated root_ | [`editions/byzantine/byzantine-barberini-336-brightman-1896-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/byzantine/byzantine-barberini-336-brightman-1896-chrysostom-anaphora/README.md) |
| [`chaldean-1767-addai-mari`](https://github.com/spincyc/acta-missalis/tree/version/chaldean-1767-addai-mari) | `east-syriac` | 1767 | `syr` | 8 | _isolated root_ | [`editions/east-syriac/chaldean-1767-addai-mari`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/east-syriac/chaldean-1767-addai-mari/README.md) |
| [`syro-malabar-1898-preparation-qurbana`](https://github.com/spincyc/acta-missalis/tree/version/syro-malabar-1898-preparation-qurbana) | `east-syriac` | 1898 | `syr` | 4 | _isolated root_ | [`editions/east-syriac/syro-malabar-1898-preparation-qurbana`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/east-syriac/syro-malabar-1898-preparation-qurbana/README.md) |
| [`chaldean-1901-addai-mari`](https://github.com/spincyc/acta-missalis/tree/version/chaldean-1901-addai-mari) | `east-syriac` | 1901 | `syr` | 8 | _isolated root_ | [`editions/east-syriac/chaldean-1901-addai-mari`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/east-syriac/chaldean-1901-addai-mari/README.md) |
| [`syro-malabar-1906-addai-mari`](https://github.com/spincyc/acta-missalis/tree/version/syro-malabar-1906-addai-mari) | `east-syriac` | 1906 | `syr` | 8 | _isolated root_ | [`editions/east-syriac/syro-malabar-1906-addai-mari`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/east-syriac/syro-malabar-1906-addai-mari/README.md) |
| [`roman-1570-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/roman-1570-canon-missae) | `roman-curial` | 1570 Rome publication | `la` | 16 | _isolated root_ | [`editions/roman-curial/roman-1570-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/roman-curial/roman-1570-canon-missae/README.md) |
| [`roman-1604-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/roman-1604-canon-missae) | `roman-curial` | 1604 Rome, Typographia Vaticana publication (title MDCIIII); Cum sanctissimum dated 7 July 1604 | `la` | 17 | `roman-1570-canon-missae` | [`editions/roman-curial/roman-1604-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/roman-curial/roman-1604-canon-missae/README.md) |
| [`roman-1635-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/roman-1635-canon-missae) | `roman-curial` | 1635 Rome, Typographia Vaticana printing (title and colophon MDCXXXV) of the Urbanian recension approved by Si quid est, 2 September 1634 | `la` | 17 | `roman-1604-canon-missae` | [`editions/roman-curial/roman-1635-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/roman-curial/roman-1635-canon-missae/README.md) |
| [`verona-feltoe-1896-nativity-propers`](https://github.com/spincyc/acta-missalis/tree/version/verona-feltoe-1896-nativity-propers) | `roman-curial` | 1896 critical edition (mediating Verona Biblioteca Capitolare Cod. LXXXV [80], copied 551-600) | `la` | 43 | _isolated root_ | [`editions/roman-curial/verona-feltoe-1896-nativity-propers`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/roman-curial/verona-feltoe-1896-nativity-propers/README.md) |
| [`gregorian-wilson-1915-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/gregorian-wilson-1915-canon-missae) | `roman-curial` | 1915 critical edition (mediating ninth-century Hadrianum witnesses R, C, O) | `la` | 14 | _isolated root_ | [`editions/roman-curial/gregorian-wilson-1915-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/roman-curial/gregorian-wilson-1915-canon-missae/README.md) |
| [`maronite-1594-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/maronite-1594-anaphora) | `west-syriac` | 1594 (Syriac title 1592) | `syr` | 5 | _isolated root_ | [`editions/west-syriac/maronite-1594-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/west-syriac/maronite-1594-anaphora/README.md) |
| [`syriac-1843-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/syriac-1843-anaphora) | `west-syriac` | 1843 | `syr` | 6 | _isolated root_ | [`editions/west-syriac/syriac-1843-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/west-syriac/syriac-1843-anaphora/README.md) |
| [`syriac-1881-diaconicon-qurbono`](https://github.com/spincyc/acta-missalis/tree/version/syriac-1881-diaconicon-qurbono) | `west-syriac` | 1881 | `syr` | 12 | _isolated root_ | [`editions/west-syriac/syriac-1881-diaconicon-qurbono`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/west-syriac/syriac-1881-diaconicon-qurbono/README.md) |
| [`syriac-1905-diaconicon-qurbono`](https://github.com/spincyc/acta-missalis/tree/version/syriac-1905-diaconicon-qurbono) | `west-syriac` | 1905 | `syr` | 12 | _isolated root_ | [`editions/west-syriac/syriac-1905-diaconicon-qurbono`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/west-syriac/syriac-1905-diaconicon-qurbono/README.md) |
| [`maronite-1908-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/maronite-1908-anaphora) | `west-syriac` | 1908 (second printing of Dibs 1888) | `syr` | 5 | _isolated root_ | [`editions/west-syriac/maronite-1908-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/west-syriac/maronite-1908-anaphora/README.md) |
| [`syriac-1922-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/syriac-1922-anaphora) | `west-syriac` | 1922 | `syr` | 6 | `syriac-1843-anaphora` | [`editions/west-syriac/syriac-1922-anaphora`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/west-syriac/syriac-1922-anaphora/README.md) |
| [`paris-1481-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/paris-1481-canon-missae) | `western-local-uses` | 22 September 1481 Paris publication (Dupré and Huym colophon) | `la` | 16 | _isolated root_ | [`editions/western-local-uses/paris-1481-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/paris-1481-canon-missae/README.md) |
| [`liege-1499-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/liege-1499-canon-missae) | `western-local-uses` | 24 November 1499 Paris publication (Johannes Higman colophon) | `la` | 16 | _isolated root_ | [`editions/western-local-uses/liege-1499-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/liege-1499-canon-missae/README.md) |
| [`mozarabic-1500-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1500-benedictio-panis) | `western-local-uses` | 1500 | `la` | 9 | _isolated root_ | [`editions/western-local-uses/mozarabic-1500-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/mozarabic-1500-benedictio-panis/README.md) |
| [`mozarabic-1500-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1500-ordo-missae) | `western-local-uses` | 1500 | `la` | 20 | _isolated root_ | [`editions/western-local-uses/mozarabic-1500-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/mozarabic-1500-ordo-missae/README.md) |
| [`tarazona-1500-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/tarazona-1500-canon-missae) | `western-local-uses` | 13 February 1500 Pamplona publication (Brocar colophon) | `la` | 15 | _isolated root_ | [`editions/western-local-uses/tarazona-1500-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/tarazona-1500-canon-missae/README.md) |
| [`bremen-1511-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/bremen-1511-canon-missae) | `western-local-uses` | 12 September 1511 Strasbourg publication (Renatus Beck colophon; 31 August 1511 archiepiscopal commission) | `la` | 15 | _isolated root_ | [`editions/western-local-uses/bremen-1511-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/bremen-1511-canon-missae/README.md) |
| [`mozarabic-1755-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1755-benedictio-panis) | `western-local-uses` | 1755 | `la` | 9 | `mozarabic-1500-benedictio-panis` | [`editions/western-local-uses/mozarabic-1755-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/mozarabic-1755-benedictio-panis/README.md) |
| [`mozarabic-1755-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1755-ordo-missae) | `western-local-uses` | 1755 | `la` | 20 | `mozarabic-1500-ordo-missae` | [`editions/western-local-uses/mozarabic-1755-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/mozarabic-1755-ordo-missae/README.md) |
| [`mozarabic-1804-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1804-benedictio-panis) | `western-local-uses` | 1804 | `la` | 9 | _isolated root_ | [`editions/western-local-uses/mozarabic-1804-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/mozarabic-1804-benedictio-panis/README.md) |
| [`mozarabic-1804-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1804-ordo-missae) | `western-local-uses` | 1804 | `la` | 20 | _isolated root_ | [`editions/western-local-uses/mozarabic-1804-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-local-uses/mozarabic-1804-ordo-missae/README.md) |
| [`stowe-warner-1915-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/stowe-warner-1915-canon-missae) | `western-non-roman` | 1915 critical edition (mediating Stowe core copied ca. 792, catalogue bounds 780-820, with undated Moelcaich revisions) | `la` | 16 | _isolated root_ | [`editions/western-non-roman/stowe-warner-1915-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-non-roman/stowe-warner-1915-canon-missae/README.md) |
| [`dominican-1550-canon`](https://github.com/spincyc/acta-missalis/tree/version/dominican-1550-canon) | `western-religious-orders` | 1550 Venice publication | `la` | 14 | _isolated root_ | [`editions/western-religious-orders/dominican-1550-canon`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/dominican-1550-canon/README.md) |
| [`dominican-1553-canon`](https://github.com/spincyc/acta-missalis/tree/version/dominican-1553-canon) | `western-religious-orders` | 1553 Venice publication | `la` | 14 | _isolated root_ | [`editions/western-religious-orders/dominican-1553-canon`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/dominican-1553-canon/README.md) |
| [`dominican-1603-canon`](https://github.com/spincyc/acta-missalis/tree/version/dominican-1603-canon) | `western-religious-orders` | 1603 Rome publication | `la` | 15 | _isolated root_ | [`editions/western-religious-orders/dominican-1603-canon`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/dominican-1603-canon/README.md) |
| [`dominican-1604-canon`](https://github.com/spincyc/acta-missalis/tree/version/dominican-1604-canon) | `western-religious-orders` | 1604 Rome publication | `la` | 15 | _isolated root_ | [`editions/western-religious-orders/dominican-1604-canon`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/dominican-1604-canon/README.md) |
| [`cistercian-1606-canon`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1606-canon) | `western-religious-orders` | 1606 Paris publication | `la` | 35 | _isolated root_ | [`editions/western-religious-orders/cistercian-1606-canon`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/cistercian-1606-canon/README.md) |
| [`cistercian-1606-offertory`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1606-offertory) | `western-religious-orders` | 1606 Paris publication | `la` | 7 | _isolated root_ | [`editions/western-religious-orders/cistercian-1606-offertory`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/cistercian-1606-offertory/README.md) |
| [`cistercian-1606-post-canon`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1606-post-canon) | `western-religious-orders` | 1606 Paris publication | `la` | 64 | _isolated root_ | [`editions/western-religious-orders/cistercian-1606-post-canon`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/cistercian-1606-post-canon/README.md) |
| [`cistercian-1657-canon`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1657-canon) | `western-religious-orders` | Paris Cramoisy printing of 1657; distinct from Vaussin’s mandate of 1655 | `la` | 52 | _isolated root_ | [`editions/western-religious-orders/cistercian-1657-canon`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/cistercian-1657-canon/README.md) |
| [`cistercian-1657-offertory`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1657-offertory) | `western-religious-orders` | 1657 Paris printing; distinct from the 1655 Vaussin mandate | `la` | 25 | _isolated root_ | [`editions/western-religious-orders/cistercian-1657-offertory`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/cistercian-1657-offertory/README.md) |
| [`cistercian-1657-pater-noster`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1657-pater-noster) | `western-religious-orders` | Paris Cramoisy printing1657; distinct from Vaussin mandate1655 | `la` | 8 | _isolated root_ | [`editions/western-religious-orders/cistercian-1657-pater-noster`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/cistercian-1657-pater-noster/README.md) |
| [`gilbertine-woolley-1921-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/gilbertine-woolley-1921-canon-missae) | `western-religious-orders` | 1922 Vol. II publication (Woolley 1921–1922 HBS LX; main text Lincoln MS 115 ca. 1175–1200 collated with Cambridge St John's MS 239 ca. 1260) | `la` | 15 | _isolated root_ | [`editions/western-religious-orders/gilbertine-woolley-1921-canon-missae`](https://github.com/spincyc/acta-missalis/tree/atlas/editions/western-religious-orders/gilbertine-woolley-1921-canon-missae/README.md) |

## Act-History Lines (`acts/*`)

### Slice `roman-holy-week` (12 stations, 2 branch refs)

| Branch | Line | Tip Act | Tip Date |
| --- | --- | --- | --- |
| `acts/roman-holy-week/exempt-uses` | Uses exempted by Quo primum | `quo-primum-exemption-1570` | `1570-07-14` |
| `acts/roman-holy-week/typica` | Roman typical editions | `editio-typica-1962` | `1962-06-23` |

### Slice `latin-missal` (202 stations, 36 branch refs)

| Branch | Line | Tip Act | Tip Date |
| --- | --- | --- | --- |
| `acts/latin-missal/ambrosianum` | The Ambrosian rite of Milan | `ambrosianum-delpini-promulgatio-2024` | `2024-03-28` |
| `acts/latin-missal/aquileiense` | The use of Aquileia | `aquileiense-concilium-utini-1596` | `1596-10` |
| `acts/latin-missal/bracarense` | The rite of Braga | `bracarense-decretum-facultativum-1971` | `1971-11-18` |
| `acts/latin-missal/carmelitarum` | The Carmelite rite, of the use of the Holy Sepulchre | `carmelitarum-proprium-1972` | `1972-09-17` |
| `acts/latin-missal/carmelitarum--carmelitarum-brixiae-1490` | The Carmelite rite, of the use of the Holy Sepulchre | `carmelitarum-brixiae-1490` | `1490-08-14` |
| `acts/latin-missal/carmelitarum--carmelitarum-sibert-1312` | The Carmelite rite, of the use of the Holy Sepulchre | `carmelitarum-sibert-1312` | `1312` |
| `acts/latin-missal/cartusiense` | The Carthusian rite | `cartusiense-calendarium-2018` | `2018-11-30` |
| `acts/latin-missal/cartusiense--cartusiense-guigo-1133` | The Carthusian rite | `cartusiense-guigo-1133` | `1133-12-22` |
| `acts/latin-missal/cisterciense` | The Cistercian rite | `cisterciense-ocist-proper-1977` | `1977-05-09` |
| `acts/latin-missal/cisterciense--cisterciense-ocso-proper-1975` | The Cistercian rite | `cisterciense-ocso-proper-1975` | `1975-09-16` |
| `acts/latin-missal/eboracensis` | The use of York | `eboracensis-act-of-uniformity-1559` | `1559-05-08` |
| `acts/latin-missal/exempt-uses` | The exempting clause of Quo primum | `quo-primum-exemption-1570` | `1570-07-14` |
| `acts/latin-missal/herefordense` | The use of Hereford | `herefordense-act-of-uniformity-1559` | `1559-05-08` |
| `acts/latin-missal/lugdunense` | The Lyonnais use | `lugdunense-src-1902` | `1902-05-01` |
| `acts/latin-missal/monasticum` | The Benedictine monastic missal | `monasticum-confoederatio-1974` | `1974-06-01` |
| `acts/latin-missal/monasticum--monasticum-bamberg-1481` | The Benedictine monastic missal | `monasticum-bamberg-1481` | `1481-07-31` |
| `acts/latin-missal/monasticum--monasticum-bursfelde-1518` | The Benedictine monastic missal | `monasticum-bursfelde-1518` | `1518-01` |
| `acts/latin-missal/mozarabicum` | The Hispano-Mozarabic rite | `mozarabicum-confirmatio-1994` | `1994-01-23` |
| `acts/latin-missal/mozarabicum--mozarabicum-admonet-nos-1508` | The Hispano-Mozarabic rite | `mozarabicum-admonet-nos-1508` | `1508-09-20` |
| `acts/latin-missal/mozarabicum--mozarabicum-migne-1862` | The Hispano-Mozarabic rite | `mozarabicum-migne-1862` | `1862` |
| `acts/latin-missal/parisiense` | The Parisian use | `parisiense-guibert-1873` | `1873-11-01` |
| `acts/latin-missal/praedicatorum` | The Dominican rite | `praedicatorum-proprium-1985` | `1983-08-15` |
| `acts/latin-missal/praedicatorum--praedicatorum-consurgit-1267` | The Dominican rite | `praedicatorum-consurgit-1267` | `1267-07-07` |
| `acts/latin-missal/praedicatorum--praedicatorum-venetiis-1482` | The Dominican rite | `praedicatorum-venetiis-1482` | `1482-12-24` |
| `acts/latin-missal/praemonstratense` | The Premonstratensian rite | `praemonstratense-crets-1936` | `1936-09-02` |
| `acts/latin-missal/romana-curia` | Printed missals of the Roman use before Trent | `romanum-venetiis-1561` | `1561` |
| `acts/latin-missal/romana-curia--burchard-ordo-1502` | Printed missals of the Roman use before Trent | `burchard-ordo-1502` | `1502` |
| `acts/latin-missal/sarum` | The use of Sarum | `sarum-act-of-uniformity-1559` | `1559-05-08` |
| `acts/latin-missal/slavonico` | The Roman rite in Old Church Slavonic, in the Glagolitic alphabet | `slavonico-vajs-1927` | `1927-03-09` |
| `acts/latin-missal/typica` | The Roman line: Tridentine mandate, typical editions, postconciliar editions | `paternas-vices-2013` | `2013-05-01` |
| `acts/latin-missal/typica--ordo-missae-typica-1969` | The Roman line: Tridentine mandate, typical editions, postconciliar editions | `ordo-missae-typica-1969` | `1969-04-06` |
| `acts/latin-missal/typica--preces-eucharisticae-1968` | The Roman line: Tridentine mandate, typical editions, postconciliar editions | `preces-eucharisticae-1968` | `1968-05-23` |
| `acts/latin-missal/typica--variationes-hebdomadae-sanctae-1965` | The Roman line: Tridentine mandate, typical editions, postconciliar editions | `variationes-hebdomadae-sanctae-1965` | `1965-03-07` |
| `acts/latin-missal/usus-antiquior` | The acts governing use of the 1962 Missal after 1970 | `rescriptum-traditionis-custodes-2023` | `2023-02-21` |
| `acts/latin-missal/usus-antiquior--cum-sanctissima-2020` | The acts governing use of the 1962 Missal after 1970 | `cum-sanctissima-2020` | `2020-02-22` |
| `acts/latin-missal/usus-antiquior--quo-magis-2020` | The acts governing use of the 1962 Missal after 1970 | `quo-magis-2020` | `2020-02-22` |

### Slice `eastern-liturgies` (181 stations, 38 branch refs)

| Branch | Line | Tip Act | Tip Date |
| --- | --- | --- | --- |
| `acts/eastern-liturgies/alexandrian-coptic` | Alexandrian Coptic Catholic liturgical line: Tuki 1736 to the 1990 Basil revision | `coptic-basil-revision-1990` | `1990-02-25` |
| `acts/eastern-liturgies/alexandrian-coptic--coptic-cairo-khulagi-1898` | Alexandrian Coptic Catholic liturgical line: Tuki 1736 to the 1990 Basil revision | `coptic-cairo-khulagi-1898` | `1898` |
| `acts/eastern-liturgies/alexandrian-ethiopian-eritrean` | Alexandrian Ge’ez Catholic liturgical line: Rome 1548 to the 2024 joint Ethiopian–Eritrean missal | `geez-multum-fructum-2015` | `2015-01-19` |
| `acts/eastern-liturgies/alexandrian-ethiopian-eritrean--geez-joint-missal-2024` | Alexandrian Ge’ez Catholic liturgical line: Rome 1548 to the 2024 joint Ethiopian–Eritrean missal | `geez-joint-missal-2024` | `2024-09-27` |
| `acts/eastern-liturgies/alexandrian-ethiopian-eritrean--geez-keren-blin-2008` | Alexandrian Ge’ez Catholic liturgical line: Rome 1548 to the 2024 joint Ethiopian–Eritrean missal | `geez-keren-blin-2008` | `2008-04-27` |
| `acts/eastern-liturgies/alexandrian-ethiopian-eritrean--geez-rome-tasfa-seyon-1548` | Alexandrian Ge’ez Catholic liturgical line: Rome 1548 to the 2024 joint Ethiopian–Eritrean missal | `geez-rome-tasfa-seyon-1548` | `1548` |
| `acts/eastern-liturgies/armenian-catholic` | Armenian Catholic liturgical line: Rome 1642 to Zmmar 2007 | `armenian-zmmar-decree-2006` | `2006-11-07` |
| `acts/eastern-liturgies/armenian-catholic--armenian-rome-khorhrdatetr-1777` | Armenian Catholic liturgical line: Rome 1642 to Zmmar 2007 | `armenian-rome-khorhrdatetr-1777` | `1777` |
| `acts/eastern-liturgies/armenian-catholic--armenian-rome-ordo-1642` | Armenian Catholic liturgical line: Rome 1642 to Zmmar 2007 | `armenian-rome-ordo-1642` | `1642` |
| `acts/eastern-liturgies/armenian-catholic--armenian-sanlazzaro-1717` | Armenian Catholic liturgical line: Rome 1642 to Zmmar 2007 | `armenian-sanlazzaro-1717` | `1717-09-08` |
| `acts/eastern-liturgies/armenian-catholic--armenian-venice-1823` | Armenian Catholic liturgical line: Rome 1642 to Zmmar 2007 | `armenian-venice-1823` | `1823` |
| `acts/eastern-liturgies/armenian-catholic--armenian-vienna-1858` | Armenian Catholic liturgical line: Rome 1642 to Zmmar 2007 | `armenian-vienna-1858` | `1858` |
| `acts/eastern-liturgies/armenian-lviv` | Armenian Catholic Lviv regional line: 1630–1635 union and 1664–1681 Theatine reforms | `armenian-lviv-theatine-college-1664` | `1664` |
| `acts/eastern-liturgies/byzantine-albanian` | Albanian Greek Catholic Church (Southern Albania / Elbasan) | `albanian-inter-regiones-1939` | `1939-11-11` |
| `acts/eastern-liturgies/byzantine-belarusian` | Belarusian Greek Catholic Church | `belarusian-pochaiv-1788` | `1788` |
| `acts/eastern-liturgies/byzantine-belarusian--belarusian-apostolic-admin-2023` | Belarusian Greek Catholic Church | `belarusian-apostolic-admin-2023` | `2023-03-30` |
| `acts/eastern-liturgies/byzantine-bulgarian` | Bulgarian Greek Catholic Church (Eparchy of St. John XXIII of Sofia) | `bulgarian-sofia-eparchy-2019` | `2019-10-11` |
| `acts/eastern-liturgies/byzantine-croatia-serbia` | Byzantine Catholic Church of Croatia and Serbia (Križevci & Ruski Krstur) | `krizevci-slovenian-2022` | `2022-11-30` |
| `acts/eastern-liturgies/byzantine-hungarian-hajdudorog` | Hungarian Greek Catholic Church (Hajdúdorog Metropolitan Church) | `hungarian-in-hac-suprema-2015` | `2015-03-19` |
| `acts/eastern-liturgies/byzantine-italo-albanian` | Italo-Albanian Catholic Church (Grottaferrata, Lungro, Piana degli Albanesi) | `italo-lungro-1999` | `1999` |
| `acts/eastern-liturgies/byzantine-macedonian` | Macedonian Greek Catholic Church (Eparchy of Strumica–Skopje) | `macedonian-strumica-skopje-2018` | `2018-05-31` |
| `acts/eastern-liturgies/byzantine-melkite` | Melkite Greek Catholic Patriarchate of Antioch | `melkite-liturgy-book-2006` | `2006` |
| `acts/eastern-liturgies/byzantine-roman-greek` | Roman Greek Euchologion & Greek Byzantine Catholic Church | `greek-rome-1950-1952-hieratikon` | `1952-03` |
| `acts/eastern-liturgies/byzantine-romanian-blaj` | Romanian Greek Catholic Church (Blaj / Făgăraș and Alba Iulia) | `romanian-synod-2015` | `2015-05-20` |
| `acts/eastern-liturgies/byzantine-russian` | Russian Greek Catholic Church & Roman Vulgata Slavonic series | `russian-vulgata-1953` | `1953` |
| `acts/eastern-liturgies/byzantine-ruthenian-pittsburgh` | Pittsburgh Byzantine Ruthenian Metropolia (English line) | `pittsburgh-revised-2007` | `2007-01-06` |
| `acts/eastern-liturgies/byzantine-ruthenian-ukrainian` | Kyivan–Ruthenian–Ukrainian Byzantine Catholic line | `ugcc-sluzhebnik-2024` | `2024-01-25` |
| `acts/eastern-liturgies/byzantine-slovak` | Slovak Greek Catholic Church (Prešov Metropolitan Church) | `slovak-spiritali-emolumento-2008` | `2008-01-30` |
| `acts/eastern-liturgies/east-syriac-chaldean` | The Chaldean Catholic Taksa d-Raze | `chaldean-decree-31-2020` | `2020-02-17` |
| `acts/eastern-liturgies/east-syriac-chaldean--chaldean-urmia-audo-1906` | The Chaldean Catholic Taksa d-Raze | `chaldean-urmia-audo-1906` | `1906` |
| `acts/eastern-liturgies/east-syriac-malabar` | The Syro-Malabar Catholic Qurbana | `malabar-uniform-decree-2021` | `2021-09-08` |
| `acts/eastern-liturgies/east-syriac-malabar--malabar-anaphoras-2018` | The Syro-Malabar Catholic Qurbana | `malabar-anaphoras-2018` | `2018-12-15` |
| `acts/eastern-liturgies/east-syriac-malabar--malabar-mannanam-1898` | The Syro-Malabar Catholic Qurbana | `malabar-mannanam-1898` | `1893-11-16` |
| `acts/eastern-liturgies/west-syriac-catholic` | The Syriac Catholic Qurbono and auxiliary books | `syriac-catholic-beirut-service-1926` | `1926-05-15` |
| `acts/eastern-liturgies/west-syriac-catholic--syriac-catholic-leo13-sharfeh-1889` | The Syriac Catholic Qurbono and auxiliary books | `syriac-catholic-leo13-sharfeh-1889` | `1889-09-10` |
| `acts/eastern-liturgies/west-syriac-catholic--syriac-catholic-rahmani-missale-1922` | The Syriac Catholic Qurbono and auxiliary books | `syriac-catholic-rahmani-missale-1922` | `1922-12-08` |
| `acts/eastern-liturgies/west-syriac-malankara` | The Syro-Malankara Catholic Qurbana | `malankara-english-takso-2012` | `2012-11-27` |
| `acts/eastern-liturgies/west-syriac-maronite` | The Maronite Antiochene Qurbono | `maronite-decree-1512-2005` | `2005-06-29` |

## Bounded Reconstructions (`reconstruction/*`)

In addition to isolated-root `reconstruction/<id>` mirrors for every native edition above,
the following bounded reconstructions from checked passages and calendars are emitted as
isolated roots:

| Branch | Title | Units | Scope Status |
| --- | --- | ---: | --- |
| `reconstruction/brightman-1896-greek-basil` | Brightman 1896: Greek Basil remembrance, offering and invocation | 2 | `bounded-checked-greek-prayer-selection` |
| `reconstruction/brightman-1896-greek-chrysostom` | Brightman 1896: Greek Chrysostom remembrance, offering and invocation | 2 | `bounded-checked-greek-prayer-selection` |
| `reconstruction/brightman-1896-greek-james` | Brightman 1896: Greek James remembrance, offering and invocation | 2 | `bounded-checked-greek-prayer-selection` |
| `reconstruction/carmelite-1574-october-calendar` | Carmelite 1574: October 5 calendar entry | 1 | `bounded-checked-latin-calendar-row` |
| `reconstruction/carmelite-1621-october-calendar` | Carmelite 1621: October 5 calendar entry | 1 | `bounded-checked-latin-calendar-row` |
| `reconstruction/cistercian-1606-latin-ordinary` | Cistercian missal 1606: three selected Ordinary prayers | 3 | `bounded-checked-latin-ordinary-selection` |
| `reconstruction/cistercian-1657-latin-ordinary` | Cistercian missal 1657: three selected Ordinary prayers | 3 | `bounded-checked-latin-ordinary-selection` |
| `reconstruction/cummiskey-1861-latin-ordinary` | Cummiskey 1861 original-language Ordinary | 112 | `partial-book; complete-held-facing-language-columns` |
| `reconstruction/dominican-1550-suscepimus` | Dominican 1550: Suscepimus Deus collect | 1 | `bounded-checked-latin-collect-selection` |
| `reconstruction/dominican-1604-suscepimus` | Dominican 1604: Suscepimus Deus collect | 1 | `bounded-checked-latin-collect-selection` |
| `reconstruction/warner-1915-stowe-mass-prayers` | Warner 1915 Stowe Missal: Sanctus and two Canon prayers | 3 | `selected-complete-prayers` |
| `reconstruction/wilson-1894-gelasian-canon-prayers` | Wilson 1894 Gelasian Canon: Hanc igitur and Quam oblationem | 2 | `selected-complete-prayers` |
| `reconstruction/wilson-1915-gregorian-canon-memento` | Wilson 1915 Gregorian Canon: Memento for the living | 1 | `one-complete-prayer` |
| `reconstruction/wilson-1915-gregorian-canon-prayers` | Wilson 1915 Gregorian Canon: Hanc igitur and Quam oblationem | 2 | `selected-complete-prayers` |

### Excluded Non-Native Text Sets (Upstream Provenance Gate)

Zero bytes and no branch were emitted for the following non-native text set(s)
because the upstream text adapter refused an uncollated editorial-label provenance
entry:

- `roman-1962-proper-projection` (adapter `roman-1962-propers`): `Unsupported provenance relationship: mass-of-the-lords-supper/Without the washing of feet#1`

## Timestamp Policy (`year-shift-10000-v1` — +10,000-Year Shift)

True historical promulgation and event dates lead every commit subject (`1570-07-14  ...`,
`1481  [witness] ...`) and are recorded verbatim in commit trailers (`Act-date:`,
`Historical-date-label:`, `Historical-date-start:`, `Historical-date-end:`,
`Historical-date-role:`) and inside the tree (`acts/`, `reconstruction.json`).

Git stores commit timestamps as unsigned Unix seconds since `1970-01-01T00:00:00Z`;
negative pre-1970 timestamps fail `git fsck --strict` (`badDate`), print empty under every
`git log` date format, and are rejected by GitHub on push. Every commit timestamp here is
therefore shifted forward by **+10,000 years** (exactly 25 Gregorian 400-year
cycles), preserving exact month, day, leap day, and weekday so the true year is always
the displayed year minus 10,000:

```text
1570-07-14 -> 11570-07-14 12:00:00 +0000
1962-06-23 -> 11962-06-23 12:00:00 +0000
1970-03-26 -> 11970-03-26 12:00:00 +0000
```

(with monotonic `+1s` tie-breaking along same-day parent edges).

### Commit-Graph & `git gc` Warning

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

## Rights & Withholding Accounting

See [`LICENSE`](LICENSE) and [`THIRD_PARTY.md`](THIRD_PARTY.md) for the complete license
boundary and witness-by-witness rights ledger.

- **Code of Canon Law (`code-of-canon-law`) is excluded** from this liturgical repository.
- **Checked text sets & native editions:** 61 text sets (47 native editions), 100% verified `public-git` / US public domain via `verify_adapter()`.
- **Act-history withholding counts (computed from source rows):**
  - **`roman-holy-week`**: 0 of 38 units, 0 of 42 departures.
    - Nothing in this slice's units or departures is withheld.
    - Witnesses not recorded `public-domain` (contribute no withheld text): `missale-romanum-later-composite-pre-1955-body` (`unresolved`, attests `editio-typica-1920`).
  - **`latin-missal`**: 0 of 53 units, 2 of 55 departures.
    - Stated withholding reason (`[incipit withheld: ...]`): _a text of the 1970 typical edition, which this project may read and may not publish_
    - Witnesses not recorded `public-domain` (contribute no withheld text): `1933-missale-praedicatorum-gillet` (`unresolved`, attests `praedicatorum-gillet-1933`), `1935-missale-carmelitarum-romae` (`unresolved`, attests `carmelitarum-doswald-1935`), `1936-missale-praemonstratense-mechelen` (`unresolved`, attests `praemonstratense-crets-1936`), `1937-missale-romano-monasticum-rubrics` (`unresolved`, attests `monasticum-ratisbon-1937`), `1939-missale-praedicatorum-gillet` (`unresolved`, attests `praedicatorum-gillet-1939`), `1954-missale-ambrosianum-daverio` (`restricted`, attests `ambrosianum-schuster-1954`), `1962-missale-romanum-cmaa` (`holy-see-post-1929`, attests `editio-typica-1962`), `1965-missale-praedicatorum-rome` (`unresolved`, attests `praedicatorum-src-1965`), `1970-missale-romanum-typica` (`holy-see-post-1929`, attests `celebrationis-eucharisticae-1970`), `1975-proprium-missarum-osb` (`restricted`, attests `monasticum-confoederatio-1974`), `1981-missale-ambrosianum-typica` (`restricted`, attests `ambrosianum-martini-editio-latina-1981`), `1985-missale-et-lectionarium-op` (`restricted`, attests `praedicatorum-proprium-1985`), `1991-missale-hispano-mozarabicum-i` (`restricted`, attests `mozarabicum-confirmatio-1988`), `1994-missale-hispano-mozarabicum-ii` (`restricted`, attests `mozarabicum-confirmatio-1994`), `2002-missale-romanum-typica-tertia` (`holy-see-post-1929`, attests `de-editione-typica-tertia-2000`), `2021-missale-cartusiense` (`restricted`, attests `cartusiense-calendarium-2018`), `2024-messale-ambrosiano-premesse` (`restricted`, attests `ambrosianum-delpini-promulgatio-2024`), `missale-romanum-later-composite-pre-1955-body` (`unresolved`, attests `editio-typica-1920`).
  - **`eastern-liturgies`**: .
    - Nothing in this slice's units or departures is withheld.
    - Witnesses not recorded `public-domain` (contribute no withheld text): `1931-blaj-liturghier` (`restricted`, attests `romanian-blaj-1931`), `1933-ljubljana-slovenian` (`restricted`, attests `krizevci-ljubljana-1933`), `1934-malankara-pampakuda-takso` (`unresolved`, attests `malankara-pampakuda-1934`), `1936-chaldean-mosul-dominican` (`unresolved`, attests `chaldean-mosul-1936`), `1940-rome-vulgata-chrysostom` (`holy-see-post-1929`, attests `russian-vulgata-1940`), `1942-rome-ruthenian-liturgikon` (`holy-see-post-1929`, attests `ruthenian-1942-liturgikon`), `1942-rome-vulgata-sluzhebnik` (`holy-see-post-1929`, attests `russian-vulgata-1942`), `1944-rome-ruthenian-ordo` (`holy-see-post-1929`, attests `ruthenian-1944-ordo`), `1945-geez-vatican-missal` (`holy-see-post-1929`, attests `geez-vatican-missal-1945`), `1946-malabar-alwaye-taksa` (`unresolved`, attests `malabar-alwaye-1946`), `1949-nyiregyhaza-extract` (`restricted`, attests `hungarian-extract-1949`), `1952-rome-hieratikon` (`holy-see-post-1929`, attests `greek-rome-1950-1952-hieratikon`), `1953-rome-vulgata-supplement` (`holy-see-post-1929`, attests `russian-vulgata-1953`), `1965-trieste-slovenian` (`restricted`, attests `krizevci-slovenian-1965`), `1967-grottaferrata-arberesh` (`restricted`, attests `italo-arberesh-1967`), `1971-coptic-rome-khulagi` (`restricted`, attests `coptic-rome-khulagi-1971`), `1976-presov-slovak-liturgikon` (`restricted`, attests `slovak-liturgikon-1976`), `1978-pittsburgh-levkulic` (`restricted`, attests `pittsburgh-levkulic-1978`), `1985-rome-eldarov` (`holy-see-post-1929`, attests `bulgarian-eldarov-1985`), `1987-malankara-trivandrum-takso` (`restricted`, attests `malankara-takso-1987`), `1999-lungro-faithful` (`restricted`, attests `italo-lungro-1999`), `2006-jounieh-melkite` (`restricted`, attests `melkite-liturgy-book-2006`), `2006-pittsburgh-divine-liturgies` (`restricted`, attests `pittsburgh-revised-2007`), `2024-geez-joint-missal` (`restricted`, attests `geez-joint-missal-2024`).

## No Git-Level Movement Between Repositories (Bidirectional)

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
