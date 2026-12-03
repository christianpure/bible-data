# Hymns newly free to print

This is a list of 20 hymns and carols first published from 1928 to 1931, with the day each became or becomes free to print in the United States. Twelve of them, first published in 1931, become free on 1 January 2027, among them Morning Has Broken and Lord of All Hopefulness. For each hymn the table names who wrote the words and the music, where it was first printed, when the words become free in Britain and the European Union, and what stays protected after that day. It is the data behind [Hymns Newly Free to Print](https://christianpure.com/public-domain-hymns/).

The table holds titles and first lines only, no hymn texts, because some hymns that are free in the United States are still protected elsewhere.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `public-domain-hymns.csv` | 20 | One row per hymn: 12 free from 2027, 1 from 2026, 2 from 2025 and 5 from 2024. |

## Fields

<!-- fields: public-domain-hymns -->
| Field | Type | What it holds |
| --- | --- | --- |
| `free_in_us_from` | date (required) | The day the hymn as first published became, or becomes, free to print in the United States: 1 January of the 96th year after it was published. |
| `first_published` | integer (required) | The year it was first published. |
| `title` | string (required) | The hymn's title. |
| `first_line` | string | Its first line. Empty for two hymns. |
| `language` | string (required) | Language of the words, as an ISO 639-1 code. |
| `words_by` | string (required) | Who wrote the words, with years of birth and death where known. |
| `tune` | string | The name of the tune, where it has one. |
| `music_by` | string | Who wrote or arranged the music. |
| `first_printed_in` | string (required) | The book or sheet it was first printed in, or its copyright registration. |
| `place` | string | Where that was published. |
| `number` | integer | Its number in that book. |
| `us_words_free` | string (required) | The year the words became or become free in the United States, or "already free". |
| `us_tune_free` | string (required) | The same for the tune as printed there. |
| `uk_eu_words_free` | string (required) | The year the words became or become free in Britain and the European Union (70 years after the writer's death), "already free", or "not known" where the writer's year of death is not known. |
| `still_protected` | string (required) | What stays protected after that day: later versions, arrangements, and rights outside the United States. |
| `evidence` | string (required) | Scans of the first printing and other proof, as addresses separated by "; ". |
| `checked` | date (required) | The day the row was last checked. |
<!-- /fields -->

## How it was made

In the United States a work published from 1928 to 1931 is protected for 95 years, to the end of that year, so it becomes free on 1 January of the 96th year. Each hymn's year rests on its first printing, and `evidence` links a scan of that printing or other proof. In Britain and the European Union protection lasts 70 years after the writer's death, which is why the two dates differ.

The list keeps only hymns that a current hymnal still carries and whose first publication we could prove. Guesses were left off.

## Known gaps

- **Only the first printing becomes free.** Later wordings, harmonies, arrangements and recordings have their own protection. The column `still_protected` says what to watch for with each hymn.
- **United States law only.** The first date holds in the United States. The table gives the year for the words in Britain and the European Union; other countries have other terms.
- **One writer's year of death is not known,** so that hymn's British and European year is "not known".
- **Two hymns have no first line** in the table.
- **Not legal advice.** Check the evidence before you print.
- **A short list.** It is 20 hymns, not every hymn published in those years. The page adds the next year's hymns each December, and this folder will follow.

## Sources and their licenses

The scans in `evidence` are held by the Internet Archive and other libraries. The hymns' words and music belong to their writers' heirs or publishers where they are still protected; this table reports dates and does not reproduce them.

## License and credit

This table is released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on it for any purpose, commercial or not. The license asks you to name Christian Pure as the source, and a plain-text credit is enough, for example:

> Public-domain hymn list by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for a credit link to [https://christianpure.com/public-domain-hymns/](https://christianpure.com/public-domain-hymns/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "Hymns Newly Free to Print in the United States, 2024 to 2027." Version 1.5.0, 3 December 2026. https://christianpure.com/public-domain-hymns/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
