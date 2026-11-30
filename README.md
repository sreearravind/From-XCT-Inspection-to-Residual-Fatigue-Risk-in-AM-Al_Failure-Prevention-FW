# From XCT Inspection to Residual Fatigue Risk in Additively Manufactured Aluminium

**Computational supplementary material for anonymous peer review.**

This repository contains the self-contained `JFAP_Anonymous_Reviewer_S1.zip`, a computational package with six Python analyses supporting the numerical illustrations in Sections 4–4.4 of the associated Technical Note.

## Reproduce the calculations

1. Download and extract `JFAP_Anonymous_Reviewer_S1.zip`.
2. Open a terminal in the extracted directory.
3. Run:

```bash
python -m pip install -r requirements.txt
python run_all.py
```

On Windows, `py` may replace `python`. The runner executes the six scripts from `scripts/`, generates files in `results/`, and writes execution logs to `logs/`.

## Contents

- `scripts/`: Six executable numerical demonstrations for the screening benchmark, POD and sizing sensitivity, scan-state and false-indication sensitivity, scenario variability, two-zone mechanics, and literature-informed AlSi10Mg crack extension.
- `results/`: Computed tabular results and Figure 2 in PNG and PDF formats.
- `logs/`: Execution outputs for the six calculations.
- `parameter_provenance.csv`: Parameter sources and explicit modelling assumptions.
- `requirements.txt`: Pinned dependencies for the verified Python environment.
- `run_all.py`: Single-command execution runner.

## Interpretation

No original XCT or fatigue measurements were generated. The numerical results use synthetic defect populations, assumed inspection and mechanical conditions, and selected literature-derived parameters. They demonstrate internal numerical reproducibility; they do not establish independent experimental validation, industrial fatigue qualification, or component-release criteria. The 1 mm crack-extension endpoint in Section 4.4 is not final component fracture. Scenario quantiles in Section 4.2 are not fitted confidence intervals.

This anonymous-review copy deliberately excludes identifiable author metadata, historical revision notes, and links to author-owned repositories. Published research papers are cited by author because they are external source literature; the associated PDFs and figures are not redistributed here.
