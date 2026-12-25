# FEA Open Dataset: Political Violence, Trials and Security Institutions in Türkiye

Version 1.2 · 25 December 2026 · [Türkçe](README.tr.md)

A structured table of the 196 research files published on [furkanemirakca.com](https://furkanemirakca.com/en/): political killings, enforced disappearances, major trials, military interventions and security legislation, mostly from Türkiye between 1960 and today. The earliest record dates from 1913.

For each file the table gives the date, place, type of event, court cases and their outcome, European Court of Human Rights and Constitutional Court rulings, and the level of evidence.

- DOI: [10.5281/zenodo.25635424](https://doi.org/10.5281/zenodo.25635424)
- Dataset page: https://furkanemirakca.com/veri/ (in Turkish)
- Map of the same records: https://furkanemirakca.com/atlas/ (in Turkish)
- Research files in English: https://furkanemirakca.com/en/

## Files

| File | Content |
|---|---|
| `data/fea-dataset-en.csv` | English column names and values, 30 columns. Start here if you do not read Turkish. |
| `data/fea-veri-seti.csv` | Full table in Turkish, 34 columns |
| `data/fea-veri-seti.json` | Full data in Turkish, nested court cases and rulings |
| `data/fea-veri-seti.xlsx` | Full table in Turkish for Excel |

All CSV files are UTF-8 and comma-separated. Every column is explained in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## Read this before using the data

- **It is not a complete list.** The table covers only the events that have a file on the site. It cannot be used to estimate how many such events happened in Türkiye.
- **An empty cell means the information is missing from the file or not yet verified.** It does not mean "no". The Turkish column `dogrulanacak` lists what is still to be checked.
- **Some files describe the same event.** They share an `event_id`. Count each `event_id` once when you count events.
- **Most coordinates are the centre of a province or district**, not the scene itself. See `location_precision`.
- **Suspects and defendants without a final conviction are not named.** Only their role is given.
- **The evidence level applies to the core fact of the file**, not to every claim about it.

## Changes in version 1.2

- Six new records, BD-20 to BD-24 and SO-13. The dataset now has 196 records. The English pages of BD-14 to BD-24 and SO-13 do not exist yet, so `url_en` is empty for these twelve.
- Court details were corrected or completed in five earlier records: BD-07, BD-14, DN-030, FM-08 and FM-22.
- Evidence label counts and update dates were refreshed.
- Version 1.1: [10.5281/zenodo.25616393](https://doi.org/10.5281/zenodo.25616393)
- Version 1.0: [10.5281/zenodo.25596974](https://doi.org/10.5281/zenodo.25596974)

## Citation

Akca, F. E. (2026). *FEA Open Dataset: Political Violence, Trials and Security Institutions in Türkiye* (Version 1.2) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25635424

## Corrections

If you find an error, please report it at https://furkanemirakca.com/duzeltme/.

## Licence

[CC BY 4.0](LICENSE). You may use, share and adapt the data if you credit the author. The licence covers the dataset only, not the research texts or the books on the site.

## Author

Furkan Emir Akca · ORCID [0009-0003-6428-4516](https://orcid.org/0009-0003-6428-4516)
