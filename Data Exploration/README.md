# Data exploration: eICU demo

`00_data_exploration.ipynb` describes the eICU demo data. Its output supports the fairness, privacy and generalisation limits discussed in the report. It does not train or test a prediction model.

## Run it

1. Download the data as described in [`Data/README.md`](../Data/README.md).
2. Install the packages from the repository root: `pip install -r requirements.txt`
3. Open the notebook with `jupyter lab` and run all cells.

The notebook reads from `../Data`. It prints its results and writes no files.

## What it shows

| Section | Question | Result |
| --- | --- | --- |
| Demographics | Who is in the data? | 79.8% Caucasian, 9.2% African American, 4.6% Hispanic, 1.2% Asian |
| Mortality by region | Do settings differ? | In-hospital mortality from 7.2% (Midwest) to 11.9% (Northeast) |
| Small groups | Is re-identification a risk? | No hospital has fewer than 10 stays in the demo |
| General limits | Where might results not transfer? | All hospitals are in the United States |
| Outcome prevalence | How common is the outcome? | 8.4% in-hospital mortality overall |

Each row of the `patient` table is one ICU stay, so these figures count stays rather than unique people.
