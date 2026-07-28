# Mechanistic Interpretability for Bias Detection and Mitigation

[![Project page](https://img.shields.io/badge/Project-Page-0076BA?style=flat-square&logo=githubpages&logoColor=white)](https://media-bias-group.github.io/mechanistic-interpretability-bias-slr-data/)
[![Data workbook](https://img.shields.io/badge/Data-XLSX-00AB8E?style=flat-square&logo=libreofficecalc&logoColor=white)](data/SLR_screening_and_extraction.xlsx)
[![Zenodo DOI pending](https://img.shields.io/badge/DOI-Zenodo%20pending-FEAE00?style=flat-square&logo=zenodo&logoColor=white)](https://github.com/Media-Bias-Group/mechanistic-interpretability-bias-slr-data/releases)
<!-- After deposit, replace the pending badge with:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.RECORD_ID.svg)](https://doi.org/10.5281/zenodo.RECORD_ID)
-->

Cleaned screening and extraction data for *Mechanistic Interpretability for Bias Detection and Mitigation in Language, Vision-Language, and Text-to-Image Models: A Systematic Review*.

The release is intentionally minimal. It contains the screening decisions, outlet-ranking decisions, quality assessment, and structured paper-level extraction data needed to audit the review corpus. It does not contain manuscript drafts, PDFs, raw database exports, internal comments, or unrelated working files.

## Project page

The project page is stored in [`docs/`](docs/) so the data and website can be maintained in one repository. Its deployment URL is:

<https://media-bias-group.github.io/mechanistic-interpretability-bias-slr-data/>

GitHub Pages should publish from the `main` branch and `/docs` folder. Because the organization currently uses GitHub Free, Pages can be enabled after this repository is made public; private-repository Pages requires a paid organization plan.

## Data

[`data/SLR_screening_and_extraction.xlsx`](data/SLR_screening_and_extraction.xlsx) contains five color-coded worksheets:

| Worksheet | Records | Scope |
|---|---:|---|
| `Database Eligibility` | 605 | Database-route records screened against the eligibility criteria; 155 were marked eligible. |
| `Database Ranking` | 155 | Eligible database-route records assessed against the Q1 journal or A*/A conference outlet rule. Eighty passed; 51 distinct records advanced to quality assessment after 25 full-text eligibility exclusions and four duplicate-version consolidations. |
| `Database Extraction` | 51 | Full-text quality assessment and extraction: 46 retained studies and five studies excluded at scores of five or lower. |
| `Snowball Eligibility` | 115 | Citation-linked records screened separately. Twenty-five were eligible, including one database-route duplicate; 24 advanced to quality assessment. |
| `Snowball Extraction` | 24 | Deduplicated full-text quality assessment and extraction: 23 retained studies and one study excluded with a QA score of five. |

The final synthesis corpus contains **69 studies: 46 from database search and 23 from snowballing**. Snowballed papers were not subjected to outlet-rank filtering, following the review methodology.

## Provenance

The five publication sheets are generated from the review team's authoritative working workbook, `SLR_Paper_Screening_schema_v2.xlsx`. Record inclusion, ordering, eligibility flags, outlet decisions, QA dimensions, QA scores, and structured extraction codes are selected from that source. The public workbook stores the source file's SHA-256 checksum in its document metadata.

The database-route transition from outlet ranking to quality assessment is represented explicitly in `Database Ranking`:

- 155 records were ranked;
- 80 passed the outlet criterion;
- 25 were excluded during subsequent full-text eligibility reassessment;
- four duplicate publication versions were consolidated; and
- 51 distinct records advanced to quality assessment.

Please note that the PRISMA diagram uses compressed, order-independent accounting: it omits the internal 605-record workbook checkpoint, counts four later-identified publication duplicates under duplicate removal and 25 later full-text exclusions under eligibility removal, and therefore preserves the final route totals even though its intermediate stage totals differ from the worksheet row counts.

## Quality assessment

Each full-text paper was scored from 0 to 2 on five dimensions:

1. mechanistic specificity;
2. causal or intervention validation;
3. bias/fairness evaluation adequacy;
4. reproducibility and reporting adequacy; and
5. bias/fairness centrality.

The maximum score is 10. Papers scoring **6 or higher** were retained for synthesis; papers scoring **5 or lower** were excluded.

The `Included?` field preserves the review-management labels `include`, `borderline`, and `exclude`. Both `include` and `borderline` records with QA scores of at least 6 belong to the retained corpus.

## Release cleaning

The workbook is a publication copy derived from the working review workbook. Cleaning was limited to presentation and release safety:

- database and snowballing provenance were separated;
- imported abstracts and internal timestamps were omitted;
- threaded comments, informal screening notes, internal RQ notes, paper-card prose, raw/free-text extraction fields, and legacy helper columns were omitted;
- structured disposition columns were derived from the recorded source decisions to make route transitions auditable;
- obvious encoding artifacts and stray editorial markers were corrected;
- raw links were reduced to one canonical record URL, preferring DOI links;
- formula-derived flags were resolved to portable values;
- the database-ranking eligibility flag was recomputed from the recorded outlet-rank decision and screening fields, correcting a working-sheet formula reference error.

No include/exclude decision, QA dimension, QA score, or structured analytical code was changed during release cleaning.

## Temporary citation

The manuscript does not yet have a final archival record. Until it does, use the temporary BibTeX entry in [`CITATION.bib`](CITATION.bib). Replace it with the publisher or preprint citation when that record is available.

## Zenodo preparation

Zenodo metadata is prepared in [`.zenodo.json`](.zenodo.json). After enabling this repository in the Zenodo GitHub integration and creating the first GitHub release, replace the pending badge above with the DOI badge supplied by Zenodo.

The data license is intentionally not declared here until the release terms are confirmed.
