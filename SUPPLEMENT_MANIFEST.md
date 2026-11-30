# Supplementary File S1 — contents and reproducibility manifest

| Manuscript location | Script in extracted ZIP | Principal output | Evidence classification |
|---|---|---|---|
| Sec. 4.1 | `scripts/jfap_task1b_benchmark.py` | `logs/jfap_task1b_benchmark.log` | Synthetic input assumptions |
| Sec. 4 and Fig. 2 | `scripts/JFAP_Task2_Inspection_Model_Sensitivity.py` | `results/JFAP_Task2_Sensitivity_Table.csv`, Fig. 2 | Published `a50`; assumed POD width and sizing law |
| Sec. 4.1 | `scripts/JFAP_Task3_Inspection_Scope_and_Correlation.py` | `results/JFAP_Task3_Shared_Inspection_Sensitivity.csv` | Assumed common scan states and false calls |
| Sec. 4.2 | `scripts/JFAP_Task4_Uncertainty_Stress_Test.py` | `results/JFAP_Task4_Uncertainty_Scenarios.csv` | Assumed ranges, NOT statistical confidence intervals |
| Sec. 4.3 | `scripts/JFAP_Task5_Two_Zone_Physics_Benchmark.py` | `logs/JFAP_Task5_Two_Zone_Physics_Benchmark.log` | Synthetic stress and crack-growth conditions |
| Sec. 4.4 | `scripts/JFAP_Task6_AlSi10Mg_Threshold_Bridged.py` | `results/JFAP_Task6_Threshold_Bridged_Results.csv` | Literature Paris parameters plus assumed near-threshold bridge and 1 mm endpoint |

Run `python run_all.py` from the extracted supplementary ZIP root. The external published XCT and fatigue raw datasets are not included. Figure 3 contains published imagery and is not included in the code archive.
