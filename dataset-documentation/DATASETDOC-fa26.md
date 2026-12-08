***Project Information***

* What is the project name?
  * Prosecutor Explorer
* What is the link to your project's GitHub repository?
  * https://github.com/BU-Spark/ds-prosecutor-explorer
* What is the link to your project's Google Drive folder? \*\**This should be a Spark\! Owned Google Drive folder \- please contact your PM if you do not have access\*\**
  * https://drive.google.com/drive/folders/1PbNgwtEykh0Kj_AcsX2J_GUFHoskQRGi
* In your own words, what is this project about? What is the goal of this project?
  * Massachusetts District Attorney offices release case-level data through public records requests, but every office formats it differently. The goal was to agree on one set of analysis rules and answer the same eight questions (volume, per-capita rate, outcomes, sentencing, bail, time to disposition, and racial/sex disparities with and without controls) for each county so results can be compared. We also built an MVP chatbot that answers plain-language questions about Norfolk County data.
* Who is the client for the project?
  * Massachusetts Prosecutor Data Project (MPDP)
* Who are the client contacts for the project?
  * Nasser Eledroos (nasser@eledroos.net)
* What class was this project part of?
  * DS 701

***Dataset Information***

* What data sets did you use in your project? Please provide a link to the data sets, this could be a link to a folder in your GitHub Repo, Spark\! owned Google Drive Folder for this project, or a path on the SCC, etc.
  * Raw DA public-records extracts (charges filed, charges disposed, bail/pretrial where available) for 10 of the 11 DA districts: Worcester, Plymouth, Middlesex, Suffolk, Norfolk, Northwestern, Essex, Hampden, Berkshire, Cape & Islands. No extract was available for Bristol. Location: https://drive.google.com/drive/folders/1PbNgwtEykh0Kj_AcsX2J_GUFHoskQRGi
  * MPDP's processed parquet files per county (e.g. `plymouth-charges-enriched.parquet`, `filed-suffolk.parquet`), used where the raw files were incomplete, and as a charge code to offense category lookup. Location: https://drive.google.com/drive/folders/1PbNgwtEykh0Kj_AcsX2J_GUFHoskQRGi
    * Middlesex raw and cleaned CSVs (in the repo): https://github.com/BU-Spark/ds-prosecutor-explorer/tree/dev/fa26/data/middlesex
  * US Census Population Estimates Program (PEP) July 1 county estimates for per-capita rates: vintage 2019 (`co-est2019-alldata.csv`) for 2017-2019 and vintage 2024 (`co-est2024-alldata.csv`) for 2020-2024.
  * Suffolk County DA "Dispositions and Reasons" key, provided by the client, used to decode Suffolk outcomes.
* Please provide a link to any data dictionaries for the datasets in this project. If one does not exist, please create a data dictionary for the datasets used in this project. **(Example of data dictionary)**
  * https://github.com/BU-Spark/ds-prosecutor-explorer/blob/dev/dataset-documentation/DATA_DICTIONARY.md
* What keywords or tags would you attach to the data set?
  * Domain(s) of Application: Other (statistical analysis, descriptive analytics), NLP (chatbot)
  * Policing, Civic Tech, Criminal Justice

*The following questions pertain to the datasets you used in your project.*
*Motivation*

* For what purpose was the dataset created? Was there a specific task in mind? Was there a specific gap that needed to be filled? Please provide a description.
  * The extracts were produced by DA offices in response to MPDP's public records requests, to make prosecutorial decisions (charging, dismissals, plea outcomes, bail, sentencing) visible to the public. The gap is that no two offices use the same format, so there was no consistent cross-county view.

*Composition*

* What do the instances that comprise the dataset represent (e.g., documents, photos, people, countries)? Are there multiple types of instances (e.g., movies, users, and ratings; people and interactions between them; nodes and edges)? What is the format of the instances (e.g., image data, text data, tabular data, audio data, video data, time series, graph data, geospatial data, multimodal (please specify), etc.)? Please provide a description.
  * Raw rows are individual charges in a criminal case. We aggregate to cases (one docket per defendant), classified by the most serious charge. Some counties also have bail/pretrial event rows. All data is tabular (xlsx, csv, parquet).
* How many instances are there in total (of each type, if appropriate)?
  * Rows in the raw files are charges; the analysis counts cases (one docket per defendant). After cleaning, the nine counties with Q1-Q8 notebooks hold about 700,900 cases filed 2017-2024, and Norfolk adds 93,295 cases received 2017-2025. Per-county counts are in the Dataset Snapshot below. Worcester alone has 594,493 charge rows.
* Does the dataset contain all possible instances or is it a sample (not necessarily random) of instances from a larger set? If the dataset is a sample, then what is the larger set? Is the sample representative of the larger set? If so, please describe how this representativeness was validated/verified. If it is not representative of the larger set, please describe why not (e.g., to cover a more diverse range of instances, because instances were withheld or unavailable).
  * Each extract is what that DA office chose to release for the requested window, not necessarily every case. Analyses are restricted to filing years 2017 to 2024. Motor-vehicle-only cases are excluded at the client's request. Some offices did not release bail data (e.g. Norfolk denied it).
* What data does each instance represent? "Raw" data (e.g., unprocessed text or images) or features? In either case, please provide a description.
  * Raw administrative records. Typical fields: docket/case number, defendant ID, charge description and code, court, offense/filing/disposition dates, disposition, sentence, bail type/amount, defendant race, ethnicity, sex, age. Exact columns differ by county.
* Is there any information missing from individual instances? If so, please provide a description, explaining why this information is missing (e.g., because it was unavailable). This does not include intentionally removed information, but might include redacted text.
  * Yes. Filing date is missing in Middlesex (first court event used), Berkshire (initiation date) and Cape & Islands (case-ID year used). Felony/misdemeanor class is missing in Worcester, Middlesex and Essex. Plea vs. trial is not recorded in Northwestern, Essex and Berkshire. Sentence is mostly empty in Suffolk (99%), Plymouth (84%), Cape & Islands (51%) and Hampden (31%). Bail is missing in Plymouth, Middlesex, Norfolk (request denied) and Suffolk before 2022. Plymouth person ID is 48.6% blank and absent after 2021; Hampden has no ID linking a person across cases. Race is 16-25% blank or unknown in Essex and Cape & Islands. Each notebook's "Data Coverage" section lists missingness per field; fields over 20% missing are reported as insufficient data.
* Are there recommended data splits (e.g., training, development/validation, testing)? If so, please provide a description of these splits, explaining the rationale behind them
  * No. This is descriptive analysis, not model training.
* Are there any errors, sources of noise, or redundancies in the dataset? If so, please provide a description.
  * Yes. Northwestern's FILED file has offense and disposition dates swapped (99% of matched charges), one row per court fee (about 10,000 extra rows per file), and class "CONVERSION" for 55% of charges. Hampden has duplicate rows (about 6% of filed, 17% of disposed, 30% of bail). Cape & Islands has repeated export rows (8,835 filed, 7,636 disposed). Suffolk has disposition before filing for 9-15% of finished charges each year, labels cut off at 15 or 23 characters, and a data source change in 2022. Hampden's numeric disposition codes, Suffolk's reason 21 and several race codes have no codebook and were inferred. County notebooks handle these in Part A and the `*_raw_crosscheck.ipynb` notebooks compare the client's processed files against the raw DA files.
* Is the dataset self-contained, or does it link to or otherwise rely on external resources (e.g., websites, tweets, other datasets)? If it links to or relies on external resources,
  * It relies on Census population estimates for per-capita rates (downloaded from census.gov at run time).
  * Are there guarantees that they will exist, and remain constant, over time;
    * Census estimates are public and stable, but are revised periodically.
  * Are there official archival versions of the complete dataset (i.e., including the external resources as they existed at the time the dataset was created)?
    * No official archive. The DA extracts we used are stored in the Spark! Drive folder.
  * Are there any restrictions (e.g., licenses, fees) associated with any of the external resources that might apply to a dataset consumer? Please provide descriptions of all external resources and any restrictions associated with them, as well as links or other access points as appropriate.
    * Census data has no restrictions.
* Does the dataset contain data that might be considered confidential (e.g., data that is protected by legal privilege or by doctor-patient confidentiality, data that includes the content of individuals' non-public communications)? If so, please provide a description.
  * The records were released under public records law, but they are case-level records about individual defendants. Raw files stay on the team drive and are blocked from GitHub by `.gitignore`, except Middlesex, whose raw and cleaned CSVs are in `fa26/data/middlesex/`. Notebooks print no names, judge names or ID numbers, groups under 30 cases are suppressed, and the chatbot sees only aggregate tables. One client file listing dangerousness (58A) hearings contains names and was not used.
* Does the dataset contain data that, if viewed directly, might be offensive, insulting, threatening, or might otherwise cause anxiety? If so, please describe why.
  * Charge descriptions include violent and sexual offenses.
* Is it possible to identify individuals (i.e., one or more natural persons), either directly or indirectly (i.e., in combination with other data) from the dataset? If so, please describe how.
  * Possibly. Docket numbers, court, dates, age, race, and sex together could be linked to public court records to identify a defendant. Defendant IDs are internal to each office.
* Dataset Snapshot, if there are multiple datasets please include multiple tables for each dataset.

| County | Source used | Filed cases 2017-2024 | Disposed cases used for outcomes |
| :---- | :---- | :---- | :---- |
| Worcester | Client's processed charge files (filed, disposed, bail), cross-checked against raw | 124,885 | 102,266 |
| Suffolk | Original DA columns of the client's combined file (raw files cover 2025 only) | 124,551 | 106,929 |
| Middlesex | Raw: 8 yearly sheets, 62 columns each | 111,602 | 101,961 |
| Essex | Raw: filed, disposed, bail (2017-2025) | 92,010 | 84,949 |
| Hampden | Raw: filed, disposed, bail (2017-2025) | 87,383 | 72,161 |
| Plymouth | Client's processed charges file plus extras file, cross-checked against raw | 52,302 | 50,025 |
| Cape & Islands | Raw: filed, disposed, bail | 42,403 | 36,413 |
| Northwestern | Raw: FILED, DISPOSED, BAIL Excel files | 33,512 | 30,889 |
| Berkshire | Raw: filed, disposed, bail (two sheets each) | 32,262 | 29,788 |
| Norfolk | Raw: one CSV, charges received 2017-2025, 39 fields | 93,295 (2017-2025) | charge-level only |

For all datasets: labeled classes and number of labels are N/A (no classification task). Berkshire and Cape & Islands count all criminal case units, while the other counties drop cases with only minor motor-vehicle charges, so volumes are not directly comparable.

*Collection Process*

* What mechanisms or procedures were used to collect the data (e.g., API, artificially generated, crowdsourced \- paid, crowdsourced \- volunteer, scraped or crawled, survey, forms, or polls, taken from other existing datasets, provided by the client, etc)? How were these mechanisms or procedures validated?
  * Provided by the client, who obtained it through public records requests to each DA office. We validated processed files against raw DA files in the cross-check notebooks.
* If the dataset is a sample from a larger set, what was the sampling strategy (e.g., deterministic, probabilistic with specific sampling probabilities)?
  * Deterministic: all cases in the released extract with a filing year of 2017 to 2024, excluding motor-vehicle-only cases.
* Over what timeframe was the data collected? Does this timeframe match the creation timeframe of the data associated with the instances (e.g., recent crawl of old news articles)? If not, please describe the timeframe in which the data associated with the instances was created.
  * Extracts generally cover 2017 to 2025 (some go back to 2014 or 2015). Each DA office released its extract to MPDP at a different time in response to separate public records requests.

*Preprocessing/cleaning/labeling*

* Was any preprocessing/cleaning/labeling of the data done (e.g., discretization or bucketing, tokenization, part-of-speech tagging, SIFT feature extraction, removal of instances, processing of missing values)? If so, please provide a description. If not, you may skip the remaining questions in this section.
  * Yes. Column names mapped to shared names; dispositions mapped to shared buckets (Trial Conviction, Plea, CWOF, Diversion, Acquittal, Dismissal, Other, Unknown, Pending); charges rolled up to cases by most serious charge; motor-vehicle-only cases removed; duplicate rows dropped; invalid dates flagged.
* Were any transformations applied to the data (e.g., cleaning mismatched values, cleaning missing values, converting data types, data aggregation, dimensionality reduction, joining input sources, redaction or anonymization, etc.)? If so, please provide a description.
  * Joining filed, disposed and bail files per county; aggregation to case level; date parsing and fixing swapped dates; joining annual population for per-capita rates. The chatbot uses only aggregated summary tables, not row-level data.
* Was the "raw" data saved in addition to the preprocessed/cleaned/labeled data (e.g., to support unanticipated future uses)? If so, please provide a link or other access point to the "raw" data, this could be a link to a folder in your GitHub Repo, Spark\! owned Google Drive Folder for this project, or a path on the SCC, etc.
  * Yes. Raw files: https://drive.google.com/drive/folders/1PbNgwtEykh0Kj_AcsX2J_GUFHoskQRGi
* Is the code that was used to preprocess/clean the data available? If so, please provide a link to it (e.g., EDA notebook/EDA script in the GitHub repository).
  * Yes, Part A of each county notebook under https://github.com/BU-Spark/ds-prosecutor-explorer/tree/dev/fa26 and the shared `county_analysis_template.ipynb`.

*Uses*

* What tasks has the dataset been used for so far? Please provide a description.
  * Standardized descriptive analysis of eight questions in nine counties, six Norfolk-specific client questions with an HTML dashboard, and a Norfolk County chatbot (https://norfolk-chatbot.streamlit.app, password protected) that answers only from 12 aggregate summary charts, evaluated with a 17-question test set.
* What (other) tasks or applications could the dataset be used for?
  * Cross-county comparison dashboards, trend monitoring as new extracts arrive, chatbots for other counties.
* Is there anything about the composition of the dataset or the way it was collected and preprocessed/cleaned/labeled that might impact future uses?
  * Each county uses its own codes, so any new analysis must go through the mapping step in the template. High missingness in race, bail and sentence fields limits disparity analysis in several counties.
* Are there tasks for which the dataset should not be used? If so, please provide a description.
  * Identifying or profiling individual defendants. Drawing causal conclusions: Q7 and Q8 describe differences in recorded outcomes and do not control for evidence strength, victim cooperation, charging decisions or defense representation. Declination (referrals never filed) and victim characteristics are not in any extract.

*Distribution*

* Based on discussions with the client, what access type should this dataset be given (eg., Internal (Restricted), External Open Access, Other)?
  * Internal (Restricted) for row-level records, since they describe individual defendants. Aggregated results and figures can be shared openly. (Pending final confirmation from the client.)

*Maintenance*

* If others want to extend/augment/build on/contribute to the dataset, is there a mechanism for them to do so? If so, please provide a description or a link to the code.
  * Add a new county by copying `county_analysis_template.ipynb`, mapping its columns and dispositions, and running all cells. See the repo README handoff notes.

*Other*

* Is there any other additional information that you would like to provide that has not already been covered in other sections?
  * None.
