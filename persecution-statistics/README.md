# Persecution statistics: global benchmarks and Nigeria conflict zones side by side

This folder sets published Christian persecution counts beside their definitions, reporting windows and sources, and maps Nigeria's three documented armed conflict zones and Sharia criminal-law states across all 36 states and the Federal Capital Territory. It holds the reusable comparative and public-source data behind [Muslim Persecution of Christians: Facts & Figures](https://christianpure.com/learn/muslim-persecution-christians-facts-figures/) and [Christian Persecution in Nigeria: Who Is Killing Christians and How Many Have Died](https://christianpure.com/learn/christian-persecution-in-nigeria-1200-churches-destroyed-annually-hundreds-killed/).

Because published numbers range from 2,424 named detainees to 5.4 billion people depending on what question is asked, `global-figures.csv` and `nigeria-figures.csv` preserve each count's exact scope, date range and methodology warning side by side.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `global-figures.csv` | 7 | Worldwide Christian baseline plus six published benchmark figures with scopes and windows. |
| `nigeria-figures.csv` | 5 | Five national death-count figures for Nigeria (ORFA, ETP, Open Doors, Intersociety, ACLED) compared by window and method. |
| `nigeria-conflict-zones.csv` | 37 | Nigeria's 36 states and Federal Capital Territory with flags for the three conflict zones (`yes`, `spread`, `no`), Sharia criminal law (`yes`, `no`), and EUAA/HRW/Amnesty/ICG citations. |
| `nigeria-conflict-zones.geojson` | 37 polygons | Natural Earth state boundaries joined with the conflict-zone flags. |

## Fields

`global-figures.csv`:

<!-- fields: global-figures -->
| Field | Type | What it holds |
| --- | --- | --- |
| `id` | string (required) | Short metric identifier. |
| `metric` | string (required) | What is counted. |
| `count` | integer (required) | Published integer count (or whole-unit population figure). |
| `scale_or_denominator` | string | Related denominator or share where published. |
| `unit` | string (required) | Unit of the count. |
| `population_scope` | string (required) | Population or countries covered. |
| `question_answered` | string (required) | The specific question answered by that metric. |
| `organization` | string (required) | Publishing body. |
| `report_title` | string (required) | Report title and edition. |
| `report_date` | string (required) | Publication month or date (YYYY-MM or YYYY-MM-DD). |
| `period_start` | string | Start month of data window (YYYY-MM), or empty if baseline. |
| `period_end` | string | End month of data window (YYYY-MM), or empty if baseline. |
| `method_note` | string (required) | Scope, inclusion rule and limitations. |
| `source_url` | string (required) | Address of the cited report or documentation. |
<!-- /fields -->

`nigeria-figures.csv`:

<!-- fields: nigeria-figures -->
| Field | Type | What it holds |
| --- | --- | --- |
| `id` | string (required) | Short identifier for the reporting body. |
| `count` | integer (required) | Published national death figure. |
| `unit` | string (required) | Unit of the count. |
| `population_scope` | string (required) | Whose deaths are counted. |
| `question_answered` | string (required) | Question answered by the figure. |
| `organization` | string (required) | Publishing body. |
| `report_title` | string (required) | Cited report. |
| `report_date` | string (required) | Publication month or date. |
| `period_start` | string (required) | Start month of reporting window (YYYY-MM). |
| `period_end` | string (required) | End month of reporting window (YYYY-MM). |
| `method_note` | string (required) | Scope, definition and methodological limitations. |
| `source_url` | string (required) | Address of the cited report or explanation. |
<!-- /fields -->

`nigeria-conflict-zones.csv`:

<!-- fields: nigeria-conflict-zones -->
| Field | Type | What it holds |
| --- | --- | --- |
| `state` | string (required) | Nigerian state or Federal Capital Territory. |
| `boko_haram_iswap` | string (required) | Boko Haram / ISWAP conflict campaign: "yes" (core map layer), "spread" (secondary or newer groups) or "no". |
| `middle_belt_raids` | string (required) | Middle Belt armed raids on farming villages: "yes", "spread" or "no". |
| `northwest_kidnap_gangs` | string (required) | North-west banditry and ransom kidnapping: "yes", "spread" or "no". |
| `sharia_criminal_law` | string (required) | Whether the state incorporates Sharia into its criminal law ("yes" or "no"). |
| `evidence_sources` | string | Cited EUAA, HRW, Amnesty or ICG documents separated by "; ". Empty when none of the three campaigns or Sharia law apply. |
| `source_urls` | string | Official document addresses separated by "; ". |
<!-- /fields -->

## How it was made

Headline figures and methodology notes come from the official reports of Open Doors International (World Watch List 2026), U.S. Commission on International Religious Freedom (2026 Annual Report), Pew Research Center (June 2026 report covering 2023), Aid to the Church in Need (2025 Religious Freedom Report), ORFA (June 2026), Equipping the Persecuted (September 2026), Intersociety (September 2026) and ACLED as reported by the Associated Press (October 2025).

In `nigeria-conflict-zones.csv`, `yes` marks core primary-campaign states highlighted on the map, while `spread` marks states where the European Union Agency for Asylum (EUAA) COI reports (November 2025 and March 2026), Amnesty International or International Crisis Group document secondary, low-level or newly emerged armed-group presence (`Taraba`, `Kaduna`, `Katsina`, `Kano`, `Niger`, `Kwara`, `Sokoto`, `Kebbi`, `Zamfara`, `Nasarawa`, `Federal Capital Territory`, `Bauchi`, `Kogi`, `Plateau`, `Benue`). State boundaries come from Natural Earth (1:10m, public domain) and Sharia-law state status follows Human Rights Watch (2004) and EUAA (2026).

## Known gaps

- **Third-party state casualty tables and country scores are omitted.** ORFA's 37-state breakdown table and Open Doors' World Watch List country scores carry non-commercial or copyright terms (`free of charge` / proprietary scores) incompatible with CC BY 4.0 redistribution, so only their published headline benchmarks are cited here. ACLED event-level data is similarly excluded under ACLED's terms of use.
- **No personal data or living detainee names.** USCIRF's Freedom of Religion or Belief Victims List names 2,424 individuals, including living prisoners; this release includes only the aggregate count and no personal names or case records.
- **Headline counts cannot be summed or subtracted directly.** The five Nigeria totals cover different periods (from eight months in 2026 to six years across 2019–2025) and answer different definitions (every civilian Christian killed in armed attacks vs only press-reported or faith-tied killings).
- **State-level zones do not mean uniform risk.** Marking a state as `yes` or `spread` follows documented conflict presence; parts of a state (such as southern Kaduna or northern Adamawa) experience concentrated campaigns not shared equally across every local government area.

## Sources and their licenses

- **European Union Agency for Asylum (EUAA)**, *COI Report: Nigeria – Security Situation* (November 2025) and *Country Guidance: Nigeria* (March 2026): European Union public documents, reusable with attribution.
- **U.S. Commission on International Religious Freedom (USCIRF)**, *2026 Annual Report* (March 2026): US government work, public information.
- **Aid to the Church in Need International**, *Religious Freedom in the World Report 2025* (October 2025): citable without further permission with credit.
- **Human Rights Watch**, *"Political Shari'a"?* (September 2004): factual list of twelve Sharia states.
- **Pew Research Center** (June 2026), **Open Doors International** (January 2026), **ORFA** (June 2026), **Equipping the Persecuted** (September 2026), **Intersociety** (September 2026), **ACLED** / Associated Press (October 2025): cited for headline published totals and methodology disclosures only; full source reports stay under their owners' terms.
- **Natural Earth** 1:10m boundaries: public domain.

## License and credit

Christian Pure's structured comparisons, methodology notes and combined Nigeria state-zone map data are released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on them for any purpose, commercial or not. Name Christian Pure as the source, for example:

> Persecution statistics comparison and Nigeria conflict-zone data by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for credit links to [https://christianpure.com/learn/muslim-persecution-christians-facts-figures/](https://christianpure.com/learn/muslim-persecution-christians-facts-figures/) and [https://christianpure.com/learn/christian-persecution-in-nigeria-1200-churches-destroyed-annually-hundreds-killed/](https://christianpure.com/learn/christian-persecution-in-nigeria-1200-churches-destroyed-annually-hundreds-killed/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "Persecution Statistics: Global Benchmarks and Nigeria Conflict Zones Side by Side." Version 1.6.0, 9 December 2026. https://christianpure.com/learn/muslim-persecution-christians-facts-figures/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
