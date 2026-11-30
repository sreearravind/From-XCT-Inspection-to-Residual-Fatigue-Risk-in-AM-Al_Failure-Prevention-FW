# From XCT Inspection to Residual Fatigue Risk in Additively Manufactured Aluminium

**Computational supplement for:** *From XCT Inspection to Residual Fatigue Risk in Additively Manufactured Aluminium: A Failure-Prevention Framework* (JFAP Technical Note manuscript).

This repository contains synthetic and literature-informed calculations investigating the probability that a component passes an XCT reported-size screening rule and the modelled fatigue risk conditional on first-pass acceptance.

## Scope and important limitations

The repository **does not contain new experimental XCT or fatigue-test data**. The simulated outputs depend on stated, sometimes deliberately hypothetical, defect-population, inspection, and crack-growth assumptions. The examples are **not** component-specific XCT calibrations, verified component fracture predictions, or industrial release criteria. The published AlSi10Mg and Scalmalloy articles are cited as source literature, not reproduced as raw datasets.

## Reproduce the numerical demonstrations

The self-contained package `JFAP_Task8_Reproducibility_Supplement_v1.zip` is available in this repository. Download and extract that ZIP, then open a terminal in the extracted folder:

```bash
python -m pip install -r requirements.txt
python run_all.py
```

On Windows, `py` can replace `python`. The code writes synthetic numerical outputs to `results/` and execution logs to `logs/`. The included package `README.md` maps each script to Sections 4–4.4 and Figure 2 and describes its calibration limitations.

## What's in the repository?

- `jfap_task1b_benchmark.py`: ideal/POD-only/sizing-aware benchmark.
- `JFAP_Task2_Inspection_Model_Sensitivity.py`: size-dependent POD and sizing sensitivity; Figure 2.
- `JFAP_Task3_Inspection_Scope_and_Correlation.py`: common scan-state and extra rejection burdens.
- `JFAP_Task4_Uncertainty_Stress_Test.py`: 1,024 assumed-parameter scenarios, **not** confidence intervals.
- `JFAP_Task5_Two_Zone_Physics_Benchmark.py`: assumed local-stress two-zone sensitivity.
- `JFAP_Task6_AlSi10Mg_Threshold_Bridged.py`: literature-informed crack extension to an **assumed 1 mm endpoint**, not measured fracture.
- `JFAP_Task8_Reproducibility_Supplement_v1.zip`: portable, independently executable release package.
- `parameter_provenance.csv`: origin of literature parameters versus assumed inputs.

Historical `JFAP_Task*_Revision_Guide.md` files represent the manuscript development process and are **not** research measurements or calibration datasets. For reproduction, use the packaged scripts and results.

## Provenance

Selected literature inputs are cited in `parameter_provenance.csv`; the other numerical parameters are expressly labelled as assumptions. See `CITATION.cff` for a software citation. After final checks, archive a tagged GitHub release (for example using Zenodo) so the journal can cite a fixed version rather than a changing branch.

## Rights and source literature

External journal PDFs and published photographic/SEM figures are not redistributed by this repository. Any software licence should be chosen and added by the repository owner after reviewing permissions and third-party dependencies.
