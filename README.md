# Brain volume and dementia in older adults

**Status:** work in progress

## Question
How does brain volume relate to dementia status in adults aged 60–96?

## Data
OASIS longitudinal MRI dataset: 373 MRI visits from 150 adults, labelled
Nondemented, Demented or Converted. Downloaded from Kaggle.

Source: Marcus et al. (2010), "Open Access Series of Imaging Studies:
Longitudinal MRI data in nondemented and demented older adults",
*Journal of Cognitive Neuroscience*, 22(12), 2677–84.

## Progress so far
- Loaded and explored the data
- Found missing values in SES and MMSE; handling decided in `FirstLook.ipynb`
- Extracted the baseline (first-visit) data and generated summary histograms and charts
- Dealt with Converted labels in Group (Option 1: convert them; Option 2: drop)
- Visualisation for Option 1
- Logistic regression: predicting dementia status at the first visit

Normalised whole-brain volume (nWBV) alone achieved a Mann–Whitney effect size of 0.66 and
correctly ranked positive cases over negative cases 66% of the time. Adding age, sex, and education
increased the model's AUC to 0.78, indicating that demographic context adds considerable predictive
value beyond brain volume alone.
