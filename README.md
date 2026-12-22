# Phase 8: the rest of HADES on the network study

Phase 7 ran one Strategus study on two synthetic OMOP databases, CMS DE-SynPUF
(claims) and Synthea (EHR), using at least one package from every HADES area.
Phase 8 adds every remaining HADES package that can run on this cluster, on the
same databases, cohorts and question: lisinopril vs amlodipine new users, with
MI, CKD, ischemic heart disease and hyperkalemia as outcomes and 82 negative
controls.

With Phase 8, the project uses **33 of the 35 HADES packages**. The two left out
need servers the project does not have:

- **ROhdsiWebApi** needs an ATLAS/WebAPI server;
- **OhdsiSharing** needs a collaborator's SFTP server.

All data are synthetic. The aim is to show each method working end to end, not
to produce clinical findings.

---

## 1. Aims

1. **Characterization:** describe how antihypertensive treatment changes over
   time after a hypertension diagnosis (TreatmentPatterns).
2. **Phenotype evaluation:** estimate the sensitivity, specificity and positive
   predictive value of the study's MI definition and of the OHDSI
   PhenotypeLibrary's acute MI definition, without chart review (PheValuator).
   Then look at individual MI patients the way a reviewer would (CohortExplorer,
   Keeper).
3. **Estimation:** add a third self-controlled design (SelfControlledCohort)
   with its own empirical calibration.
4. **Prediction:** compare several model types on the same prediction problem:
   - LASSO, gradient boosting, iterative hard thresholding and broken adaptive
     ridge;
   - an ensemble of them;
   - optionally, a deep neural network.
5. **Evidence quality:** measure how well the CohortMethod design recovers known
   effects, by injecting positive controls (MethodEvaluation).
6. **Reporting:** produce forest plots and a full study report from the pooled
   results database (OhdsiReportGenerator).

## 2. What is added, and how

Two kinds of addition:

- **Inside the Phase 7 specification** (the Phase 8 block of `p7_1_spec.R`, on by
  default, `PHASE8=FALSE` to leave out). These run at both sites through
  Strategus, are pooled with everything else and appear in the same viewer.
- **Standalone scripts** (`p8_1`–`p8_5`), for packages without a Strategus
  module. They use the cohorts Phase 7 already generated in each database
  (`work_<db>.net_cohort`).

| HADES area | Package | Where | Design |
|---|---|---|---|
| Characterization | **TreatmentPatterns** | spec (module) | Target: hypertension cohort. Events: lisinopril, amlodipine, hydrochlorothiazide, metoprolol (any use). Eras shorter than 30 days dropped; gaps under 30 days collapsed; overlaps of 30 days or more counted as combination therapy; only changes in treatment kept; up to 5 steps. |
| Cohort evaluation | **PhenotypeLibrary** | spec | Library cohort 71, "acute myocardial infarction with inpatient admission", added as cohort 23 |
| | **PheValuator** | spec (module) | Diagnostic model trained on an "extremely specific" MI cohort (5+ MI codes within a year, cohort 21) against people without any MI code (cohort 22 is the "extremely sensitive" and prevalence cohort). Then evaluates cohort 11 (study MI) and cohort 23 (library MI). |
| | **CohortExplorer** | `p8_3_cohort_review.R` | Shiny app with the full timelines of 25 random MI patients; dates shifted, IDs replaced |
| | **Keeper** | `p8_3_cohort_review.R` | Structured profiles of 20 MI patients: symptoms, alternative diagnoses, drugs, procedures, tests, complications. Concept sets defined by hand and looked up in each vocabulary. |
| Population-level estimation | **SelfControlledCohort** | `p8_1_self_controlled_cohort.R` | Each drug (any use): outcome rate while exposed vs the same length of time before exposure; four outcomes plus 82 negative controls |
| Evidence quality | **EmpiricalCalibration** (explicit) | `p8_1` | Empirical null fitted to the SelfControlledCohort negative controls; calibrated p-values and confidence intervals; null-distribution plots |
| | **MethodEvaluation** | `p8_4_method_evaluation.R` | Positive controls synthesized from the negative controls (true HR 1.5, 2 and 4) for lisinopril new users. Phase 7's matched CohortMethod design run on all controls. Bias, coverage, AUC and type 1/2 error, before and after calibration. |
| Patient-level prediction | **PatientLevelPrediction**: gradient boosting | spec | Added to the LASSO model of Phase 7 |
| | **IterativeHardThresholding** | spec (through PLP) | L0-penalised logistic regression: the best 10 covariates, chosen by BIC |
| | **BrokenAdaptiveRidge** | spec (through PLP) | Approximate L0 regression by iterated adaptive ridge |
| | **EnsemblePatientLevelPrediction** | `p8_2_prediction_extras.R` | LASSO, gradient boosting and IHT; models with cross-validated AUROC above 0.55 kept and weighted by it (fusion ensemble) |
| | **DeepPatientLevelPrediction** | `p8_2` (`DEEP=TRUE`) | Residual network (ResNet) in PyTorch, CPU by default |
| Supporting | **OhdsiReportGenerator** | `p8_5_report.R` | Forest plots of each database and the meta-analysis; full HTML report where Quarto is available |
| | **OhdsiShinyAppBuilder**, **OhdsiShinyModules** | `p7_5_view_results.R` | Viewer for all Phase 7 and 8 module results |

The prediction problem is the same throughout: people with hypertension, MI
within 3 years, 75/25 train/test split, 3-fold cross-validation and the same
covariates. That makes the models directly comparable.

## 3. Files

| File | Role |
|---|---|
| `p7_1_spec.R` (Phase 8 block) | Extra cohorts (9, 10, 21, 22, 23), TreatmentPatterns and PheValuator modules, three extra prediction models |
| `p7_common.R` | Adds the hydrochlorothiazide and metoprolol concepts and the Phase 8 cohort IDs |
| `p8_1_self_controlled_cohort.R` | SelfControlledCohort with explicit empirical calibration |
| `p8_2_prediction_extras.R` | Ensemble and optional deep learning models |
| `p8_3_cohort_review.R` | CohortExplorer app and Keeper profiles |
| `p8_4_method_evaluation.R` | MethodEvaluation with injected positive controls |
| `p8_5_report.R` | Forest plots and full HTML report |
| `install_packages.R` | Adds the Phase 8 packages |
| `P8_HADES_COMPLETE.md` | The map of all 35 HADES packages, and the run order |

The Word file for each script explains it step by step.

## 4. Run order (after Phase 7)

```bash
cd ohdsi && conda activate omop
Rscript install_packages.R                 # login node
Rscript p7_1_spec.R                        # rebuild the specification with the Phase 8 block

M=CohortGeneratorModule:TreatmentPatternsModule:PheValuatorModule:PatientLevelPredictionModule
for DB in synpuf synthea; do
  sbatch --export=ALL,DB=$DB,MODULES=$M --time=24:00:00 --mem=64G --cpus-per-task=8 run_r.slurm p7_2_execute.R
  sbatch --export=ALL,DB=$DB run_r.slurm p8_1_self_controlled_cohort.R
  sbatch --export=ALL,DB=$DB --mem=64G --cpus-per-task=8 --time=12:00:00 run_r.slurm p8_2_prediction_extras.R
  sbatch --export=ALL,DB=$DB run_r.slurm p8_3_cohort_review.R
done
sbatch --export=ALL,DB=synpuf --mem=64G --cpus-per-task=8 --time=24:00:00 run_r.slurm p8_4_method_evaluation.R
sbatch --export=ALL,DBS=synpuf:synthea,RESET=TRUE run_r.slurm p7_3_synthesize.R
sbatch run_r.slurm p8_5_report.R
```

## 5. Where the results will be

```
ohdsi/ohdsi_output/network/
  <db>/results_folder/TreatmentPatternsModule/, PheValuatorModule/, PatientLevelPredictionModule/
  <db>/p8_self_controlled_cohort/   scc_estimates_calibrated.csv, null_distribution_*.png
  <db>/p8_prediction/               ensemble/, deep/, ensemble_performance.csv
  <db>/p8_cohort_review/            cohort_explorer/ (Shiny app), keeper_mi_profiles.csv
  synpuf/p8_method_evaluation/      metrics.csv, coverage_*.png, roc.png
  report/                           forest_analysis*.png, HTML report
```

The module results are also uploaded to `study_results` with the Phase 7 results.

## 6. How to read the results on synthetic data

- **TreatmentPatterns:** SynPUF's refill-based sequences look realistic.
  Synthea's follow its treatment rules.
- **PheValuator:** sensitivity and PPV describe how the data were generated,
  not real coding practice. In SynPUF, 85% of visits have no visit type, and
  PheValuator only samples visits of known types.
- **Prediction:** compare models within a database on the test AUROC and
  calibration. Phase 7's LASSO reached an AUC of about 0.74 in Synthea and 0.61
  in SynPUF.
- **SelfControlledCohort and MethodEvaluation:** estimates near 1 are expected.
  What matters is whether the calibrated intervals reach nominal coverage
  (about 95%) on the injected signals.
- **CohortExplorer and Keeper** produce patient-level output. That is acceptable
  for synthetic data only. With real data it must stay inside the approved
  environment.

## 7. Strengths

- Each package is used on a real analytic task within one coherent study,
  not as a standalone demo.
- Three self-controlled and comparative designs on the same question:
  CohortMethod, SCCS and the self-controlled cohort.
- Phenotype evaluation two ways: a probabilistic method (PheValuator) and
  structured case review (Keeper, CohortExplorer).
- Prediction models compared on an identical problem, from sparse regression
  to ensembles and deep learning.
- Method performance measured with injected positive controls, not assumed.

## 8. Limitations

- **Synthetic data:** the results describe the simulators, not real practice.
- **PheValuator needs several hundred** extremely specific cases. It may stop
  on the smaller database.
- **Deep learning runs on CPU by default.** A GPU node would be faster.
- **MethodEvaluation needs at least 25 events** per control to inject signals,
  so it runs on SynPUF only.
- **ROhdsiWebApi and OhdsiSharing are not used:** they need an ATLAS/WebAPI
  server and a partner's SFTP server.
