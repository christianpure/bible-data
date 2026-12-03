# Is that in the Bible? 100 sayings checked

This table takes 100 sayings and words that people take to be from the Bible and says whether each one is. 31 are not in the Bible, such as "God helps those who help themselves". 23 are not there in those words but are close to a verse, such as "money is the root of all evil", where 1 Timothy 6:10 speaks of the love of money. 46 are in the Bible. Each row gives the answer in a sentence or two, the verses that have the saying or come closest, how many verses of two English Bibles have it word for word, and where the wording comes from. It is the data behind [Is That in the Bible?](https://christianpure.com/is-that-in-the-bible/)

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `bible-sayings.csv` | 100 | One row per saying. |

## Fields

<!-- fields: bible-sayings -->
| Field | Type | What it holds |
| --- | --- | --- |
| `id` | string (required) | A short key for the saying. |
| `saying` | string (required) | The saying or word as people quote it. |
| `verdict_kind` | string (required) | "not": not in the Bible. "close": not in these words, but close to a verse. "word": in the Bible. |
| `verdict` | string (required) | The answer in a sentence or two, as the page gives it. |
| `closest_verses` | string | The verse or verses that have the saying or come closest, separated by "; ". |
| `kjv_count` | integer (required) | How many verses of the King James Version have the saying word for word. |
| `bsb_count` | integer (required) | How many verses of the Berean Standard Bible have it word for word. |
| `origin` | string (required) | Where the wording comes from. |
| `origin_url` | string (required) | The page the origin was read on. |
| `checked` | string (required) | How and when the row was checked. |
<!-- /fields -->

## How it was made

A script searched the King James Version and the Berean Standard Bible for each saying as whole words, ignoring capitals and punctuation inside a word, and counted the verses that have it. The two counts differ because the two Bibles word the same verse differently: "fear not" is in the King James and not in the Berean Standard Bible, which says "do not be afraid".

The origin of each saying was read on the page named in `origin_url`, on 16 November 2026, and the verdict was written from that and from the verses.

## Known gaps

- **Two Bibles only.** A saying counted 0 here may be worded that way in another translation.
- **Origins come mostly from Wikipedia and Wiktionary.** They are a fair first source for where a phrase comes from, not the last word.
- **Books outside the 66.** Where a verdict names a book such as 2 Maccabees, which neither Bible prints, the verse is listed without a count.
- **A short list.** These are 100 well-known sayings. The page itself searches any word or phrase.

## Sources and their licenses

- **King James Version**, 1769 Oxford text, from eBible.org: public domain (Crown rights in the United Kingdom).
- **Berean Standard Bible**, [berean.bible](https://berean.bible/): public domain.

The verdicts quote a few words of those two Bibles. The pages in `origin_url` belong to their publishers.

## License and credit

This table is released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on it for any purpose, commercial or not. The license asks you to name Christian Pure as the source, and a plain-text credit is enough, for example:

> "Is that in the Bible?" sayings by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for a credit link to [https://christianpure.com/is-that-in-the-bible/](https://christianpure.com/is-that-in-the-bible/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "Is That in the Bible? 100 Sayings Checked against the Bible." Version 1.5.0, 3 December 2026. https://christianpure.com/is-that-in-the-bible/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
