# Fixing 17 issues in published tools cut a nanopore MAG pipeline from 51 hours to 12

Repository for the Cryomics Lab report at https://cryomics.org/reports/mag-it-faster/.

The report is a short account of the preprint

> Collins RE (2026). MAG It Faster: Bioinformatics Pipeline Efficiencies Attained Through AI-Assisted Coding.
> Zenodo. https://doi.org/10.5281/zenodo.23899212

It has no analysis code of its own. Every number in it is transcribed from the preprint's text and tables, so
this repository holds a backup of the whole report and a record of where each number came from.

## What is here

| Path | What it is |
|---|---|
| `report/index.html` | the report as built for the site (text, figure code, references) |
| `report/report.json` | its metadata: title, authors, status, AI disclosure, links |
| `report/data/*.csv` | the numbers the three figures load |
| `report/img/thumb.png` | the thumbnail used on the reports index |

`report/` is a copy of `site/reports/mag-it-faster/` in the site's repository
(Cryomics-Lab/cryomics-org, private). The page needs the site's shared `/assets/css/style.css`,
`/assets/css/report.css` and `/assets/js/report.js` to render, so open it on cryomics.org, not from this folder.

## Where the numbers came from

| File | Figure | Source in the preprint |
|---|---|---|
| `stages.csv` | Figure 1, wall time per pipeline stage | full dataset: Table 3 and section 3.3; small subset: Table S1 |
| `totals.csv` | Figure 1, end-to-end times | section 3.2 (full dataset) and Table S1 (small subset) |
| `edge_init.csv` | Figure 2, Flye edge initialisation against graph size | Table 3, Table S1 and sections 3.3–3.4 (this benchmark); Table 1, fix F1 (measurements made for the upstream pull request) |
| `fixes.csv` | Figure 3, the 17 fixes by root cause | Table 1 and section 3.1 |

Each row of `stages.csv`, `totals.csv` and `edge_init.csv` names its source in a `source` column. In
`fixes.csv`, `outcome` groups the upstream status on 2 November 2026 into three classes: `released` (merged
and released), `waiting` (an open issue or pull request with no maintainer response) and `unreported`.

The benchmark behind the preprint (scripts, Nextflow traces and outputs, 347 GB) is not in this repository; it
is available from the author on request. The fixes themselves are in public forks:
[Flye](https://github.com/rec3141/Flye), [metaMDBG](https://github.com/rec3141/metaMDBG) and
[LorBin](https://github.com/rec3141/LorBin); the pipeline is [danaSeq](https://github.com/rec3141/danaSeq).

## Keeping the backup current

After any change to the report in the site repository, rebuild it and copy the folder here:

```bash
python3 tools/build_reports.py                                   # in the site repository
rsync -a --delete site/reports/mag-it-faster/ ../reports-mag-it-faster/report/
```

then commit and push. The rule is in https://cryomics.org/reports/AGENTS.md (Workflow, step 2).

## Licence

The report (everything under `report/`) is released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), as stated on the page. Anything else in this
repository is under the MIT licence in `LICENSE`.
