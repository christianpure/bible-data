# How the apostles died: places, coordinates and earliest written accounts

This folder sets out what Christian Scripture, 1st- to 3rd-century church writers and much later traditions report about the death of the apostles—covering the Twelve (with Matthias) plus Paul, structured as 13 entries across 12 places outward from Jerusalem. It is the data behind [How Did the 12 Apostles Die?](https://christianpure.com/learn/disciples-fates-jesus-apostles-deaths/).

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `apostles.csv` | 13 | Each apostle (with Simon the Zealot and Jude paired under one western tradition), evidence tier, date bounds and summary. |
| `places.csv` | 12 | The 12 traditional places/regions from Jerusalem to Mylapore with coordinates and great-circle distances. |
| `places.geojson` | 12 features | Point features for the same 12 places. |

## Fields

`apostles.csv`:

<!-- fields: apostles -->
| Field | Type | What it holds |
| --- | --- | --- |
| `order` | integer (required) | Display order outward from Jerusalem, 1 to 13. |
| `id` | string (required) | Short identifier. |
| `name` | string (required) | Apostle or paired apostles (Simon the Zealot and Jude). |
| `evidence_tier` | string (required) | Earliest evidence level: "scripture" (New Testament), "early" (within two centuries) or "late" (centuries later). |
| `death_year_early` | integer | Early bound for year of death (AD), where historical sources date it. |
| `death_year_late` | integer | Late bound for year of death (AD), where historical sources date it. |
| `first_written_early` | integer | Early bound (AD) for the earliest surviving written mention of the death. Empty where no early date is assigned. |
| `first_written_late` | integer | Late bound (AD) for that earliest written account. |
| `first_written_label` | string (required) | Human-readable summary of when the account was first written. |
| `places` | string (required) | Traditional place(s) of death separated by "; ". |
| `place_certainties` | string (required) | Either "named" (established place in tradition) or "open" (disputed or conflicting regions). |
| `km_from_jerusalem` | integer (required) | Great-circle distance in kilometres from Jerusalem to the farthest named site. |
| `subtitle` | string (required) | Short label used in the interactive map. |
| `summary` | string (required) | Christian Pure synthesis of Scripture, Patristic witnesses and later traditions. |
<!-- /fields -->

`places.csv`:

<!-- fields: places -->
| Field | Type | What it holds |
| --- | --- | --- |
| `id` | string (required) | Short place identifier. |
| `name` | string (required) | Place or traditional region in English. |
| `lat` | number (required) | Latitude in decimal degrees. |
| `lon` | number (required) | Longitude in decimal degrees. |
| `km_from_jerusalem` | integer (required) | Distance from Jerusalem in kilometres. |
| `apostles` | string (required) | Apostles linked to this place separated by "; ". |
<!-- /fields -->

## How it was made

Each entry separates biblical evidence (`scripture`: Judas Iscariot in Matthew 27 / Acts 1, James son of Zebedee in Acts 12:2), early patristic or apocryphal witnesses (`early`, written within roughly two centuries: Clement of Rome c. AD 96, Heracleon c. AD 170, Irenaeus c. AD 180, Polycrates c. AD 190, the Acts of Andrew, Acts of Peter, Acts of Thomas), and late legendary lists or Latin Passions from the 4th to 7th centuries (`late`). Distances (`km_from_jerusalem`) measure great-circle distance from Jerusalem (`31.778, 35.235`).

## Known gaps

- **Simon the Zealot and Jude share one entry.** Following the western tradition of a shared Latin Passion in Persia, both appear on one row (`simon-jude`).
- **Regional coordinates are representative points.** Places such as `Greater Armenia`, `Persia`, `Ethiopia`, `Parthia` and `Colchis` represent broad regions rather than verified graves; `place_certainties = open` marks conflicting or unlocated traditions.
- **No external source URLs per row.** Historical citations (Clement, Irenaeus, Eusebius, Polycrates, Hippolytus-attributed lists and apocryphal Acts) are identified by writer and century inside `summary` and `first_written_label`.

## Sources and their licenses

- **New Testament passages** quoted in `summary` follow the King James Version (public domain).
- **Place coordinates** come from [Wikidata](https://www.wikidata.org/) (CC0).

## License and credit

Christian Pure's summaries, classifications and table structure are released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on them for any purpose, commercial or not. Name Christian Pure as the source, for example:

> How the apostles died dataset by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for a credit link to [https://christianpure.com/learn/disciples-fates-jesus-apostles-deaths/](https://christianpure.com/learn/disciples-fates-jesus-apostles-deaths/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "How the Apostles Died: Places, Coordinates and Earliest Written Accounts." Version 1.6.0, 9 December 2026. https://christianpure.com/learn/disciples-fates-jesus-apostles-deaths/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
