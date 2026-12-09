# Searches for Noah's ark: 52 historical reports and mapped sites

This folder contains the curated table behind [Searches for Noah's Ark: A Sourced Table](https://christianpure.com/noahs-ark-searches-table/) alongside the geographic coordinates used by the companion map. It records 52 historical reports, expeditions and ongoing tests from Genesis 8:4 and Josephus through 2026–2027, paired with outcomes, status (`reported` or `open`) and 77 cited source addresses.

Brief third-party quotations inside `claim` and `outcome` belong to their respective publishers and remain under their terms. Christian Pure's table structure, historical summaries, outcome classifications and site coordinate table are released under CC BY 4.0.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `noahs-ark-searches.csv` | 52 | One row per report, expedition or laboratory test, ordered by `sort_order`. |
| `noahs-ark-sites.csv` | 11 | Seven mapped points (peaks, towns and the Durupinar site) plus four approximate region centers. |
| `noahs-ark-sites.geojson` | 11 features | The same 11 mapped sites and region centers as GeoJSON `Point` features. |

## Fields

`noahs-ark-searches.csv`:

<!-- fields: noahs-ark-searches -->
| Field | Type | What it holds |
| --- | --- | --- |
| `when` | string (required) | Date or era of the report or expedition. |
| `sort_order` | number (required) | Numeric sort key from -9999 (Genesis) to 2027.3. |
| `where` | string (required) | Reported place or region. |
| `who` | string (required) | Searcher, expedition or ancient author. |
| `claim` | string (required) | Summary of what was reported or claimed, with short attributed quotations. |
| `outcome` | string (required) | Follow-up investigation, dating result or scholarly consensus. |
| `status` | string (required) | Whether outcomes are reported ("reported") or still pending ("open"). |
| `sources` | string (required) | Named sources separated by " / ". |
| `source_addresses` | string (required) | Source URLs separated by " / ". |
| `updated` | date (required) | ISO date YYYY-MM-DD when the row was checked. |
<!-- /fields -->

`noahs-ark-sites.csv`:

<!-- fields: noahs-ark-sites -->
| Field | Type | What it holds |
| --- | --- | --- |
| `id` | string (required) | Short site identifier. |
| `name` | string (required) | Display name of the site or region. |
| `kind` | string (required) | Feature category: peak, site, town or approximate_region. |
| `geometry_type` | string (required) | Either "point" (exact coordinates) or "circle_center" (approximate area center). |
| `lat` | number (required) | Latitude in decimal degrees (WGS84). |
| `lon` | number (required) | Longitude in decimal degrees (WGS84). |
| `radius_km` | number | Approximate radius in kilometres where geometry_type is circle_center. |
| `note` | string | Elevation, modern name or reason why only an approximate ring is drawn. |
| `coordinate_source` | string (required) | Origin of the coordinates. |
<!-- /fields -->

## How it was made

Each entry in `noahs-ark-searches.csv` was compiled from historical translations, peer-reviewed studies, news coverage and creation-research statements, then checked against saved copies as of 9 November 2026. Entries that represent announcements still awaiting laboratory or radar publication (such as radiocarbon tests and final excavation reports expected in late 2026 and 2027) carry `status = open` and decimal `sort_order` keys so they sort cleanly after completed studies.

In this release, three empty parenthetical placeholders (` ()`) at the end of ancient source citations lacking a publication year were removed cleanly without altering source titles or links, and `updated` dates were formatted as ISO `YYYY-MM-DD`.

## Known gaps

- **Brief quotations stay under their publishers' terms.** Short quoted phrases in `claim` and `outcome` (for example from Josephus translations, Sefaria, the USCCB New American Bible notes, Answers in Genesis or news agencies) are not Christian Pure's to license under CC BY 4.0.
- **Turkish-language news reports are summarized in English.** Original news articles remain under their publishers' copyright.
- **Approximate search areas.** Four rows in `noahs-ark-sites.csv` (`armenia-josephus`, `ararat-foot`, `anomaly`, `ararat-high`) describe regions or elevations without measured survey coordinates, so their coordinates give the center and approximate radius used on the map rather than an exact find spot.
- **Pending 2026–2027 tests.** Three rows marked `open` summarize announced projects whose laboratory or radar reports had not yet been published as of 9 November 2026.

## Sources and their licenses

Every row in `noahs-ark-searches.csv` names its sources in `sources` and links them in `source_addresses`. Coordinates for the seven named peaks, towns and sites in `noahs-ark-sites.csv` come from [Wikidata](https://www.wikidata.org/) (CC0).

## License and credit

Christian Pure's table compilation, summaries and mapped site dataset are released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on them for any purpose, commercial or not, respecting the separate rights of brief attributed quotations. Name Christian Pure as the source, for example:

> Searches for Noah's ark table by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for a credit link to [https://christianpure.com/noahs-ark-searches-table/](https://christianpure.com/noahs-ark-searches-table/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "Searches for Noah's Ark: A Sourced Table." Version 1.6.0, 9 December 2026. https://christianpure.com/noahs-ark-searches-table/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
