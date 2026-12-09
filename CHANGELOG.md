# Changes

## 1.6.0, 9 December 2026

Seven new folders, all CC BY 4.0, expanding the release to 21 datasets across Christian Pure's tools and interactive reference pieces:

- `today-in-the-church`: 10,585 daily answers across 29 Catholic national calendars, Orthodox calendars and Anglican and Protestant churches for 2027 (attendance obligations, fasting rules, liturgical colours and 66 official rule sources). It is the data behind [Today in the Church](https://christianpure.com/today-in-the-church/).
- `noahs-ark-searches`: 52 historical reports and expeditions seeking Noah's ark from Genesis 8:4 through 2026–2027, plus 11 mapped peaks, towns and approximate search regions in CSV and GeoJSON. It is the data behind [Searches for Noah's Ark: A Sourced Table](https://christianpure.com/noahs-ark-searches-table/).
- `biblical-baby-names`: 142 baby names with meanings, linguistic origins, biblical status, sex/testament/theme facets for 122 filtered names, paired Berean Standard Bible verses and etymological sources. It is the data behind [Biblical Baby Names](https://christianpure.com/biblical-baby-names/).
- `persecution-statistics`: seven global religious-persecution benchmarks compared side by side with exact dates and definitions, five Nigeria headline counts, and EUAA/HRW conflict-zone and Sharia-law classifications across Nigeria's 36 states and Federal Capital Territory (in CSV and GeoJSON; proprietary state casualty tables and personal detainee records omitted). It is the data behind [Muslim Persecution of Christians: Facts & Figures](https://christianpure.com/learn/muslim-persecution-christians-facts-figures/) and [Christian Persecution in Nigeria](https://christianpure.com/learn/christian-persecution-in-nigeria-1200-churches-destroyed-annually-hundreds-killed/).
- `oldest-new-testament-copies`: all 27 New Testament books paired with their oldest surviving Greek witness, earliest witness holding half the book, and pre-AD 300 witness counts, plus 19 manuscript catalog profiles compiled from the INTF NTVMR Liste (no manuscript images included). It is the data behind [Does the Original Bible Still Exist?](https://christianpure.com/learn/original-bible-existence/).
- `how-the-apostles-died`: 13 apostles and apostolic figures with Scripture, early church and late legendary evidence tiers, death and earliest-source date bounds, and 12 mapped traditional sites with distances from Jerusalem. It is the data behind [How Did the 12 Apostles Die?](https://christianpure.com/learn/disciples-fates-jesus-apostles-deaths/).
- `mount-sinai-candidates`: nine mountains proposed as biblical Mount Sinai with Wikidata/GeoNames coordinates, published heights, proposers from the 4th century to the 21st, and summaries of arguments and objections. It is the data behind [Where Is Mount Sinai?](https://christianpure.com/learn/where-is-mount-sinai/).

The other fourteen folders match the live site with updated version metadata.

This version's own DOI is [10.5281/zenodo.25008399](https://doi.org/10.5281/zenodo.25008399).

## 1.5.0, 3 December 2026

Five new folders, all CC BY 4.0. Each is a table the site already offered as a download from its own page:

- `bible-by-the-numbers`: chapters, verses and words in every book of the Bible. The 66 books every church keeps are counted in the King James Version, the Berean Standard Bible and the original Hebrew, Aramaic and Greek; the books Catholic and Orthodox Bibles add are counted in the World English Bible. Each row says which churches keep the book and how long it takes to read. It is the data behind [Bible by the Numbers](https://christianpure.com/bible-by-the-numbers/).
- `bible-authors`: who wrote each of the 73 books and when, by tradition and by scholars, side by side, with why they differ and the sources for both. It is the data behind [Who Wrote the Bible, and When?](https://christianpure.com/learn/bible-authors/)
- `bible-translations`: 28 English Bibles, with who made each and when, where it stands between word for word and paraphrase, the texts it was translated from, and how much of it may be quoted without asking, each rule linked to its holder's page. It is the data behind [Which Bible?](https://christianpure.com/bible-translation-chart/)
- `bible-sayings`: 100 sayings people take to be from the Bible, such as "God helps those who help themselves": whether each is in the Bible, the verses that have it or come closest, and where the wording comes from. It is the data behind [Is That in the Bible?](https://christianpure.com/is-that-in-the-bible/)
- `public-domain-hymns`: 20 hymns and carols first published from 1928 to 1931, with the day each becomes free to print in the United States, who wrote it and what stays protected. Twelve, among them Morning Has Broken, become free on 1 January 2027. Titles and first lines only. It is the data behind [Hymns Newly Free to Print](https://christianpure.com/public-domain-hymns/).

A correction in one folder:

- `bible-natural-events`: three source entries are fixed. Two journal papers on Hezekiah's shadow and the Amos eclipse (Bosanquet 1855; Stephenson 1975) now link to their DOIs in place of a publisher page and a library record that refused automated checks, and one news article on the Joshua eclipse now carries its real title. No event, grade or figure changed.

The other eight folders have not changed apart from their version number.

This version's own DOI is [10.5281/zenodo.24782381](https://doi.org/10.5281/zenodo.24782381).

## 1.4.1, 23 November 2026

Wording only. The descriptions of `jerusalem-sky` and `easter-moons`, here and on Zenodo, now open with the question each folder answers: on which day and weekday Passover fell in a given year, and why Western and Orthodox Easter fall on different days. No data changed, apart from the version number in each file.

This version's own DOI is [10.5281/zenodo.24469450](https://doi.org/10.5281/zenodo.24469450).

## 1.4.0, 23 November 2026

Two new folders, both CC0, worked out from the positions of the sun and moon over Jerusalem (JPL DE441, read with Skyfield):

- `jerusalem-sky`: when each Hebrew month most likely began, by whether the thin crescent could be seen after sunset from the Temple Mount (Yallop's test, 1997), for all 14,038 months from 1000 BC to AD 135; the date and weekday of Passover (14 and 15 Nisan) in each of the 1,135 years under two month-start rules, with the 14th of the month before and after; every eclipse seen from Jerusalem, Samaria or Nineveh from 1999 BC to AD 500 (21,137 rows); and the sky on named nights, among them the Star of Bethlehem candidates and 3 April AD 33. Every row carries the margin from Earth's uneven spin (Delta T). Dates are Julian, with Julian Day Numbers beside them. It is the data behind [When did Jesus die?](https://christianpure.com/the-day-jesus-died/).
- `easter-moons`: the full moon the church's Easter tables use beside the real full moon over Jerusalem, for every year from AD 325 to 2100, with Western, Orthodox and astronomical Easter, and how far each table's moon has drifted.

Each folder ships its checks in `CHECKS.md`: 23 of 23 passed, among them the Easter dates for 1900 to 2099 matching the `easter-dates` folder exactly, AD 30 and AD 33 matching Humphreys and Waddington (1983), and new moons and lunar eclipses matching NASA's catalogues.

The other seven folders have not changed apart from their version number.

This version's own DOI is [10.5281/zenodo.24468741](https://doi.org/10.5281/zenodo.24468741).

## 1.3.0, 23 November 2026

A new folder:

- `bible-natural-events`: 25 earthquakes, eclipses, famines and droughts from the Bible and the early church, from the earthquake of Amos 1:1 to the Galilee earthquake of AD 363. Each is set against earthquake catalogues (NOAA, CFTI5Med), eclipse calculations for Jerusalem, Samaria, Nineveh and Gibeon, climate records and ancient historians, and given one of four grades: strong match (2), possible match (7), no match found (3) and beyond the records (13). Events with no match stay in. Every source is listed, with the nearest active fault and how common such events were. It is the data behind [Earthquakes, eclipses and famines in the Bible](https://christianpure.com/bible-earthquakes-eclipses-famines/). This folder is CC BY-SA 4.0, because the fault map it draws on is share-alike.

Changes in one other folder, following the live [Compare Christian Denominations](https://christianpure.com/compare-denominations/) page:

- `denominations`: seven Anabaptist answers now cite Mennonite Church USA's current documents in place of the 1963 Mennonite Confession and the Keystone Mennonite Fellowship's 1998 supplement, and the Anabaptist answer on remarriage is now `no_official_statement`. The read-more links point to newer articles that answer each question more closely: 1,129 answers have one, up from 714.

The other four folders have not changed apart from their version number.

## 1.2.1, 22 November 2026

- `bible-places`: Seba is now its own place, `cp-seba`, with Isaiah 43:3 and Psalm 72:10. OpenBible.info files it under Sheba (`a81ab85`), but the Bible names the two apart (Psalm 72:10, Genesis 10:7). Sheba keeps its point in Yemen and loses Isaiah 43:3. Seba's point, Meroë in Sudan, is ours, and it has no OpenBible.info score. 1,247 places. Thanks to Robert Rouse of Theographic, who found it ([issue 1](https://github.com/christianpure/bible-data/issues/1)).
- `id` may now be `cp-` plus a name for a place that OpenBible.info does not list on its own, and `openbible_score` may be empty for one.

The other five folders have not changed apart from their version number.

## 1.2.0, 19 November 2026

- `bible-places` now covers the whole Bible: 1,246 places from Genesis to Revelation (was 151 from the Gospels and Acts), as the [Bible places map](https://christianpure.com/bible-places-map/) now does. The column `gospels_acts_verses` is renamed `verses`, and `books` can name any book of the Bible. The 151 places of 1.1.0 are all still here.
- The description of `openbible_score` is corrected: it is OpenBible.info's time-weighted score, which a few places carry below 0 or above 1000.

The other five folders have not changed apart from their version number.

## 1.1.0, 19 November 2026

Two new folders:

- `bible-places`: the 151 places named in the four Gospels and Acts, with their locations, how sure each location is, the verses that name them and their names in 11 languages, as CSV and GeoJSON. It is the data behind the [Bible places map](https://christianpure.com/bible-places-map/).
- `topical-bible`: over 6,500 Bible subjects and the verses on each, 79,134 rows, from the OpenBible.info Topical Bible and the verses our own pages quote. It is the data behind [What does the Bible say about…?](https://christianpure.com/what-does-the-bible-say-about/)

The four existing folders have not changed apart from their version number.

## 1.0.0, 18 November 2026

First release: Paul's journeys, saints, denominations and Easter dates.
