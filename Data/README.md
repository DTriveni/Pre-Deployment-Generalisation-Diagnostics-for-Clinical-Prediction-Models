# Data

The project uses the **eICU Collaborative Research Database Demo, version 2.0.1**, a de-identified, multi-hospital sample of US intensive care stays. The data files are not stored in this repository.

## Get the data

1. Go to [physionet.org/content/eicu-crd-demo/2.0.1](https://physionet.org/content/eicu-crd-demo/2.0.1/). The demo is open access, so no training or application is needed.
2. Download these tables and place them in this `Data` folder. The notebook reads both `.csv` and `.csv.gz`.

| Table | Contents | Use |
| --- | --- | --- |
| `patient` | Demographics, hospital, admission and discharge details. One row per ICU stay | Required |
| `hospital` | Region, number of beds and teaching status | Required |
| `apacheApsVar` | Physiology measurements | Loaded, for later modelling |

The planned evaluation also uses `apachePatientResult`, which holds APACHE mortality predictions and outcomes.

## What the sample contains

| Region | ICU stays | Hospitals | In-hospital mortality |
| --- | ---: | ---: | ---: |
| Midwest | 807 | 62 | 7.2% |
| South | 738 | 54 | 8.5% |
| West | 606 | 39 | 8.3% |
| Northeast | 159 | 13 | 11.9% |

These figures come from the saved output of the [exploration notebook](../Data%20Exploration/00_data_exploration.ipynb). The full table has 2,520 stays from 186 hospitals. The remaining 210 stays belong to hospitals with no region recorded.

## Planned preparation

The report specifies these steps for the modelling stage, which has not been run yet:

1. Join `patient`, `apacheApsVar` and `hospital`, and drop stays with no region.
2. Create a binary mortality outcome from `hospitaldischargestatus`.
3. Recode the age value `> 89` as 90.
4. Fill missing physiology values with the median.
5. Group hospitals into the four regions above.

## Limits

- All hospitals are in the United States.
- Most hospitals contribute few stays, so the analysis works at region level.
- About 80% of stays are for Caucasian patients.

## Licence and citation

The demo is released under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). A copy is in [`LICENSE-eICU-demo.txt`](LICENSE-eICU-demo.txt).

The [full eICU database](https://physionet.org/content/eicu-crd/2.0/) covers more than 200,000 stays by over 139,000 patients at 208 hospitals. It has a separate, restricted licence that requires training and a signed data use agreement. This project does not use it.

- Johnson, A., Pollard, T., Badawi, O. and Raffa, J. (2021). *eICU Collaborative Research Database Demo* (version 2.0.1). PhysioNet. https://doi.org/10.13026/4mxk-na84
- Pollard, T. J. et al. (2018). The eICU Collaborative Research Database, a freely available multi-center database for critical care research. *Scientific Data*, 5, 180178.
