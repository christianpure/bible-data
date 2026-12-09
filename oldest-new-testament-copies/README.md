# Oldest surviving copies of every New Testament book

This folder contains the manuscript timeline dataset behind [Does the Original Bible Still Exist?](https://christianpure.com/learn/original-bible-existence/): all 27 books of the New Testament matched to their oldest surviving Greek witness and the earliest witness preserving at least half of each book, together with repository details and published alternate datings for the 19 featured manuscripts.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `books.csv` | 27 | Canonical order, verse totals, pre-AD 300 witness counts, oldest surviving witness and earliest majority witness (>=50%) per book. |
| `manuscripts.csv` | 19 | Metadata for the 19 featured manuscripts: Gregory-Aland identifiers, INTF NTVMR docIDs, holding institutions, catalog links and published dating discussions. |

## Fields

`books.csv`:

<!-- fields: books -->
| Field | Type | What it holds |
| --- | --- | --- |
| `order` | integer (required) | Canonical New Testament order, 1 to 27. |
| `book` | string (required) | English book name. |
| `book_group` | string (required) | Section: Gospels, Acts, Paul's letters, Other letters or Revelation. |
| `chapters` | integer (required) | Chapter count (KJV numbering). |
| `total_verses` | integer (required) | Total verses (KJV numbering). |
| `witnesses_before_ad300` | integer (required) | Count of INTF Liste witnesses dated with an early bound before AD 300. |
| `oldest_ms` | string (required) | Gregory-Aland identifier of the earliest surviving copy shown (P52 alongside P90 noted for John). |
| `oldest_doc_id` | string (required) | INTF NTVMR document ID. |
| `oldest_intf_date` | string (required) | INTF Liste date notation. |
| `oldest_early_year` | integer (required) | INTF early bound (AD). |
| `oldest_late_year` | integer (required) | INTF late bound (AD). |
| `oldest_verses_held` | integer (required) | Indexed verses of this book preserved in oldest_ms. |
| `oldest_book_share` | number (required) | Share of the book preserved in oldest_ms (0 to 1). |
| `oldest_refs` | string (required) | Verse ranges preserved in oldest_ms. |
| `majority_ms` | string (required) | Earliest witness holding at least half of the book (same as oldest_ms where oldest_holds_majority is yes). |
| `majority_doc_id` | string (required) | INTF NTVMR document ID for majority_ms. |
| `majority_intf_date` | string (required) | INTF Liste date notation for majority_ms. |
| `majority_early_year` | integer (required) | INTF early bound (AD) for majority_ms. |
| `majority_late_year` | integer (required) | INTF late bound (AD) for majority_ms. |
| `majority_verses_held` | integer (required) | Indexed verses of this book preserved in majority_ms. |
| `majority_book_share` | number (required) | Share of the book preserved in majority_ms (0.5 to 1). |
| `majority_refs` | string (required) | Verse ranges preserved in majority_ms. |
| `oldest_holds_majority` | string (required) | "yes" if the oldest copy already preserves at least half the book; otherwise "no". |
<!-- /fields -->

`manuscripts.csv`:

<!-- fields: manuscripts -->
| Field | Type | What it holds |
| --- | --- | --- |
| `manuscript` | string (required) | Gregory-Aland number (e.g. P52, 01, 03). |
| `aka` | string (required) | Common scholarly or collection name. |
| `material` | string (required) | Physical form and material. |
| `doc_id` | string (required) | INTF NTVMR document identifier. |
| `intf_url` | string (required) | Direct INTF NTVMR workspace link. |
| `intf_date` | string (required) | INTF Liste date code. |
| `early_year` | integer (required) | INTF early bound (AD). |
| `late_year` | integer (required) | INTF late bound (AD). |
| `repositories` | string (required) | Holding institutions separated by "; ". |
| `cities` | string (required) | Cities where leaves are kept separated by "; ". |
| `shelf_marks` | string (required) | Catalog shelf marks separated by "; ". |
| `library_page` | string | Library catalog or viewer page where published. |
| `alternate_dates` | string | Published alternative scholarly datings separated by "; ". |
| `alternate_date_urls` | string | Reference URLs for alternate datings separated by "; ". |
| `description` | string (required) | Plain-English summary of the manuscript. |
<!-- /fields -->

## How it was made

Witness identifiers, document IDs, holding shelf marks, date codes and per-verse coverage come from the Institut für neutestamentliche Textforschung (INTF) New Testament Virtual Manuscript Room (*Kurzgefasste Liste*, snapshot 6 November 2026). For each New Testament book, `oldest_ms` selects the witness with the earliest INTF start year, breaking ties by earliest end year and then highest verse count (except John, where P52 is featured as the traditional earliest fragment alongside contemporary 2nd-century witness P90). `majority_ms` selects the earliest witness preserving at least half of the book's KJV-numbered verses; where the oldest surviving copy already holds half or more (for instance `P46` in Romans and `01` in 2 Timothy), `oldest_holds_majority` is `yes` and both columns name that manuscript.

Published alternate paleographic datings in `manuscripts.csv` synthesize Pasquale Orsini and Willy Clarysse (2012), Philip Comfort and David Barrett (2001), Brent Nongbri (2005–2020) and library catalogue statements saved on 6 November 2026.

## Known gaps

- **John has two 2nd-century witnesses.** INTF places both P52 and P90 in the 2nd century; `books.csv` records P52 as `oldest_ms` to match the featured interactive display, while P90 is not listed as a separate row in `manuscripts.csv` (`witnesses_before_ad300 = 19` for John counts both plus 3rd-century witnesses).
- **Verse totals follow KJV chapter and verse divisions.** Critical Greek editions omit a small number of contested verses (such as Matthew 17:21 or John 7:53–8:11); INTF verse coverage percentages reflect KJV verse counts (`total_verses = 7,957` across 27 books).
- **No manuscript photographs included.** Many holding libraries restrict commercial reuse of their digital manuscript scans; this dataset contains structured metadata and catalog URLs only, with zero image files.
- **Catalogue and library URLs.** `P129`, `P30`, `P32` and `P98` have empty `library_page` entries where holding institutions publish no open online item record. The archived blog post citing Young Kyu Kim (1988) on `P46` returned HTTP 404 when checked on 9 December 2026, so its URL is omitted from `alternate_date_urls`.

## Sources and their licenses

- **INTF New Testament Virtual Manuscript Room / Kurzgefasste Liste**, [ntvmr.uni-muenster.de](https://ntvmr.uni-muenster.de/): data and user contributions licensed under Creative Commons Attribution (CC BY).
- **Orsini & Clarysse (2012)**, *Early New Testament Manuscripts and Their Dates: A Critique of Theological Palaeography*, *Ephemerides Theologicae Lovanienses* 88/4, [KU Leuven LIRIAS](https://lirias.kuleuven.be/retrieve/218526).
- Library catalogue records cited in `library_page` (British Library, Vatican Library, Chester Beatty, University of Michigan, Universität zu Köln, Spurlock Museum, Bodmer Lab, Harvard Houghton Library, Oxford SDS) remain with their respective institutions.

## License and credit

Christian Pure's compilation and cross-witness synthesis are released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on them for any purpose, commercial or not. Please credit both INTF and Christian Pure, for example:

> New Testament manuscript timeline compiled by Christian Pure (CC BY 4.0) from INTF NTVMR Liste data (CC BY).

If you use this, we'd be grateful for a credit link to [https://christianpure.com/learn/original-bible-existence/](https://christianpure.com/learn/original-bible-existence/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "Oldest Surviving Copies of Every New Testament Book." Version 1.6.0, 9 December 2026. https://christianpure.com/learn/original-bible-existence/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
