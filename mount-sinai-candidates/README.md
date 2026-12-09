# Proposed locations of biblical Mount Sinai: coordinates, heights and arguments

This folder contains the nine candidate peaks featured in [Where Is Mount Sinai?](https://christianpure.com/learn/where-is-mount-sinai/): their coordinates across Egypt's Sinai Peninsula, Israel's Negev, southern Jordan and northwestern Saudi Arabia, published elevations, key proposers from the 4th century to the 21st, main arguments and primary objections.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `mount-sinai-candidates.csv` | 9 | One row per candidate peak featured as a primary proposal in the 3D map. |
| `mount-sinai-candidates.geojson` | 9 features | GeoJSON `Point` features for the nine candidate summits. |

## Fields

`mount-sinai-candidates.csv`:

<!-- fields: mount-sinai-candidates -->
| Field | Type | What it holds |
| --- | --- | --- |
| `id` | string (required) | Short candidate identifier. |
| `name` | string (required) | Primary peak name shown on the 3D map. |
| `other_names` | string | Alternative spellings and traditional names separated by "; ". |
| `region` | string (required) | Geographic region and country. |
| `lat` | number (required) | Latitude in decimal degrees. |
| `lon` | number (required) | Longitude in decimal degrees. |
| `published_height_m` | integer | Published elevation in metres above sea level where reported in standard sources. |
| `first_proposed_label` | string (required) | Century or year the site was first proposed. |
| `first_proposed_year` | integer (required) | Numeric year (AD); century expressions use the first year of that century (500 for '6th c.'). |
| `proposers` | string (required) | Key proponents and years separated by "; ". |
| `coordinate_source` | string (required) | Open coordinate license/source (Wikidata CC0 or GeoNames CC BY 4.0). |
| `evidence_summary` | string (required) | Arguments and observations put forward for the mountain. |
| `objections_summary` | string (required) | Main historical, geographical or archaeological objections. |
<!-- /fields -->

## How it was made

Coordinates come from [Wikidata](https://www.wikidata.org/) (CC0) and [GeoNames](https://www.geonames.org/) (CC BY 4.0), matching the marker coordinates used in the live 3D terrain viewer. Supporting arguments and objections synthesize Christian Pure's reading of historical travelogues, archaeological publications and regional surveys without reproducing modern encyclopedia text. Where sources report only a century for the earliest proposal (`Cosmas, 6th c.` for Jebel Serbal), `first_proposed_year` stores `500` as a numeric sort key alongside the original text in `first_proposed_label`.

## Known gaps

- **Related summits discussed beside these nine.** `Ras es-Safsafeh` (the northern cliff of the Jebel Musa massif argued by Edward Robinson in 1838), `Jebel Katherina` (the highest peak near Jebel Musa mentioned in connection with Josephus) and `Jebel Baghir` (Charles Beke's 1874 peak near Aqaba whose exact summit identification remains debated) are discussed on the site without being treated as separate top-level candidates here.
- **No published print elevation for Jebel al-Madhbah.** Standard reference gazetteers inspected leave Jebel al-Madhbah's exact summit altitude unstated (`published_height_m` is blank), though digital elevation models give a height around ~1,070 m.
- **Historical attribution of older proposals.** Secondary citations vary on early Jewish and Byzantine notices (for instance whether Eusebius' reference to Pharan points strictly to Serbal or to the broader region).

## Sources and their licenses

- **Wikidata** ([wikidata.org](https://www.wikidata.org/), CC0): coordinates for Jebel Musa, Jebel Serbal, Jebel Sin Bishar, Hashem el-Tarif, Jebel al-Madhbah and Hala-'l Badr.
- **GeoNames** ([geonames.org](https://www.geonames.org/), CC BY 4.0): coordinates for Jebel Helal, Har Karkom and Jebel al-Lawz, plus published elevations.

## License and credit

Christian Pure's comparative summaries and curated table are released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on them for any purpose, commercial or not. Name Christian Pure and (for coordinates derived from GeoNames) GeoNames, for example:

> Proposed Mount Sinai locations dataset by Christian Pure (CC BY 4.0); coordinates from Wikidata (CC0) and GeoNames (CC BY 4.0).

If you use this, we'd be grateful for a credit link to [https://christianpure.com/learn/where-is-mount-sinai/](https://christianpure.com/learn/where-is-mount-sinai/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "Proposed Locations of Biblical Mount Sinai: Coordinates, Heights and Arguments." Version 1.6.0, 9 December 2026. https://christianpure.com/learn/where-is-mount-sinai/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
