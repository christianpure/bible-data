# English Bible translations

This table describes 28 English Bibles, the oldest of them the Geneva Bible of 1560. For each it gives the year it came out and who made it, where it stands between word for word and paraphrase, the Hebrew and Greek texts it was translated from, the churches that use it, and where it can be read free. It also says how much of each Bible you may quote without asking its holder, with the credit line the holder asks for and a link to the holder's own page. It is the data behind [Which Bible?](https://christianpure.com/bible-translation-chart/)

The 28 are: AMP, ASV, BSB, CEB, CEV, CSB, Douay-Rheims, ESV, GNT, Geneva, KJV, LSB, The Message, NABRE, NASB 1995, NASB 2020, NCV, NET, NIV, NJPS, NKJV, NLT, NRSV, NRSVue, NWT, RSV, RSV Catholic Edition and WEB.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `bible-translations.csv` | 28 | One row per Bible. |

## Fields

<!-- fields: bible-translations -->
| Field | Type | What it holds |
| --- | --- | --- |
| `id` | string (required) | A short key for the Bible. |
| `abbreviation` | string (required) | Its usual abbreviation. |
| `name` | string (required) | Its full name. |
| `first_complete_bible` | integer (required) | The year the whole Bible first came out. |
| `current_text` | integer | The year of the text now in print, where it has been revised. |
| `made_by` | string (required) | Who made it, and who holds it now. |
| `place_1_word_for_word_to_7_paraphrase` | integer (required) | Where it stands between word for word (1) and paraphrase (7), our reading of its makers' stated method. |
| `place_name` | string (required) | The same place in words. |
| `method_in_makers_words` | string (required) | How its makers describe their method. |
| `old_testament_source` | string (required) | The text the Old Testament was translated from. |
| `new_testament_source` | string (required) | The text the New Testament was translated from. |
| `books` | string (required) | How many books it has, and whether editions with more books exist. |
| `churches_that_use_or_approve_it` | string (required) | Churches that have approved it or use it in worship, where we found one. |
| `free_to_read_online` | string (required) | "yes" where the whole text can be read online without paying. |
| `free_to_read_online_at` | string | Where. |
| `quote_without_asking` | string (required) | How much may be quoted without asking the holder, in a few words. |
| `quote_conditions` | string (required) | The holder's conditions, in our words. |
| `credit_line` | string | The credit line the holder asks for, copied word for word from its page. Empty where it prints none, or one notice for several Bibles. |
| `permissions_page` | string (required) | The holder's page that states the rule. |
| `permissions_read_on` | date (required) | The day we read that page. |
| `sources` | string (required) | The pages the row was written from, separated by " / ". |
<!-- /fields -->

## How it was made

Every quotation rule was read on the holder's own page on 16 November 2026, and the row links that page. The credit lines are copied from those pages word for word. The facts about each translation come from its preface or its publisher's pages, listed in `sources`.

The place from 1 to 7 is our reading of what the makers say about their method. No one measures this, and other charts place some Bibles a step to either side.

## Known gaps

- **Rules change.** Publishers revise their permissions pages. Read the holder's page before you rely on a rule; `permissions_read_on` says when we read it. This table is not legal advice.
- **The common "500 verses" does not hold for every Bible.** Some holders allow 1,000 verses, one counts words, several ask websites to request permission, and a few set no limit for use that is not for sale. The column `quote_conditions` gives each rule.
- **The King James rule was read from an archived copy.** Cambridge University Press's permissions page sits behind a check that automated readers do not pass, so the rule comes from the Internet Archive's copy of that page dated 10 September 2025, and the row links that copy.
- **Ten Bibles have no credit line.** Their holders print none, or one notice for several Bibles.
- **English only.** The page also has shorter charts of the main Bibles in ten other languages; they are not in this file.

## Sources and their licenses

The rules, credit lines and translation names belong to the Bibles' holders. This table reports them and links each one. It contains no Bible text.

## License and credit

This table is released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on it for any purpose, commercial or not. The license asks you to name Christian Pure as the source, and a plain-text credit is enough, for example:

> Bible translation chart by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for a credit link to [https://christianpure.com/bible-translation-chart/](https://christianpure.com/bible-translation-chart/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "English Bible Translations: Method, Source Texts and How Much You May Quote." Version 1.5.0, 3 December 2026. https://christianpure.com/bible-translation-chart/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
