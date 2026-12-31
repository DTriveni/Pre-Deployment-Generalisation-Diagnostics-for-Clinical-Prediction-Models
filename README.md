# Pre-Deployment Diagnostics for Clinical Prediction Models

**Can we tell, before a clinical prediction model is deployed, whether it is likely to fail on a new group of patients?**

Clinical models often perform well where they were developed and then fail elsewhere. In one landmark study, schizophrenia treatment models averaged 0.72 balanced accuracy within the trial they were built on and 0.54 on independent trials, close to chance ([Chekroud et al., 2024](https://doi.org/10.1126/science.adg8538)). There are good tools for explaining such failures afterwards, but few for predicting them.

This project designs a three-stage check that measures how different the new patients are, finds which features can be trusted, and turns both into a deployment recommendation.

*Research portfolio for the Data Science Methods and Practice module, MSc Data Science and AI, University of Bristol, 2026.*

**Read the [full report (PDF)](Pre-Deployment%20%26%20Post-Deployment%20Diagnostic%20Framework.pdf)** · [Presentation](Project%20Presentation.pptx) · [Case study](https://dtriveni.github.io/projects/clinical-ml-generalisation/)

## Project status

This is a **research design**. The table shows what exists today.

| Part | Status |
| --- | --- |
| Critical literature review and research gap | Complete |
| Three-stage framework, decision rules and evaluation plan | Complete |
| Exploration of the eICU demo data | Complete, in [`Data Exploration/`](Data%20Exploration/) |
| Implementation of the three stages | Not yet in this repository |
| Validation against the baselines | Planned, no results yet |

## The framework

![Flowchart of the pipeline: divergence scoring, then feature stability, then a deployment decision with monitoring](Research%20Evidence/Methodology%20Pipeline/Full_pipeline.png)

### Stage 1: How different are the new patients?

Three measures compare the training and target populations. Earlier work recommends all three without testing which one best predicts a real drop in performance. The plan is to correlate each with observed drops and keep the strongest.

| Measure | Why it is included |
| --- | --- |
| Maximum Mean Discrepancy (MMD) | Makes no assumption about the shape of the data |
| KL divergence | Sensitive to kinds of patients never seen in training |
| Wasserstein distance | Still works when the two populations barely overlap |

### Stage 2: Which features can be trusted?

Each setting, such as a region or hospital, is held out in turn. A model is trained on the others, and permutation importance is measured on the held-out setting. Each feature is then labelled by how consistent its importance is.

| Consistency score | Label |
| --- | --- |
| Above 0.6 | Shift-stable |
| 0.3 to 0.6 | Uncertain |
| Below 0.3 | Shift-sensitive |

This aims for the same goal as causal feature selection, without needing experts to draw a causal graph.

### Stage 3: What should the team do?

| Divergence | Stable features | Recommendation |
| --- | --- | --- |
| Low | Any | Deploy, with quarterly monitoring |
| Moderate | 70% or more | Deploy, with monthly monitoring |
| Moderate | 50% to 70% | Retrain on stable features only |
| Moderate or high | Below 50% | Restrict or do not deploy |
| High | Any | Do not deploy |

After deployment, divergence is measured again on incoming data. Crossing the upper threshold triggers a human review, and balanced accuracy below 0.60 pauses the model. The cut-offs between low, moderate and high divergence still have to be learned from validation data.

## Evaluation plan

The main test is the Spearman correlation between the performance drop predicted in Stage 1 and the drop observed on external data. Secondary measures are balanced accuracy overall and by demographic group, calibration slope, and agreement between predicted and observed feature instability, with a target of at least 70%.

| Baseline | What it tests |
| --- | --- |
| Naive cross-validation | Whether the framework improves on current practice |
| Importance weighting | Whether diagnosing a shift beats correcting for it |
| Random feature subsets | Whether Stage 2 picks better features than chance |

## Data

The project uses the open-access [eICU Collaborative Research Database Demo](https://physionet.org/content/eicu-crd-demo/2.0.1/): 2,520 intensive care stays from 186 US hospitals. Hospitals are grouped into four regions because each contributes few stays. Mortality already differs between regions, from 7.2% in the Midwest to 11.9% in the Northeast.

The data is not stored here. See [`Data/README.md`](Data/README.md) for download steps, tables and licence.

## Run the data exploration

```bash
git clone https://github.com/DTriveni/Pre-Deployment-Generalisation-Diagnostics-for-Clinical-Prediction-Models.git
cd Pre-Deployment-Generalisation-Diagnostics-for-Clinical-Prediction-Models
pip install -r requirements.txt
```

Download the tables into `Data/`, then open `Data Exploration/00_data_exploration.ipynb` in Jupyter and run all cells.

To rebuild the report from source:

```bash
cd "LaTeX Source Folder"
latexmk -pdf main.tex
```

## Repository guide

```text
├── Pre-Deployment & Post-Deployment Diagnostic Framework.pdf    Report
├── Project Presentation.pptx
├── Data/                    How to get the data, and its licence
├── Data Exploration/        Notebook describing the eICU demo
├── Research Evidence/
│   ├── Critical Literature Review/       Notes on 5 clusters of work and 6 key papers
│   ├── Methodology Pipeline/             Diagrams of each stage
│   └── Research Papers_Gap Finding/      Papers and individual analyses
├── Project Planning/        Gantt chart and a 12-week plan for a full study
└── LaTeX Source Folder/     Report source
```

## Ethics

| Risk | Safeguard in the design |
| --- | --- |
| Thresholds learned from a mostly Caucasian population | Report every result by demographic group |
| Re-identification in small hospitals | No statistics for groups under 10, and no linking to other data |
| Treating a recommendation as a certainty | Show the score and its uncertainty, and require a documented human decision |
| Dropping features that matter to one group | Check the effect on each group before removing a feature |

## Limitations

- The framework has not been validated, so its recommendations should not guide real deployments.
- The demo data covers US hospitals only and has limited ethnic diversity.
- Four regions give few rounds for the feature stability test.
- The framework identifies risk. It does not repair a model.

## Corrections to the report

The submitted report is kept as it was. Two details in it are superseded here:

- The report gives 73,718 patients for the full eICU database. [PhysioNet](https://physionet.org/content/eicu-crd/2.0/) lists over 139,000 patients and 200,000 stays.
- The report refers to "Wörheide et al." for the 2021 *GigaScience* paper. Its authors are Dockès, Varoquaux and Poline, as the report's own reference list shows.

## Key references

- Chekroud, A. M. et al. (2024). [Illusory generalizability of clinical prediction models](https://doi.org/10.1126/science.adg8538). *Science*, 383(6679), 164–167.
- Whalen, S. et al. (2022). [Navigating the pitfalls of applying machine learning in genomics](https://doi.org/10.1038/s41576-021-00434-9). *Nature Reviews Genetics*, 23(3), 169–181.
- Dockès, J., Varoquaux, G. and Poline, J.-B. (2021). [Preventing dataset shift from breaking machine-learning biomarkers](https://doi.org/10.1093/gigascience/giab055). *GigaScience*, 10(9), giab055.
- Pavlović, M. et al. (2024). [Improving generalization of machine learning-identified biomarkers using causal modelling](https://doi.org/10.1038/s42256-023-00781-8). *Nature Machine Intelligence*, 6.
- Collins, G. S. et al. (2024). [TRIPOD+AI statement](https://doi.org/10.1136/bmj-2023-078378). *BMJ*, 385, e078378.
- Gretton, A. et al. (2012). A kernel two-sample test. *Journal of Machine Learning Research*, 13, 723–773.
- Ben-David, S. et al. (2010). A theory of learning from different domains. *Machine Learning*, 79, 151–175.

The full list is in [`references.bib`](LaTeX%20Source%20Folder/references.bib).

## Licence

The report, notes and code were produced as university coursework and are shared for academic reference. The papers in `Research Evidence/` belong to their authors and publishers.

## Author

Triveni Dhamdhere · [Portfolio](https://dtriveni.github.io) · [LinkedIn](https://www.linkedin.com/in/triveni-dhamdhere)
