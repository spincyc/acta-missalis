# Acta Missalis — Catholic Eucharistic Liturgical History in Git

**Repository:** [`spincyc/acta-missalis`](https://github.com/spincyc/acta-missalis)  
**Interactive Web Reader:** [Triptych Missal Timeline](https://spincyc.github.io/triptych/history/) (canonical site: [`mystago.gy/history/`](https://mystago.gy/history/))  
**Canonical Source Repository:** [`spincyc/triptych`](https://github.com/spincyc/triptych)

`spincyc/acta-missalis` is a **derived, replaceable parallel Git repository** built
mechanically by `tools/act-history publish-repo` from Triptych's tracked inventories and
checked original-language witnesses. It brings together the normative act histories of
the Latin Missal, independently collated public-domain liturgical texts across Catholic
Western and Eastern rites, verified edition-lineage chains, and the full chronological
book-state atlas — in a form natively inspectable with `git log`, `git diff`, and
`git merge-base`.

> **Replaceable Build Artifact:** Every commit in this repository is regenerated
> deterministically from `spincyc/triptych` (`src/sources/inventories/`). Corrections
> replace this derived repository in full by force-push under written replaceability
> authority recorded in `spincyc/triptych:PROJECT-WORK.md` (2026-12-03). The canonical
> record of work is `spincyc/triptych`, where non-rewrite history discipline applies
> undiminished.

## At a Glance

- **Mapped Liturgical Traditions:** 278 across 10 rite families and 11 geographic regions
- **Chronological Book Stages:** 569 stages in 42 dossiers (`atlas/stages/`)
- **Checked Original-Language Native Editions:** 47 (`version/*`, `witness/*`, and `main:editions/`)
- **Evidence-Backed Multi-Commit Lineage Chains:** 5 (`lineage/*`)
- **Bounded Reconstructions & Text Sets:** 61 (`reconstruction/*`)
- **Normative & Printed Act Stations:** 71 across 2 liturgical slices (`acts/latin-missal/*`, `acts/roman-holy-week/*`)
- **Bounded Witness Comparisons:** 61 (`atlas/comparisons.json`)
- **Cross-Tradition Research Relationships:** 92 (`atlas/relationships.json`)

## Rite Families (10)

| Rite Family | Slug | Mapped Traditions | Documented Stages | Checked Native Editions |
| --- | --- | ---: | ---: | ---: |
| Roman & Curial | `roman-curial` | 37 | 79 | 5 |
| Western Local Uses | `western-local-uses` | 154 | 210 | 10 |
| Religious Orders | `western-religious-orders` | 26 | 96 | 11 |
| Western Non-Roman Rites | `western-non-roman` | 9 | 28 | 1 |
| Byzantine | `byzantine` | 22 | 65 | 4 |
| Alexandrian | `alexandrian` | 6 | 11 | 3 |
| Armenian | `armenian` | 4 | 14 | 3 |
| East Syriac | `east-syriac` | 3 | 20 | 4 |
| West Syriac | `west-syriac` | 4 | 25 | 6 |
| Missionary & Personal Uses | `modern-missionary` | 13 | 21 | 0 |

## Geographic Regions (11)

| Region | Slug | Mapped Traditions | Documented Stages |
| --- | --- | ---: | ---: |
| Rome & Italy | `rome-italy` | 28 | 101 |
| France & Low Countries | `france-low-countries` | 103 | 173 |
| Britain & Ireland | `british-isles` | 12 | 18 |
| Iberia | `iberian-peninsula` | 17 | 28 |
| Central & Northern Europe | `central-northern-europe` | 67 | 100 |
| Eastern Europe & Balkans | `eastern-europe-balkans` | 15 | 40 |
| Levant & Near East | `levant-near-east` | 6 | 34 |
| Mesopotamia, Persia & Caucasus | `mesopotamia-caucasus` | 7 | 24 |
| Egypt & Horn of Africa | `egypt-horn-of-africa` | 7 | 12 |
| South & East Asia | `south-east-asia` | 8 | 28 |
| Americas, Africa & Global | `americas-global` | 8 | 11 |

## Repository Layout & Branch Guide

| Ref / Path | Contents |
| --- | --- |
| `main` (default `HEAD`) | This guide (`README.md`), `LICENSE`, `THIRD_PARTY.md`, chronological atlas (`atlas/`), and browseable checked texts (`editions/<rite-family>/<id>/`) |
| `acts/latin-missal/<line>` | Latin Missal act-history DAG (59 stations across 17 lines, 1484–2023) |
| `acts/roman-holy-week/<line>` | Roman Holy Week act-history tracer (12 stations across 2 lines, 1570–1962) |
| `typica`, `exempt-uses` | Compatibility aliases pointing to `acts/roman-holy-week/{typica,exempt-uses}` |
| `act/<slice>/<act-id>` (tags) | Per-act tags across `latin-missal` and `roman-holy-week` |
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

# Inspect normative act-history reforms and automatic rename detection (1955 Holy Week):
git log --oneline --graph acts/latin-missal/typica acts/latin-missal/usus-antiquior
git show -M act/roman-holy-week/maxima-redemptionis-1955
git merge-base acts/latin-missal/typica acts/latin-missal/usus-antiquior
```

## Checked Original-Language Native Editions (`version/*` & `editions/`)

| Version ID | Rite Family | Historical Date | Languages | Units | Verified Parents | Browse on `main` |
| --- | --- | --- | --- | ---: | --- | --- |
| [`coptic-1736-basil-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/coptic-1736-basil-anaphora) | `alexandrian` | 1736 Rome publication (colophon 3 Baunah / 13 June 1736) | `cop` | 8 | _isolated root_ | [`editions/alexandrian/coptic-1736-basil-anaphora`](editions/alexandrian/coptic-1736-basil-anaphora/README.md) |
| [`tuki-1736-arabic-creed`](https://github.com/spincyc/acta-missalis/tree/version/tuki-1736-arabic-creed) | `alexandrian` | 1736 publication | `ar` | 1 | _isolated root_ | [`editions/alexandrian/tuki-1736-arabic-creed`](editions/alexandrian/tuki-1736-arabic-creed/README.md) |
| [`geez-1914-apostles-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/geez-1914-apostles-anaphora) | `alexandrian` | Ethiopian year 1907 (1914/15) Asmara imprint; approbation 25 Feb 1913, imprimatur 12 Apr 1913 | `gez` | 6 | _isolated root_ | [`editions/alexandrian/geez-1914-apostles-anaphora`](editions/alexandrian/geez-1914-apostles-anaphora/README.md) |
| [`armenian-1642-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/armenian-1642-badarak-anaphora) | `armenian` | 1642 Rome publication (following 1636 review certificate) | `hy` | 6 | _isolated root_ | [`editions/armenian/armenian-1642-badarak-anaphora`](editions/armenian/armenian-1642-badarak-anaphora/README.md) |
| [`armenian-1677-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/armenian-1677-badarak-anaphora) | `armenian` | 1677 Rome Propaganda Fide publication (Biblioteca Angelica bound copy, bibliography entry 103) | `hy` | 6 | _isolated root_ | [`editions/armenian/armenian-1677-badarak-anaphora`](editions/armenian/armenian-1677-badarak-anaphora/README.md) |
| [`armenian-1823-badarak-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/armenian-1823-badarak-anaphora) | `armenian` | 1823 Venice San Lazzaro publication | `hy` | 6 | `armenian-1677-badarak-anaphora` | [`editions/armenian/armenian-1823-badarak-anaphora`](editions/armenian/armenian-1823-badarak-anaphora/README.md) |
| [`byzantine-1738-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/byzantine-1738-chrysostom-anaphora) | `byzantine` | April 1738 printing (AM 7246 / AD 1738; Rome Propaganda Fide attributed by BnF catalogue) | `grc` | 10 | _isolated root_ | [`editions/byzantine/byzantine-1738-chrysostom-anaphora`](editions/byzantine/byzantine-1738-chrysostom-anaphora/README.md) |
| [`byzantine-1754-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/byzantine-1754-chrysostom-anaphora) | `byzantine` | 1754 Rome publication | `grc` | 10 | _isolated root_ | [`editions/byzantine/byzantine-1754-chrysostom-anaphora`](editions/byzantine/byzantine-1754-chrysostom-anaphora/README.md) |
| [`byzantine-1873-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/byzantine-1873-chrysostom-anaphora) | `byzantine` | 1873 Rome publication | `grc` | 10 | _isolated root_ | [`editions/byzantine/byzantine-1873-chrysostom-anaphora`](editions/byzantine/byzantine-1873-chrysostom-anaphora/README.md) |
| [`byzantine-barberini-336-brightman-1896-chrysostom-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/byzantine-barberini-336-brightman-1896-chrysostom-anaphora) | `byzantine` | 1896 Oxford Clarendon critical edition (mediating 8th-century MS Vatican Barberini gr. 336) | `grc` | 10 | _isolated root_ | [`editions/byzantine/byzantine-barberini-336-brightman-1896-chrysostom-anaphora`](editions/byzantine/byzantine-barberini-336-brightman-1896-chrysostom-anaphora/README.md) |
| [`chaldean-1767-addai-mari`](https://github.com/spincyc/acta-missalis/tree/version/chaldean-1767-addai-mari) | `east-syriac` | 1767 | `syr` | 8 | _isolated root_ | [`editions/east-syriac/chaldean-1767-addai-mari`](editions/east-syriac/chaldean-1767-addai-mari/README.md) |
| [`syro-malabar-1898-preparation-qurbana`](https://github.com/spincyc/acta-missalis/tree/version/syro-malabar-1898-preparation-qurbana) | `east-syriac` | 1898 | `syr` | 4 | _isolated root_ | [`editions/east-syriac/syro-malabar-1898-preparation-qurbana`](editions/east-syriac/syro-malabar-1898-preparation-qurbana/README.md) |
| [`chaldean-1901-addai-mari`](https://github.com/spincyc/acta-missalis/tree/version/chaldean-1901-addai-mari) | `east-syriac` | 1901 | `syr` | 8 | _isolated root_ | [`editions/east-syriac/chaldean-1901-addai-mari`](editions/east-syriac/chaldean-1901-addai-mari/README.md) |
| [`syro-malabar-1906-addai-mari`](https://github.com/spincyc/acta-missalis/tree/version/syro-malabar-1906-addai-mari) | `east-syriac` | 1906 | `syr` | 8 | _isolated root_ | [`editions/east-syriac/syro-malabar-1906-addai-mari`](editions/east-syriac/syro-malabar-1906-addai-mari/README.md) |
| [`roman-1570-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/roman-1570-canon-missae) | `roman-curial` | 1570 Rome publication | `la` | 16 | _isolated root_ | [`editions/roman-curial/roman-1570-canon-missae`](editions/roman-curial/roman-1570-canon-missae/README.md) |
| [`roman-1604-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/roman-1604-canon-missae) | `roman-curial` | 1604 Rome, Typographia Vaticana publication (title MDCIIII); Cum sanctissimum dated 7 July 1604 | `la` | 17 | `roman-1570-canon-missae` | [`editions/roman-curial/roman-1604-canon-missae`](editions/roman-curial/roman-1604-canon-missae/README.md) |
| [`roman-1635-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/roman-1635-canon-missae) | `roman-curial` | 1635 Rome, Typographia Vaticana printing (title and colophon MDCXXXV) of the Urbanian recension approved by Si quid est, 2 September 1634 | `la` | 17 | `roman-1604-canon-missae` | [`editions/roman-curial/roman-1635-canon-missae`](editions/roman-curial/roman-1635-canon-missae/README.md) |
| [`verona-feltoe-1896-nativity-propers`](https://github.com/spincyc/acta-missalis/tree/version/verona-feltoe-1896-nativity-propers) | `roman-curial` | 1896 critical edition (mediating Verona Biblioteca Capitolare Cod. LXXXV [80], copied 551-600) | `la` | 43 | _isolated root_ | [`editions/roman-curial/verona-feltoe-1896-nativity-propers`](editions/roman-curial/verona-feltoe-1896-nativity-propers/README.md) |
| [`gregorian-wilson-1915-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/gregorian-wilson-1915-canon-missae) | `roman-curial` | 1915 critical edition (mediating ninth-century Hadrianum witnesses R, C, O) | `la` | 14 | _isolated root_ | [`editions/roman-curial/gregorian-wilson-1915-canon-missae`](editions/roman-curial/gregorian-wilson-1915-canon-missae/README.md) |
| [`maronite-1594-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/maronite-1594-anaphora) | `west-syriac` | 1594 (Syriac title 1592) | `syr` | 5 | _isolated root_ | [`editions/west-syriac/maronite-1594-anaphora`](editions/west-syriac/maronite-1594-anaphora/README.md) |
| [`syriac-1843-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/syriac-1843-anaphora) | `west-syriac` | 1843 | `syr` | 6 | _isolated root_ | [`editions/west-syriac/syriac-1843-anaphora`](editions/west-syriac/syriac-1843-anaphora/README.md) |
| [`syriac-1881-diaconicon-qurbono`](https://github.com/spincyc/acta-missalis/tree/version/syriac-1881-diaconicon-qurbono) | `west-syriac` | 1881 | `syr` | 12 | _isolated root_ | [`editions/west-syriac/syriac-1881-diaconicon-qurbono`](editions/west-syriac/syriac-1881-diaconicon-qurbono/README.md) |
| [`syriac-1905-diaconicon-qurbono`](https://github.com/spincyc/acta-missalis/tree/version/syriac-1905-diaconicon-qurbono) | `west-syriac` | 1905 | `syr` | 12 | _isolated root_ | [`editions/west-syriac/syriac-1905-diaconicon-qurbono`](editions/west-syriac/syriac-1905-diaconicon-qurbono/README.md) |
| [`maronite-1908-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/maronite-1908-anaphora) | `west-syriac` | 1908 (second printing of Dibs 1888) | `syr` | 5 | _isolated root_ | [`editions/west-syriac/maronite-1908-anaphora`](editions/west-syriac/maronite-1908-anaphora/README.md) |
| [`syriac-1922-anaphora`](https://github.com/spincyc/acta-missalis/tree/version/syriac-1922-anaphora) | `west-syriac` | 1922 | `syr` | 6 | `syriac-1843-anaphora` | [`editions/west-syriac/syriac-1922-anaphora`](editions/west-syriac/syriac-1922-anaphora/README.md) |
| [`paris-1481-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/paris-1481-canon-missae) | `western-local-uses` | 22 September 1481 Paris publication (Dupré and Huym colophon) | `la` | 16 | _isolated root_ | [`editions/western-local-uses/paris-1481-canon-missae`](editions/western-local-uses/paris-1481-canon-missae/README.md) |
| [`liege-1499-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/liege-1499-canon-missae) | `western-local-uses` | 24 November 1499 Paris publication (Johannes Higman colophon) | `la` | 16 | _isolated root_ | [`editions/western-local-uses/liege-1499-canon-missae`](editions/western-local-uses/liege-1499-canon-missae/README.md) |
| [`mozarabic-1500-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1500-benedictio-panis) | `western-local-uses` | 1500 | `la` | 9 | _isolated root_ | [`editions/western-local-uses/mozarabic-1500-benedictio-panis`](editions/western-local-uses/mozarabic-1500-benedictio-panis/README.md) |
| [`mozarabic-1500-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1500-ordo-missae) | `western-local-uses` | 1500 | `la` | 20 | _isolated root_ | [`editions/western-local-uses/mozarabic-1500-ordo-missae`](editions/western-local-uses/mozarabic-1500-ordo-missae/README.md) |
| [`tarazona-1500-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/tarazona-1500-canon-missae) | `western-local-uses` | 13 February 1500 Pamplona publication (Brocar colophon) | `la` | 15 | _isolated root_ | [`editions/western-local-uses/tarazona-1500-canon-missae`](editions/western-local-uses/tarazona-1500-canon-missae/README.md) |
| [`bremen-1511-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/bremen-1511-canon-missae) | `western-local-uses` | 12 September 1511 Strasbourg publication (Renatus Beck colophon; 31 August 1511 archiepiscopal commission) | `la` | 15 | _isolated root_ | [`editions/western-local-uses/bremen-1511-canon-missae`](editions/western-local-uses/bremen-1511-canon-missae/README.md) |
| [`mozarabic-1755-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1755-benedictio-panis) | `western-local-uses` | 1755 | `la` | 9 | `mozarabic-1500-benedictio-panis` | [`editions/western-local-uses/mozarabic-1755-benedictio-panis`](editions/western-local-uses/mozarabic-1755-benedictio-panis/README.md) |
| [`mozarabic-1755-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1755-ordo-missae) | `western-local-uses` | 1755 | `la` | 20 | `mozarabic-1500-ordo-missae` | [`editions/western-local-uses/mozarabic-1755-ordo-missae`](editions/western-local-uses/mozarabic-1755-ordo-missae/README.md) |
| [`mozarabic-1804-benedictio-panis`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1804-benedictio-panis) | `western-local-uses` | 1804 | `la` | 9 | _isolated root_ | [`editions/western-local-uses/mozarabic-1804-benedictio-panis`](editions/western-local-uses/mozarabic-1804-benedictio-panis/README.md) |
| [`mozarabic-1804-ordo-missae`](https://github.com/spincyc/acta-missalis/tree/version/mozarabic-1804-ordo-missae) | `western-local-uses` | 1804 | `la` | 20 | _isolated root_ | [`editions/western-local-uses/mozarabic-1804-ordo-missae`](editions/western-local-uses/mozarabic-1804-ordo-missae/README.md) |
| [`stowe-warner-1915-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/stowe-warner-1915-canon-missae) | `western-non-roman` | 1915 critical edition (mediating Stowe core copied ca. 792, catalogue bounds 780-820, with undated Moelcaich revisions) | `la` | 16 | _isolated root_ | [`editions/western-non-roman/stowe-warner-1915-canon-missae`](editions/western-non-roman/stowe-warner-1915-canon-missae/README.md) |
| [`dominican-1550-canon`](https://github.com/spincyc/acta-missalis/tree/version/dominican-1550-canon) | `western-religious-orders` | 1550 Venice publication | `la` | 14 | _isolated root_ | [`editions/western-religious-orders/dominican-1550-canon`](editions/western-religious-orders/dominican-1550-canon/README.md) |
| [`dominican-1553-canon`](https://github.com/spincyc/acta-missalis/tree/version/dominican-1553-canon) | `western-religious-orders` | 1553 Venice publication | `la` | 14 | _isolated root_ | [`editions/western-religious-orders/dominican-1553-canon`](editions/western-religious-orders/dominican-1553-canon/README.md) |
| [`dominican-1603-canon`](https://github.com/spincyc/acta-missalis/tree/version/dominican-1603-canon) | `western-religious-orders` | 1603 Rome publication | `la` | 15 | _isolated root_ | [`editions/western-religious-orders/dominican-1603-canon`](editions/western-religious-orders/dominican-1603-canon/README.md) |
| [`dominican-1604-canon`](https://github.com/spincyc/acta-missalis/tree/version/dominican-1604-canon) | `western-religious-orders` | 1604 Rome publication | `la` | 15 | _isolated root_ | [`editions/western-religious-orders/dominican-1604-canon`](editions/western-religious-orders/dominican-1604-canon/README.md) |
| [`cistercian-1606-canon`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1606-canon) | `western-religious-orders` | 1606 Paris publication | `la` | 35 | _isolated root_ | [`editions/western-religious-orders/cistercian-1606-canon`](editions/western-religious-orders/cistercian-1606-canon/README.md) |
| [`cistercian-1606-offertory`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1606-offertory) | `western-religious-orders` | 1606 Paris publication | `la` | 7 | _isolated root_ | [`editions/western-religious-orders/cistercian-1606-offertory`](editions/western-religious-orders/cistercian-1606-offertory/README.md) |
| [`cistercian-1606-post-canon`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1606-post-canon) | `western-religious-orders` | 1606 Paris publication | `la` | 64 | _isolated root_ | [`editions/western-religious-orders/cistercian-1606-post-canon`](editions/western-religious-orders/cistercian-1606-post-canon/README.md) |
| [`cistercian-1657-canon`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1657-canon) | `western-religious-orders` | Paris Cramoisy printing of 1657; distinct from Vaussin’s mandate of 1655 | `la` | 52 | _isolated root_ | [`editions/western-religious-orders/cistercian-1657-canon`](editions/western-religious-orders/cistercian-1657-canon/README.md) |
| [`cistercian-1657-offertory`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1657-offertory) | `western-religious-orders` | 1657 Paris printing; distinct from the 1655 Vaussin mandate | `la` | 25 | _isolated root_ | [`editions/western-religious-orders/cistercian-1657-offertory`](editions/western-religious-orders/cistercian-1657-offertory/README.md) |
| [`cistercian-1657-pater-noster`](https://github.com/spincyc/acta-missalis/tree/version/cistercian-1657-pater-noster) | `western-religious-orders` | Paris Cramoisy printing1657; distinct from Vaussin mandate1655 | `la` | 8 | _isolated root_ | [`editions/western-religious-orders/cistercian-1657-pater-noster`](editions/western-religious-orders/cistercian-1657-pater-noster/README.md) |
| [`gilbertine-woolley-1921-canon-missae`](https://github.com/spincyc/acta-missalis/tree/version/gilbertine-woolley-1921-canon-missae) | `western-religious-orders` | 1922 Vol. II publication (Woolley 1921–1922 HBS LX; main text Lincoln MS 115 ca. 1175–1200 collated with Cambridge St John's MS 239 ca. 1260) | `la` | 15 | _isolated root_ | [`editions/western-religious-orders/gilbertine-woolley-1921-canon-missae`](editions/western-religious-orders/gilbertine-woolley-1921-canon-missae/README.md) |

## Act-History Lines (`acts/*`)

### Slice `roman-holy-week` (12 stations, 2 branch refs)

| Branch | Line | Tip Act | Tip Date |
| --- | --- | --- | --- |
| `acts/roman-holy-week/exempt-uses` | Uses exempted by Quo primum | `quo-primum-exemption-1570` | `1570-07-14` |
| `acts/roman-holy-week/typica` | Roman typical editions | `editio-typica-1962` | `1962-06-23` |

### Slice `latin-missal` (59 stations, 18 branch refs)

| Branch | Line | Tip Act | Tip Date |
| --- | --- | --- | --- |
| `acts/latin-missal/ambrosianum` | The Ambrosian rite of Milan | `ambrosianum-mediolani-1640` | `1640` |
| `acts/latin-missal/aquileiense` | The use of Aquileia | `aquileiense-1517` | `1517` |
| `acts/latin-missal/bracarense` | The rite of Braga | `decretum-missalis-bracarensis-1924` | `1924-12-09` |
| `acts/latin-missal/carmelitarum` | The Carmelite rite, of the use of the Holy Sepulchre | `carmelitarum-capitulum-1621` | `1621` |
| `acts/latin-missal/cartusiense` | The Carthusian rite | `cartusiense-capitulum-1679` | `1679` |
| `acts/latin-missal/cartusiense--cartusiense-spirae-1496` | The Carthusian rite | `cartusiense-spirae-1496` | `1496` |
| `acts/latin-missal/eboracensis` | The use of York | `eboracensis-1517` | `1517` |
| `acts/latin-missal/exempt-uses` | The exempting clause of Quo primum | `quo-primum-exemption-1570` | `1570-07-14` |
| `acts/latin-missal/lugdunense` | The Lyonnais use | `lugdunense-1503` | `1503` |
| `acts/latin-missal/monasticum` | The Benedictine monastic missal | `monasticum-casinense-1580` | `1580` |
| `acts/latin-missal/mozarabicum` | The Hispano-Mozarabic rite | `mozarabicum-migne-1862` | `1862` |
| `acts/latin-missal/praedicatorum` | The Dominican rite | `praedicatorum-xavierre-1604` | `1604` |
| `acts/latin-missal/praemonstratense` | The Premonstratensian rite | `praemonstratense-parisiis-1578` | `1578` |
| `acts/latin-missal/romana-curia` | Printed missals of the Roman use before Trent | `romanum-venetiis-1561` | `1561` |
| `acts/latin-missal/sarum` | The use of Sarum | `sarum-sarisburiensis-1554` | `1554` |
| `acts/latin-missal/slavonico` | The Roman rite in Old Church Slavonic, in the Glagolitic alphabet | `slavonico-1893` | `1893` |
| `acts/latin-missal/typica` | The Roman line: Tridentine mandate, typical editions, postconciliar editions | `reimpressio-emendata-2008` | `2008` |
| `acts/latin-missal/usus-antiquior` | The acts governing use of the 1962 Missal after 1970 | `rescriptum-traditionis-custodes-2023` | `2023-02-21` |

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

## Timestamp Policy (`synthetic-chronological-epoch-v1`)

True historical dates lead every commit subject (`1570-07-14  ...`, `1481  [witness] ...`)
and are recorded verbatim in commit trailers (`Act-date:`, `Historical-date-label:`,
`Historical-date-start:`, `Historical-date-end:`, `Historical-date-role:`) and inside
the tree (`acts/`, `reconstruction.json`).

Raw pre-1970 Unix timestamps are rejected by `git fsck --strict` (`badDate`) and GitHub's
receive check. Meanwhile, shifting raw timestamps by +10,000 years (as local `tools/act-history emit`
does) exceeds Git's 34-bit `commit-graph` timestamp ceiling (year 2514), causing `git gc`
to produce commit-graph overflow errors and corrupted `--date-order` traversals.

To guarantee that this published repository passes `git gc`, `git commit-graph write --reachable`,
and `git fsck --strict` cleanly on every clone and hosting service, every commit timestamp
is computed deterministically as:

```text
unix_seconds = 946684800 (2000-01-01T00:00:00Z) + 60 * (days_since_0001_01_01)
```

(with monotonic `+1s` tie-breaking along same-day parent edges). Every timestamp lands in
2000–2006 UTC — safely inside both 32-bit Unix time and 34-bit commit-graph bounds — while
`git log --date-order` preserves exact historical chronology.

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
    - Witnesses not recorded `public-domain` (contribute no withheld text): `1962-missale-romanum-cmaa` (`holy-see-post-1929`, attests `editio-typica-1962`), `1970-missale-romanum-typica` (`holy-see-post-1929`, attests `celebrationis-eucharisticae-1970`), `2002-missale-romanum-typica-tertia` (`holy-see-post-1929`, attests `de-editione-typica-tertia-2000`), `missale-romanum-later-composite-pre-1955-body` (`unresolved`, attests `editio-typica-1920`).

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
