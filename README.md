# Sermons of Charles H. Spurgeon

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A comprehensive Markdown edition of the complete 63-volume collection of sermons by Charles Haddon Spurgeon (1834–1892), widely known as the "Prince of Preachers." Preached at New Park Street Chapel and the Metropolitan Tabernacle in London and published weekly from 1855 to 1917 (continuing posthumously for twenty-five years after Spurgeon's death from remaining stenographic transcripts), this collection spans *The New Park Street Pulpit* (Volumes 1–6) and *The Metropolitan Tabernacle Pulpit* (Volumes 7–63), bringing together over 3,500 individual messages in clean, searchable UTF-8 Markdown with Hugo-compatible YAML front matter for study, sermon preparation, research, devotional reading, and digital publishing.

> “Visit many good books, but live in the Bible.”  
> — Charles H. Spurgeon

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Charles Haddon Spurgeon (1834–1892) |
| **Composition Date** | 1855–1891 (delivered); 1855–1917 (published weekly in 63 annual volumes) |
| **Original Language** | English |
| **Edition / Translator** | 63-Volume Complete Collection (*The New Park Street Pulpit*, Vols. 1–6, and *The Metropolitan Tabernacle Pulpit*, Vols. 7–63; Markdown digital edition) |
| **Repository Type** | Collection |

## File Structure

All 63 annual volumes are organized chronologically at the repository root (`3,598` Markdown content files excluding `README.md`: `64` `_index.md` files—root plus 63 volumes—and `3,534` sermon files covering numbered sermons `1`–`3563`, including `12` combined multi-number sermons and `20` `A`/`B`-suffixed paired sermons, with `25` omitted numbers):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── volume-1/                    # New Park Street Pulpit (1855; 50 files, #1–#53)
│   ├── _index.md
│   ├── sermon-1.md
│   ├── sermon-7-8.md
│   └── ... (sermon-53.md)
├── ...                          # volume-2/ through volume-6/ (sermon-<n>.md)
├── volume-6/                    # New Park Street Pulpit (1860; 59 files, #286–#347)
│   ├── _index.md
│   ├── sermon-286.md
│   └── ... (sermon-347.md)
├── volume-7/                    # Metropolitan Tabernacle Pulpit (1861; 66 files, #348–#422)
│   ├── _index.md
│   ├── sermon_348.md
│   ├── sermon_385-388.md
│   └── ... (sermon_422.md)
├── ...                          # volume-8/ through volume-62/ (sermon_<n>.md; includes A/B paired sermons in volume-25/ and volume-27/)
└── volume-63/                   # Metropolitan Tabernacle Pulpit (1917; 19 files, #3545–#3563)
    ├── _index.md
    ├── sermon_3545.md
    └── ... (sermon_3563.md)
```

## Original Sources

* **Primary Source Edition:** Charles H. Spurgeon, *The New Park Street Pulpit* (Vols. 1–6, London: Alabaster & Passmore / Passmore & Alabaster, 1855–1860) and *The Metropolitan Tabernacle Pulpit* (Vols. 7–63, London: Passmore & Alabaster, 1861–1909, with concluding volumes issued by Marshall Brothers, London, through 1917), 63 vols. (CCEL LCCN `BV42`).
* **Digital Facsimile / Upstream Corpus:**
  * Christian Classics Ethereal Library (CCEL), Volumes 01–63 (`https://ccel.org/ccel/spurgeon/sermonsNN/sermonsNN` where `NN` is `01`–`63`, e.g., [Volume 01](https://ccel.org/ccel/spurgeon/sermons01/sermons01) and [Volume 02](https://ccel.org/ccel/spurgeon/sermons02/sermons02)).
  * [Romans 4:5 — Spurgeon Sermon Chronological Index](https://www.romans45.org/spurgeon/index/cindex.htm).
* **Secondary Sources:** [Spurgeon Gems — Spurgeon's Sermons](https://www.spurgeongems.org/spurgeon-sermons/) (consulted as a backup reference).

## Editorial & Transcription Methodology

* **Digitization Method:** Compiled and formatted into Markdown from public-domain online transcriptions: base sermon texts are derived from CCEL (Vols. 01–63) and Romans 4:5, with Spurgeon Gems consulted as a backup reference.
* **Spelling & Punctuation:** Predominantly American English orthography carried over from the upstream digital texts (e.g., *Savior*, *honor*, *labor*, *favor*, *endeavor*, *color*, *behavior*), with some British spellings retained (e.g., *Saviour*, *honour*, *labour*, *offence*) alongside KJV archaic forms in quoted Scripture (*hath*, *saith*, *thou*, *ye*). Punctuation primarily uses straight ASCII quotation marks and hyphens, with occasional Unicode symbols (`£`, `æ`, `—`, `–`).
* **Pagination & Line Numbers:** Original print page numbers and line numbers are not retained; sermons are indexed by annual volume (`volume-1` through `volume-63`) and sequential sermon number (`1`–`3563`).
* **Omissions & Alterations:** The full sermon texts—together with appended Scripture expositions, prayers, hymns, or editorial notes where present in the original publications (`1,096` level-2 headings across the corpus)—are preserved without intentional abridgment. Formatting adds Hugo YAML front matter, standardized `# Sermon <n> | <Title>` headings, and Scripture/verse blockquotes.

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `meta`, `year`, `cascade`, `group`, and `author` on root and volume `_index.md` files).
* **Reference System:**
  * Volumes 1–6 (*New Park Street Pulpit*) use hyphenated filenames (`volume-<1-6>/sermon-<n>.md`), whereas Volumes 7–63 (*Metropolitan Tabernacle Pulpit*) use underscored filenames (`volume-<7-63>/sermon_<n>.md`). Twelve combined/multi-number sermons span consecutive numbers in a single file (e.g., `volume-1/sermon-7-8.md`, `volume-5/sermon-268-270.md`, `volume-7/sermon_385-388.md`, `volume-20/sermon_1162-3.md`). Twenty `A`/`B`-suffixed paired-sermon files appear in `volume-25/` (`sermon_1451A.md`–`sermon_1467B.md`, 18 files) and `volume-27/` (`sermon_1634A.md`–`sermon_1634B.md`, 2 files). Twenty-five numbers from the original `1`–`3563` sequence (`331, 332, 353, 383, 384, 389, 390, 414, 423–426, 454, 469, 470, 492, 631, 1548, 1876, 2002, 2019, 2123, 2137, 2883, 3032`) are not present as files.
  * Each sermon file opens with `# Sermon <n> | <Title>`, followed by the opening Scripture text and reference in a blockquote (present in `3,531` of `3,534` files; `volume-7/sermon_372.md`, `sermon_376.md`, and `sermon_380.md` omit an opening Scripture blockquote because they are Metropolitan Tabernacle opening-service meeting reports rather than text-based sermons).
  * Optional level-2 headings (`##`) mark structural divisions or appended service elements such as `## Exposition`, `## Exposition by C. H. Spurgeon: ...`, `## Hymn`, `## Prayer`, and `## Sermon`.
* **Annotations & Apparatus:**
  * `> ...` blockquotes frame opening Scripture texts (using two-space hard line breaks before the citation) as well as inset hymn stanzas and poetic quotations.
  * `[...]` square brackets appear sparingly (`7` files) for brief editorial clarifications and sermon cross-references carried over from the source text (e.g., `[The original title of this sermon was The Blood of the Testament.]`).
  * No Markdown footnotes (`[^1]`), raw HTML tags, HTML entities, inline page comments, or Markdown hyperlinks are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). Sermons of Charles H. Spurgeon (Digital Edition). GitHub.
https://github.com/lyteword/chspurgeon-sermons
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The underlying historical works (*The New Park Street Pulpit*, 1855–1860, and *The Metropolitan Tabernacle Pulpit*, 1861–1917, by Charles H. Spurgeon, d. 1892) are in the **Public Domain** worldwide (all volumes published prior to 1931 in the United States and author deceased more than 70 years ago under life+70 copyright terms).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
