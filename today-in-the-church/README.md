# Today in the Church 2027: daily obligations, fasting and liturgical colours

This folder holds the 2027 calendar behind [Today in the Church](https://christianpure.com/today-in-the-church/): 29 church calendars multiplied by 365 days (`10,585` rows), plus the 66 church documents and calendars cited by those rules.

Each daily row states the day observed by that church, whether worship or Mass attendance is required, whether fasting or abstinence applies, a plain-English reason for each answer, the cited rule source, and the liturgical colour or colours.

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `today-in-the-church-2027.csv` | 10,585 | One row per date and church calendar across all of 2027 (29 churches by 365 days). |
| `today-in-the-church-sources.csv` | 66 | The canonical laws, episcopal decrees and published church calendars linked from the daily rows. |

## Fields

`today-in-the-church-2027.csv`:

<!-- fields: today-in-the-church-2027 -->
| Field | Type | What it holds |
| --- | --- | --- |
| `date` | date (required) | Calendar date in 2027, ISO YYYY-MM-DD. |
| `church` | string (required) | Name of the church or Catholic national calendar in English. |
| `day` | string (required) | Liturgical day or feast observed on that date. |
| `attend` | string | Mass or worship obligation label. Empty when attendance is not required. |
| `attend_reason` | string (required) | Short Christian Pure summary explaining the attendance rule for that day. |
| `attend_source` | string (required) | Citation title for the attendance rule. |
| `attend_source_url` | string (required) | Address of the cited church document for attendance. |
| `fast` | string | Fasting or abstinence label. Empty when no fast or abstinence rule applies. |
| `fast_reason` | string (required) | Short Christian Pure summary explaining the fasting or abstinence rule for that day. |
| `fast_source` | string (required) | Citation title for the fasting rule. |
| `fast_source_url` | string (required) | Address of the cited church document for fasting. |
| `colour` | string (required) | Liturgical colour or colours in English. |
<!-- /fields -->

`today-in-the-church-sources.csv`:

<!-- fields: today-in-the-church-sources -->
| Field | Type | What it holds |
| --- | --- | --- |
| `key` | string (required) | Short source identifier cited by the rules engine. |
| `title` | string (required) | Title of the church document or official calendar. |
| `url` | string (required) | Address of that source document. |
<!-- /fields -->

## How it was made

Daily answers are generated directly by Christian Pure's live calendar engine for the 2027 calendar year. Catholic national feast dates and celebration titles come from the `romcal` library for 21 national/general calendars, paired with national episcopal norms on transferred holy days of obligation and regional Friday abstinence rules. Orthodox calendars cover both the Revised Julian (new calendar) and Julian (old calendar) traditions. Protestant and Anglican rows follow the published church-year calendars and discipline guidelines of the Church of England, the Episcopal Church (US), the Evangelical Lutheran Church in America (ELCA), the United Methodist Church and general Protestant practice.

The `attend` and `fast` summary columns are left empty on days when attendance is not required or no fasting or abstinence rule applies; `attend_reason` and `fast_reason` still explain the rule for that day.

## Known gaps

- **Covers 2027 only.** Moving feasts (such as Easter, Ascension, Corpus Christi and Orthodox fasts) change dates each year, so another calendar year requires regenerating those dates.
- **Regional and diocesan exceptions.** Several bishops' conferences allow dioceses or ecclesiastical provinces to transfer holy days (for instance Ascension Day across US provinces) or vary local observance when public holidays differ; `attend_reason` notes those diocesan checks where applicable.
- **No saint biographies.** Day names record calendar feast titles only (at most 110 characters), without biographical prose.
- **Static download on the site vs live tool.** This dataset matches the phrasing served by the live tool at [https://christianpure.com/today-in-the-church/](https://christianpure.com/today-in-the-church/).

## Sources and their licenses

All 66 official church sources are named and linked in `today-in-the-church-sources.csv`. Catholic national calendar computation uses [romcal](https://github.com/romcal/romcal), distributed under the MIT License. The compiled table, rule explanations and cross-church structure are Christian Pure's own work.

## License and credit

This dataset is released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); the full text is in `LICENSE`. You may copy, change and build on it for any purpose, commercial or not. Name Christian Pure as the source, for example:

> Today in the Church 2027 dataset by Christian Pure, CC BY 4.0.

If you use this, we'd be grateful for a credit link to [https://christianpure.com/today-in-the-church/](https://christianpure.com/today-in-the-church/). That is a request, not a condition: a credit without a link is fine, and any link may carry nofollow.

To cite the data in a paper, see `CITATION.cff` at the top of this repository, or use:

> Christian Pure. "Today in the Church 2027: Daily Obligations, Fasting and Liturgical Colours." Version 1.6.0, 9 December 2026. https://christianpure.com/today-in-the-church/.

Found a mistake? Please open an issue in this repository. Corrections to our pages are logged on [our editorial standards page](https://christianpure.com/editorial-standards/).
