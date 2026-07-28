# Mechanistic Interpretability for Bias and Fairness — SLR Data

This repository contains the cleaned spreadsheet supplement for *Mechanistic Interpretability Methods for Bias Detection & Mitigation in (Vision-)Language Models: A Systematic Literature Review*.

The release is intentionally minimal. It contains the screening decisions, outlet-ranking decisions, quality assessment, and structured paper-level extraction data needed to audit the review corpus. It does not contain manuscript drafts, PDFs, raw database exports, internal comments, or unrelated working files.

## Data

[`data/SLR_screening_and_extraction.xlsx`](data/SLR_screening_and_extraction.xlsx) contains five color-coded worksheets:

| Worksheet | Records | Scope |
|---|---:|---|
| `Database Eligibility` | 605 | Database-route records screened against the eligibility criteria; 155 were marked eligible. |
| `Database Ranking` | 155 | Eligible database-route records assessed against the Q1 journal or A*/A conference outlet rule. |
| `Database Extraction` | 51 | Full-text quality assessment and extraction: 46 retained studies and five studies excluded at scores of five or lower. |
| `Snowball Eligibility` | 115 | Citation-linked records screened separately. Twenty-five were eligible, including one duplicate of a database-route study. |
| `Snowball Extraction` | 24 | Deduplicated full-text quality assessment and extraction: 23 retained studies and one study excluded with a QA score of five. |

The final synthesis corpus contains **69 studies: 46 from database search and 23 from snowballing**. Snowballed papers were not subjected to outlet-rank filtering, following the review methodology.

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
- threaded comments, internal RQ notes, paper-card prose, and legacy helper columns were omitted;
- informal decision notes were rewritten in neutral language without changing decisions;
- obvious encoding artifacts and stray editorial markers were corrected;
- raw links were reduced to one canonical record URL, preferring DOI links;
- formula-derived flags were resolved to portable values; and
- the database-ranking eligibility flag was recomputed from the recorded outlet-rank decision and screening fields, correcting a working-sheet formula reference error.

No include/exclude decision, QA dimension, QA score, or structured analytical code was changed during release cleaning.

## Citation and license

Citation metadata and a release license will be added when the manuscript’s final bibliographic record and repository release terms are confirmed.
