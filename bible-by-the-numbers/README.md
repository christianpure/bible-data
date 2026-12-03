# The Bible by the numbers

This folder counts the Bible book by book: chapters, verses and words. The 66 books that every church keeps are counted in two English Bibles, the King James Version and the Berean Standard Bible, and in the original Hebrew, Aramaic and Greek. The books that Catholic and Orthodox Bibles add are counted in the World English Bible, the one free English Bible that prints them. Each row also says which churches keep the book and how many minutes it takes to read. It is the data behind [Bible by the Numbers](https://christianpure.com/bible-by-the-numbers/).

The 66 books have 1,189 chapters and 31,102 verses. They run to 790,676 words in the King James Version, 726,718 in the Berean Standard Bible and 443,248 in the original languages, 4,828 of them Aramaic.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `books.csv` | 86 | One row per book: the 66 books in the order of Protestant Bibles, then 20 rows for what Catholic and Orthodox Bibles add. |
| `totals.csv` | 5 | The totals for the 66 books and for the Catholic (73 books), Greek Orthodox (76), Russian Orthodox (77) and Ethiopian Orthodox (81) Bibles. |

## Fields

`books.csv`:

<!-- fields: books -->
| Field | Type | What it holds |
| --- | --- | --- |
| `order` | integer (required) | Place in the table: 1 to 66 in the order of Protestant Bibles, then 67 to 86, the books only some churches keep. |
| `book` | string (required) | Name of the book in English. |
| `testament` | string (required) | "Old" or "New" for the 66 books every church keeps; "Old (some churches)" for the others. |
| `chapters` | integer | Chapters. For books 67 to 86, as the World English Bible divides them; empty where it does not print the book. |
| `verses` | integer | Verses, counted the same way. |
| `words_kjv` | integer | Words in the King James Version (1769 Oxford text), psalm titles included. Books 1 to 66 only. |
| `words_bsb` | integer | Words in the Berean Standard Bible. Books 1 to 66 only. |
| `words_original` | integer | Words in the original language: the Westminster Leningrad Codex for the Old Testament, the SBL Greek New Testament for the New. Books 1 to 66 only. |
| `original_language` | string | The language the book was written in. Books 1 to 66 only. |
| `aramaic_words` | integer | How many of the original words are Aramaic. Books 1 to 66 only. |
| `words_web` | integer | Words in the World English Bible, the one free English Bible that prints the books Catholic and Orthodox Bibles add. Empty where it does not print the book. |
| `kept_by` | string (required) | The churches whose Bible has the book: "All churches", or a list separated by "; ". |
| `minutes_to_read` | integer | Minutes to read the book silently at 238 words a minute: the Berean Standard Bible's words for books 1 to 66, the World English Bible's for the others. |
<!-- /fields -->

`totals.csv`:

<!-- fields: totals -->
| Field | Type | What it holds |
| --- | --- | --- |
| `bible` | string (required) | Which Bible the row adds up: the 66 books every church keeps, or one church's whole Bible. |
| `books` | integer (required) | How many books that Bible has. |
| `chapters` | integer | Chapters in all. Empty for the Ethiopian Orthodox Bible, four of whose books the World English Bible does not print. |
| `verses` | integer | Verses in all. |
| `words_kjv` | integer | Words in the King James Version. The 66 books only. |
| `words_bsb` | integer | Words in the Berean Standard Bible. The 66 books only. |
| `words_original` | integer | Words in Hebrew, Aramaic and Greek. The 66 books only. |
| `aramaic_words` | integer | How many of those are Aramaic. The 66 books only. |
| `words_web` | integer | Words in the World English Bible. |
| `minutes_to_read` | integer | Minutes to read it silently at 238 words a minute. |
<!-- /fields -->

## How it was made

One script counted every Bible by one rule. A word is a run of letters, marks and digits. An apostrophe or hyphen between letters joins a word (father's, Beth-el), and so does a comma or point between digits (72,000). Everything else separates words, dashes included. Psalm titles count; book titles, headings, footnotes and the notes the King James prints after Paul's letters do not. In Hebrew, a prefix such as "and" or "the" stays with its word, and only the written text is counted, not the readings in the margin.

Reading time is the word count divided by 238 words a minute, the average for silent reading of English found by Brysbaert (2019), rounded to the minute.

The build stops unless the 66 rows add up to a fresh count of each whole Bible, and the release checks the same sums again.

## Known gaps

- **The King James total is higher than the figure often quoted.** Many pages give 783,137 words and name no edition or rule. Ours, 790,676, is 789,642 words of verse text and 1,034 words of psalm titles in the 1769 Oxford text.
- **Rows 67 to 86 are not 20 separate books.** Esther (Greek) and Daniel (Greek) are the longer forms of two books already in rows 1 to 66, and the World English Bible prints the Letter of Jeremiah as the last chapter of Baruch, so that row has no counts of its own.
- **Four Ethiopian books have no counts.** The World English Bible does not print Enoch, Jubilees, 1 Meqabyan or 4 Baruch, so their rows and the Ethiopian total hold names only.
- **The church totals are not the 66-book row plus the added rows.** They are counted in the World English Bible, which divides a few verses differently from the King James.
- **Other editions give other counts.** A different Hebrew or Greek edition, or another printing of the King James, will differ by a few words.

## Sources and their licenses

- **King James Version**, 1769 Oxford text, from eBible.org: public domain (Crown rights in the United Kingdom).
- **Berean Standard Bible**, [berean.bible](https://berean.bible/): public domain.
- **World English Bible**, from eBible.org: public domain.
- **Westminster Leningrad Codex 4.20**, [Open Scriptures Hebrew Bible](https://github.com/openscriptures/morphhb): text public domain, word division CC BY 4.0.
- **SBL Greek New Testament 1.2**, [Society of Biblical Literature and Logos Bible Software](https://github.com/LogosBible/SBLGNT): CC BY 4.0.
- Brysbaert, M. (2019), "How many words do we read per minute?", *Journal of Memory and Language* 109, 104047.

No Bible text is included, only counts.

## License and credit

This table is released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on it for any purpose, commercial or not. The license asks you to name Christian Pure as the source, and a plain-text credit is enough, for example:

> Bible counts by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for a credit link to [https://christianpure.com/bible-by-the-numbers/](https://christianpure.com/bible-by-the-numbers/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "The Bible by the Numbers: Chapters, Verses and Words in Every Book." Version 1.5.0, 3 December 2026. https://christianpure.com/bible-by-the-numbers/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
