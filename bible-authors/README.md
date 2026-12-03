# Who wrote each book of the Bible, and when

For each of the 73 books of the Catholic Bible, this table sets two answers side by side: who Jewish and Christian tradition says wrote the book and when, and who most scholars now say wrote it and when. It adds a sentence or two on why the two differ, and the sources for both. 66 of the books are also in Protestant Bibles, and a column gives their order there. It is the data behind [Who Wrote the Bible, and When?](https://christianpure.com/learn/bible-authors/)

Dates are given twice: in words, as the sources give them ("Edited in the 6th or 5th century BC"), and as a first and last year, so the books can be sorted and charted. Negative years are BC.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `bible-authors.csv` | 73 | One row per book. |

## Fields

<!-- fields: bible-authors -->
| Field | Type | What it holds |
| --- | --- | --- |
| `catholic_order` | integer (required) | Place of the book in Catholic Bibles, 1 to 73. |
| `protestant_order` | integer | Place of the book in Protestant Bibles, 1 to 66. Empty for the seven books Protestant Bibles leave out. |
| `book` | string (required) | Name of the book in English. |
| `testament` | string (required) | Old Testament or New Testament. |
| `section` | string (required) | The part of the Bible the book belongs to, as our page groups it. |
| `tradition_author` | string (required) | Who Jewish and Christian tradition says wrote it. |
| `tradition_date` | string (required) | When tradition says it was written, in words. |
| `tradition_from_year` | integer | First year of that date. Negative years are BC. Empty where tradition gives no date. |
| `tradition_to_year` | integer | Last year of that date. |
| `tradition_sources` | string (required) | The sources for the traditional view, each as a title and its address in angle brackets, separated by " / ". |
| `scholars_author` | string (required) | Who most scholars now say wrote it. |
| `scholars_date` | string (required) | When scholars say it was written, in words. |
| `scholars_from_year` | integer | First year of that date. Negative years are BC. Empty where scholars give no date. |
| `scholars_to_year` | integer | Last year of that date. Empty where scholars give one year or none. |
| `scholars_sources` | string (required) | The sources for the scholars' view, written the same way. |
| `why_they_differ` | string (required) | One or two sentences on why the two views differ, or where they agree. |
| `checked` | date (required) | The day the row was last checked against its sources. |
<!-- /fields -->

## How it was made

Each row was written from saved copies of its sources, then checked against them by a second reader, and every quoted phrase was found in its source by a script. The traditional view comes mainly from the Babylonian Talmud (Bava Batra 14b to 15a), the Catholic Encyclopedia of 1907 to 1912 and early Christian writers such as Eusebius and Irenaeus. The scholars' view comes mainly from the introductions to each book in the New American Bible, Revised Edition.

## Known gaps

- **The scholars' view leans on one source.** The New American Bible's introductions speak for mainstream Catholic scholarship. On most books other scholars agree with them, but conservative Protestant scholars date several books earlier, and the table does not give that view a column of its own.
- **Four introductions are borrowed.** The New American Bible, Revised Edition has no introduction of its own for 2 Samuel, 2 Kings or 2 Chronicles, so those rows use the first book's. The rows for 2 Thessalonians, 2 Maccabees and the Pentateuch use the 1970 New American Bible.
- **The years are our reading of the words.** Where a source says "the 6th century BC", the table gives -599 to -500. Some cells are empty: tradition gives no first year for five books, and scholars give none for three.
- **The quoted phrases belong to their publishers.** The column `why_they_differ` quotes a few words from the introductions. They are short quotations, not part of what the license below covers.

## Sources and their licenses

The sources are named and linked in each row. They belong to their publishers, and their own terms apply if you copy from them: the New American Bible to the Confraternity of Christian Doctrine, the William Davidson Talmud is published by Sefaria under its own license. The Catholic Encyclopedia is in the public domain.

## License and credit

This table is released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on it for any purpose, commercial or not. The license asks you to name Christian Pure as the source, and a plain-text credit is enough, for example:

> Bible authorship table by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for a credit link to [https://christianpure.com/learn/bible-authors/](https://christianpure.com/learn/bible-authors/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "Who Wrote Each Book of the Bible, and When: Tradition and Scholars Side by Side." Version 1.5.0, 3 December 2026. https://christianpure.com/learn/bible-authors/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
