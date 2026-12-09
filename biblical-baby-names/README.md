# Biblical baby names: meanings, origins and paired verses

This folder holds the name data behind [Biblical Baby Names](https://christianpure.com/biblical-baby-names/): 142 baby names with concise meanings, linguistic origins, whether each appears in the Bible directly or through a related root or form, a paired Bible verse in the Berean Standard Bible (public domain), etymological source citations, and links to Christian Pure's full essays.

Of the 142 names, 122 also carry `sex` (`Boy`, `Girl` or `Unisex`), `testament` (`Old`, `New` or `Both`) and `themes` from the tool's faceted filter.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `biblical-baby-names.csv` | 142 | One row per name entry in alphabetical order by `slug`. |
| `biblical-baby-names.json` | 142 objects | The same records as structured JSON, with `themes` as arrays. |

## Fields

`biblical-baby-names.csv`:

<!-- fields: biblical-baby-names -->
| Field | Type | What it holds |
| --- | --- | --- |
| `name` | string (required) | Baby name in English. |
| `slug` | string (required) | Lowercase web key for the name. |
| `sex` | string | Traditional usage in the tool's filter (Boy, Girl or Unisex). Empty for 20 additional names not in the facet filter. |
| `in_bible` | string (required) | Whether the name appears directly ("yes"), as a variant/root ("form") or does not appear in the Bible ("no"). |
| `testament` | string | Old, New or Both for faceted names linked to Scripture; empty otherwise. |
| `themes` | string | Facet themes separated by "; ". Empty for the 20 additional names. |
| `meaning` | string (required) | Short gloss of the name's meaning. |
| `origin` | string (required) | Linguistic origin and root. |
| `scripture_note` | string (required) | How the name relates to people, concepts or words in Scripture. |
| `verse_ref` | string (required) | Paired Bible verse reference. |
| `verse_text` | string (required) | Paired Bible verse in the Berean Standard Bible (public domain). |
| `source_name` | string (required) | Etymological reference cited. |
| `source_url` | string (required) | Address of that etymological reference. |
| `article_url` | string (required) | Canonical English Christian Pure article for the name. |
<!-- /fields -->

## How it was made

Each entry combines Christian Pure's name cards with the facet index used by [https://christianpure.com/biblical-baby-names/](https://christianpure.com/biblical-baby-names/). Every paired verse quotes the Berean Standard Bible, which is dedicated to the public domain. Each `article_url` resolves directly to a live published English essay on `christianpure.com` (four variant slugs that redirect on the site point straight to their canonical pages here).

## Known gaps

- **Curated selection, not every name in Scripture.** The table covers the 142 featured name guides in the interactive finder rather than an exhaustive concordance of every biblical proper noun.
- **20 names lack facet filters.** Twenty modern and related names (for example `aden`, `adrian`, `alice`, `liam`, `markus`, `savannah`) are present in the name cards without `sex`, `testament` or `themes` entries in the facet index, so those three columns stay blank on their rows.
- **Single paired verse.** Where a name connects broadly across Scripture, `verse_ref` and `verse_text` record the single verse paired on that name's card rather than every occurrence.

## Sources and their licenses

- **Berean Standard Bible**, [berean.bible](https://berean.bible/): public domain (CC0).
- **Behind the Name**, [behindthename.com](https://www.behindthename.com/): cited and linked per row for linguistic roots and meanings (short 1–4 word glosses).
- **Bible Hub**, [biblehub.com](https://biblehub.com/): cited and linked via Strong's Concordance lexical entries.

## License and credit

Christian Pure's compilation, Scripture notes and structured facets are released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on them for any purpose, commercial or not. Name Christian Pure as the source, for example:

> Biblical baby names dataset by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for a credit link to [https://christianpure.com/biblical-baby-names/](https://christianpure.com/biblical-baby-names/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "Biblical Baby Names: Meanings, Origins and Paired Verses." Version 1.6.0, 9 December 2026. https://christianpure.com/biblical-baby-names/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
