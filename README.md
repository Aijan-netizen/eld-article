# ELD compliance and data-quality analysis

Code for the article *ELD Compliance and Data Quality in U.S. Trucking: Challenges and Improvement Strategies*
(A. Tilekova, Ala-Too International University, 2026).

The code parses standard FMCSA ELD output files (49 CFR Part 395, Subpart B, Appendix A, data-transfer format),
anonymises them, computes rule-based data-quality checks and record-integrity indicators, and produces the
figures and tables of the article.

**No data are included.** The ELD files describe real drivers and are not public. The anonymised tables are
available from the author on reasonable request under a data-use agreement. The pseudonym key is never
written to the output folder and must never be committed (see `.gitignore`).

## Requirements

Python 3.10 or later and the packages in `requirements.txt`:

```
pip install -r requirements.txt
```

`parse_logreport.py` also needs `pdftotext` (poppler-utils).

## Pipeline

| Step | Script | What it does |
|---|---|---|
| 1 | `src/eld_build_dataset.py <raw_dir> <dataset_dir> --key-out <key.json>` | Finds ELD output files by their header (not by name), parses all sections (header, users, vehicles, events, annotations, certifications, malfunctions and diagnostics, login/logout, engine power, unidentified driving), removes duplicate events from overlapping exports, assigns pseudonyms, rounds coordinates to 0.1 degree and masks reference numbers. |
| 2 | `src/eld_supplementary.py <raw_dir> <dataset_dir> --key <key.json>` | Builds the supplementary tables (IFTA mileage, idling, diagnostic reports, coded roadside inspections, certification lag, record-integrity indicators, document inventory). |
| 3 | `src/parse_logreport.py <file.pdf> ...` | Parses printed "Driver Logs Report" PDFs into event rows (used for the four versions of one log). |
| 4 | `src/eld_quality_checks.py <dataset_dir>` | Eleven rule-based checks per driver (found / opportunities). Definitions are written to `quality_check_definitions.csv`. |
| 5 | `src/eld_robustness.py <dataset_dir>` | Per-driver dispersion of the main checks, null calibration of the timestamp-regularity ratio (10,000 uniform simulations per driver, fixed seed) and sensitivity of the location-jump check to coordinate rounding. |
| 6 | `src/eld_figures.py <dataset_dir> <fig_dir>` | Figures 1 to 9 of the article. |
| 7 | `src/build_package.py <dataset_dir> <package_dir>` | Data dictionary and Excel workbook of the anonymised dataset. |
| 8 | `article/build_article.py <fig_dir> <out.docx> <dataset_dir>` | Article text and tables (Word). |
| 9 | `article/build_teacher_template.py article/build_article.py article/references_teacher.bib <fig_dir> <out_dir>` | LaTeX/Overleaf version of the article (compile with pdflatex, bibtex, pdflatex, pdflatex). |

Run every script with `python3 -I` from a folder that contains only your own code.

## Indicators

* **Sequence-identifier gaps:** identifiers missing from the continuous range of an export.
* **Edit-origin share:** share of duty-status records with record origin 2 (driver entered or edited).
* **Timestamp regularity:** share of events on the most frequent seconds value divided by 1/60, compared with
  the 99th percentile and maximum of 10,000 simulated uniform sequences of the same length.

## Licence

MIT, see `LICENSE`. Please cite the article if you use the code (`CITATION.cff`).
