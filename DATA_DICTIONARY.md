# Data dictionary

The first column is the name used in `fea-dataset-en.csv`, the second the name used in the Turkish files. A dash means that the column exists only in one of them.

| English | Turkish | Meaning |
|---|---|---|
| id | id | Record number. DN Turning Points, FM Unsolved Killings, BD Major Trials, SO Cross-Border, IT Intelligence History, TK single file |
| title_en | – | Title of the English page |
| title_tr | baslik | Title of the Turkish page |
| section | bolum | Section of the site |
| category | kategori | Sub-category, where the section has one |
| url_en, url_tr | url | Address of the file. `url_en` is empty when there is no English page yet. The Turkish files give the path only |
| record_type | kayit_turu | event, trial, legislation, institution, document or report, process or theme |
| event_id | olay_id | Shared code of files that describe the same event |
| date_start, date_end | tarih_baslangic, tarih_bitis | YYYY-MM-DD. Month or day is left out when unknown |
| date_precision | tarih_hassasiyeti | day, month, year or period |
| country, province, district | ulke, il, ilce | Place of the event |
| latitude, longitude | enlem, boylam | Coordinates (WGS 84) |
| location_precision | konum_hassasiyeti | scene, district centre or province centre |
| event_type | olay_turu | See the list below |
| subject_person | konu_kisi | The victim or person the file is about. Defendants are not named here |
| subject_role | konu_rol | Occupation of that person, or "group" |
| deaths | can_kaybi | Number of deaths on which the sources agree. Empty when they contradict each other |
| – | can_kaybi_notu | Note on the number of deaths |
| – | davalar | Court cases: name, court, case and decision number, date, outcome |
| case_status | dava_durumu | See the list below |
| perpetrator_status | fail_durumu | See the list below |
| date_final | kesinlesme_tarihi | Date on which the last judgment became final |
| ecthr_judgment | aihm | European Court of Human Rights. English file: "yes" if the record has a judgment. Turkish files: application number, date, outcome |
| constitutional_court_ruling | aym | Constitutional Court of Türkiye, same logic |
| main_evidence_level | ana_kanit_seviyesi | Evidence level of the core fact, see below |
| – | etiket_sayilari | How often each evidence label appears in the text of the file. Zero for sections that do not use labels in the text |
| related_files | ilgili_dosyalar | Record numbers of linked files |
| – | kaynaklar | K numbers in the site's source archive (https://furkanemirakca.com/kaynak-arsivi/) |
| – | belgeler | Document library numbers. Empty in version 1.1 |
| – | dogrulanacak | What is missing or still to be verified |
| last_updated | son_guncelleme | Last update of the file on the site |

In CSV cells with several values, the values are separated by ` | `.

## Evidence levels

| English | Turkish | Meaning |
|---|---|---|
| DOCUMENTED | BELGELENDİ | Supported by an official record, a court decision, or more than one reliable and independent source |
| REPORTED | AKTARILDI | Rests on a source’s account, such as a newspaper quoting a document. The original may not have been seen |
| ALLEGED | İDDİA EDİLDİ | Put forward by a person or institution, not verified by an independent document |
| UNVERIFIED | DOĞRULANAMADI | No basis found in this research, or the basis is not sufficient |
| CONTRADICTORY | ÇELİŞKİLİ | Sources give different information on the same point |

## Event types

| English | Turkish |
|---|---|
| armed attack | silahlı saldırı |
| bombing | bombalı saldırı |
| disappearance / enforced disappearance | kayıp / zorla kaybetme |
| death in custody | gözaltında ölüm |
| suspicious death | şüpheli ölüm |
| mass violence | toplu şiddet |
| military intervention | askerî müdahale |
| hostage-taking | rehin alma |
| other | diğer |

## Case status

| English | Turkish |
|---|---|
| ongoing | sürüyor |
| final | kesinleşti |
| acquittal | beraat |
| dropped (statute of limitations) | düştü (zamanaşımı) |
| dropped (other) | düştü (diğer) |
| under investigation | soruşturma aşamasında |
| no trial | dava yok |
| not applicable | uygulanmaz |

## Perpetrator status

| English | Turkish |
|---|---|
| final conviction exists | kesinleşmiş mahkûmiyet var |
| partly established | kısmen aydınlandı |
| not established | belirlenmedi |
| not applicable | uygulanmaz |
