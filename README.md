# Student Segmentation for Personalized Learning

Leakage aware unsupervised analysis of data from the Open University Learning Analytics Dataset (OULAD). Temporal checking and construction of profiles to enable early intervention.

## Overview

Education professionals wish to recognise students that may require additional support – prior to the conclusion of a course. Here we assess if student engagement and submission behaviours in the first eight weeks of study can be used to construct informative student profiles.

Analysis is undertaken from the start of day 56. Segmentations are used to inform manual education support rather than for automatic assessment and determination of students at risk of not succeeding.

## Dataset

| Attribute                                        |      Value |
| ------------------------------------------------ | ---------: |
| Student-module-presentation enrolments           |     32,593 |
| Virtual learning environment interaction records | 10,655,280 |
| Course presentations                             |         22 |
| Relational CSV tables                            |          7 |

Source: [Open University Learning Analytics Dataset (OULAD)](https://analyse.kmi.open.ac.uk/open_dataset).

This project pulls all the relational information together to give one line per student-module-presentation. It looks at duplicates, missing registration dates etc and variances in courses.

## Methodology

1. Audit and check data, and determine which students are eligible at which point in time.
2. Use click data (for days 0-55) and eligible student work (before day 56) to create features.
3. Investigate properties of features including inter-relations between features and variation across modules.
4. Pre-process and cluster using early data. Compare different pre-processing approaches using separate ‘internal’ data.
5. Refit using the best approach identified. Assign later, and student independent, data to fixed cluster centres.
6. Assess cluster consistency, effect of pre-processing methods, past student performance and uncertain cluster allocations.

### Experimental design

| Population                | Enrolments | Role                                   |
| ------------------------- | ---------: | -------------------------------------- |
| 2013 training             |     11,425 | EDA, preprocessing and initial fitting |
| 2014B internal validation |      5,521 | Model and feature experiments          |
| Final development         |     17,638 | Refit selected configuration           |
| 2014J holdout             |      7,271 | Frozen-model evaluation                |

The final development set includes eligible earlier learners outside the internal validation subset. Previously observed student IDs and the previously explored AAA-2014J presentation are excluded from the holdout. Random seed: 42.

### Features and leakage controls

| Selected feature  | Interpretation                                 |
| ----------------- | ---------------------------------------------- |
| `weeks_ratio`     | Share of active course weeks                   |
| `click_intensity` | Clicks per active day (log-transformed)        |
| `late_share`      | Share of clicks occurring in weeks 5–8         |
| `submission_rate` | Completion of coursework due before the cutoff |

The missing coursework opportunity is handled via training fitted median imputation and then standardised. Sensitivity analysis looks at other representations and transforms.

The final outcome, future interaction, future submission and assessment mark is not part of the cluster input. The timestamp of the mark-release is unknown so the actual mark is used for profiling.

## Results

### Learner personas on the holdout population

| Persona                                 | Enrolments | Later non-pass rate | Suggested support                          |
| --------------------------------------- | ---------: | ------------------: | ------------------------------------------ |
| Regular learners                        |      5,600 |               29.2% | Routine academic monitoring                |
| Intermittent / recently active learners |        919 |               42.9% | Reinforce recent engagement and continuity |
| Low-activity learners                   |        752 |               83.9% | Prioritize supportive outreach             |

Non-pass combines failure and withdrawal. These observed group rates are not calibrated individual predictions.

### Baseline versus selected model

| Holdout metric                                     | Two-feature baseline | Temporal feature model |
| -------------------------------------------------- | -------------------: | ---------------------: |
| Clusters                                           |                    2 |                      3 |
| Silhouette                                         |                0.653 |                  0.365 |
| Davies–Bouldin                                     |                0.807 |                  1.236 |
| Later non-pass outcomes captured by priority group |                25.5% |                  23.7% |

The baseline is a reasonable option for binary outreach prioritisation. The richer model does have another behavioural profile but the benefit of this additional intervention is unknown. The geometric metrics do not demonstrate that the model is better.

### Robustness and failure analysis

- Mean resampling agreement (ARI) was 0.972. The ARI for K-means vs Ward’s hierarchical was 0.693. The deduped feature set had an ARI of 0.977. There were 6.7% ambiguous centroids in the holdout. Regular does not equal mastered (29.2% of the regular holdout did not pass).

- The experiments looked at number of clusters, feature selection, scaling, log transforms, imputation and module aware normalisation and earlier intervention windows.

## Limitations

- Rather than undertaking an intervention study, we undertook further investigations following initial ‘hold out’ testing (without re-picking a ‘frozen’ version of the model).
- Course provision (and late enrolment) can affect group allocation.
- Neither off-line analysis nor past data are available.
- Stability does not imply that something is right – nor does it prove that interventions are effective.
- Results from one school may not be applicable to other schools.

## Repository structure

```text
student-segmentation-oulad/
├── README.md
├── requirements.txt
├── .gitignore
├── N3_Student_Segmentation.ipynb
└── N3_Final_Report.docx
```

## Reproduce the analysis

1. Clone this repository and open a terminal in its root directory.
2. Create a Python virtual environment (the saved run used Python 3.13.13).
3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Download the 7 initial OULAD CSVs (from the data source given above) and either store in a folder called vle_dataset_csv (alongside this notebook) or zip them into a file called `vle_dataset_csv.zip.` Maintain the original CSV file names.
5. Launch Jupyter from the repository root:

   ```bash
   jupyter notebook N3_Student_Segmentation.ipynb
   ```

6. Restart the kernel and run all cells. Loading over ten million interaction records requires sufficient memory. The notebook retains saved outputs for inspection without rerunning it.

The raw dataset is not distributed in this repository. The notebook and report are preserved from the academic submission.

## References

- Kuzilek, J., Hlosta, M. & Zdrahal, Z. (2017). Open University Learning Analytics Dataset.
- [Scikit-learn documentation](https://scikit-learn.org/stable/).

## Project context

Advanced Apex Project – dealt with analysing data, creating features, and undertaking and reproducing experiments. Note that this was not a live system.
