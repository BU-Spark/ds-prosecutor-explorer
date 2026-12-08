# Data Dictionary: Prosecutor Explorer (Fall 2026)

Every DA office sends data in its own format. Each county notebook maps its raw columns onto the shared names below (the `COLS` dict in the "Load Data" cell of `county_analysis_template.ipynb`), then builds a case-level table. This file defines those shared fields and records each county's mapping.

## 1. Charge-level fields (after mapping)

One row = one charge.

| Field | Type | Description | Values / notes |
|---|---|---|---|
| `docket_number` | string | Court docket / case number | |
| `defendant_id` | string | Defendant identifier from the DA office | Internal to each office, not comparable across counties. In some counties it only identifies a defendant within one case. |
| `case_key` | string | `docket_number` + `_` + `defendant_id` | Unit of analysis: one case = one docket per defendant |
| `charge_count` | int | Charge number within the case | Used as tiebreak for most serious charge |
| `filing_date` | date | Date the case was filed | Some counties have no filing date; the earliest event / arraignment date is used instead (see mapping) |
| `filing_year` | int | Year of `filing_date` | Analyses use 2017 to 2024 |
| `disposition_date` | date | Date the charge was resolved | Blank for open charges |
| `disposition` | string | Raw disposition code or label from the DA | Mapped to `outcome` |
| `outcome` | category | Shared outcome bucket | See section 3 |
| `charge_level` | category | Felony or Misdemeanor | Missing in some counties |
| `offense_category` | category | Shared offense group (e.g. Violent, Property, Drug, Motor Vehicle) | Built from charge code / description when the county has no category field |
| `court` | string | Court location | |
| `race` | category | Defendant race/ethnicity | Missing values kept as `Unknown` |
| `sex` | category | Defendant sex | Missing values kept as `Unknown` |
| `sentence_type` | category | Sentence imposed | Grouped into Incarceration, Probation, Fine/Other |

## 2. Case-level table (`cases`)

One row = one case, built by `build_cases()` in the template.

| Field | Type | Description |
|---|---|---|
| `case_key` | string | Case identifier (docket x defendant) |
| `filing_year` | int | Filing year of the case |
| `filing_date` | date | Earliest filing date across the case's charges |
| `charge_level` | category | Level of the most serious charge |
| `offense_category` | category | Offense group of the most serious charge |
| `court` | string | Court of the most serious charge |
| `race`, `sex` | category | Defendant demographics |
| `defendant_id` | string | Defendant identifier |
| `n_charges` | int | Number of charges in the case |
| `outcome` | category | Most severe outcome across the case's charges |
| `disposition_date` | date | Latest disposition date across charges |

**Most serious charge:** felony over misdemeanor, then lowest charge number.
**Excluded:** cases filed outside 2017 to 2024, motor-vehicle-only cases (client request), non-criminal / civil dispositions, cases with any pending charge (from outcome metrics only).

## 3. Outcome buckets

| Bucket | Meaning |
|---|---|
| Trial Conviction | Found guilty at bench or jury trial |
| Plea | Guilty plea |
| CWOF | Continued without a finding |
| Diversion | Pretrial probation, diversion programs |
| Acquittal | Found not guilty |
| Dismissal | Dismissed, including nolle prosequi |
| Other | Any value not mapped to a bucket (should be a small share) |
| Unknown | Disposition present but unreadable / blank |
| Pending | Charge still open; excluded from outcome metrics |

## 4. County column mappings (raw column -> shared field)

`None` = field not in the extract.

| Shared field | Worcester | Middlesex | Suffolk | Northwestern | Essex | Hampden |
|---|---|---|---|---|---|---|
| `docket_number` | `case_id` | `Case Number` | `case_id` | `Case No` | `Id Cs` | `Case ID Number` |
| `defendant_id` | `defendant_id` | `Defendant ID` | `defendant_id` | `Defendant ID` | `Id Prsn Mstr` | `Defendant ID Number` |
| `charge_count` | `charge_count_number` | `Criminal Count Number` | `charge_count_number` | `Count` | `Id Dfndnt Chrg` | `Count` |
| `filing_date` | `filing_date` | `Earliest Event Date` | `filing_date` | `Filed Date` | `Date Evnt` | `Filing Date` |
| `disposition_date` | `disposition_date` | `Disposition Date` | `disposition_date` | `Dispo Date` | `Date Dspstn` | `Dispo Date` |
| `disposition` | `resolution_subtype` | `Imposed Disposition` | `disposition` | `disposition` | `Code Dspstn` | `Dispo Code` |
| `charge_level` | None | None | `charge_level` | `charge_level` | None | `Case Type` |
| `offense_category` | `offense_group` | `offense_group` | `offense_group` | `offense_category` | None (from description) | None (from description) |
| `court` | `court_name_normalized` | `Court Location` | `court` | `Court` | `Desc Crt Lctn (ACTION EVENT)` | `Court` |
| `race` | `defendant_race` | `race_eth` | `race` | `race_clean` | `Code Rc` | `Race` |
| `sex` | `defendant_sex` | `sex_std` | `sex` | `sex_clean` | `Code Sex` | `Gender` |
| `sentence_type` | `sentence_description` | `Sentence Type Imposed` | `impsd_sentence_type_desc` | `sentence_text` | `Sentence (derived)` | `Sentence Type` |

**Not yet filled in (these notebooks don't use the `COLS` dict):** Plymouth, Norfolk, Berkshire, Cape & Islands. TODO: add a column for each.

County-specific notes:
* **Worcester:** `docket_number` is empty in the extract; `case_id` is already one docket per defendant.
* **Middlesex:** no filing date, so earliest event date is used. Race and ethnicity are combined into `race_eth`.
* **Hampden:** `defendant_id` only identifies a defendant within a case, so prior record across cases can't be computed.
* **Essex:** no felony/misdemeanor or offense category field; offense category is built from the charge description, and sentence from jail-time fields.
* **Norfolk:** PLEA code split by reason code into CWOF, pretrial probation, and guilty plea. No bail data (request denied).
