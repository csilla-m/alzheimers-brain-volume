# Brain volume and dementia in older adults

Analysis of MRI and clinical data from 142 older adults (OASIS-2) to explore how
brain volume relates to dementia status at the first visit.

**Version 1.** Next planned step: change in brain volume across visits (see *Next steps*).

## Key findings

1. **Brain volume was lower in participants with dementia.** Median normalised
   whole-brain volume (nWBV) was 0.746 in non-demented participants and 0.724 in demented participants
   (Mann–Whitney U = 3182, p = 0.002). A randomly selected non-demented participant had
   higher brain volume than a randomly selected participant with dementia in about 66% of comparisons.
   
   ![Group comparison](figures/baseline_main_status_comparison.png)

2. **The difference held after accounting for age, sex and education.** In a logistic
   regression, each 0.01 increase in nWBV was associated with 23% lower odds of dementia
   (OR 0.77, 95% CI 0.66–0.88). Each additional year of education was associated with
   20% lower odds (OR 0.80, 95% CI 0.69–0.92).

3. **Age, sex, years of education, and brain volume together separated the groups
   moderately well** (AUC 0.78). In about 78% of pairs of one participant with dementia
   and one without, the model assigned a higher predicted probability to the participant
   with dementia. Brain volume alone did this 66% of the time. Because the AUC was measured
   on the same data used to fit the model, it is likely somewhat optimistic.
   
## Data

- **Source:** OASIS-2 longitudinal MRI dataset (373 visits from 150 adults aged 60–96),
  downloaded from Kaggle. See `data_dictionary.md` for column descriptions.
- **Citation:** Marcus, D. S., Fotenos, A. F., Csernansky, J. G., Morris, J. C., & Buckner, R. L.
  (2010). Open Access Series of Imaging Studies (OASIS): Longitudinal MRI Data in Nondemented
  and Demented Older Adults. *Journal of Cognitive Neuroscience*, 22(12), 2677–2684.
- **Acknowledgement:** Data were provided in part by OASIS-2: Longitudinal. Principal
  Investigators: D. Marcus, R. Buckner, J. Csernansky, J. Morris; P50 AG05681, P01 AG03991,
  P01 AG026276, R01 AG021910, P20 MH071616, U24 RR021382.

![Participant characteristics](figures/hist_first_visit_main.png)

![Participants by sex](figures/participants_by_sex_main.png)

## Method

- **Cleaning:** SES was filled in from the same person's other visits where possible.
  8 participants with no SES at any visit, all in the Demented group, were excluded, as were
  2 visits with no MMSE score.
- **Unit of analysis:** one row per person (first visit), n = 142.
- **Dementia status:** defined by Clinical Dementia Rating at the first visit
  (CDR 0 = Nondemented, CDR > 0 = Demented), giving 85 Nondemented and 57 Demented.
  Of the 14 participants labelled "Converted" (diagnosed later in the study), 13 had CDR 0
  and 1 had CDR 0.5 at their first visit.
- **Sensitivity check:** excluding the Converted group instead (n = 128) gave very similar
  results.
- **Group comparisons:** Mann–Whitney U tests, chosen because MMSE scores cluster at the
  top of the scale.
- **Model:** logistic regression of dementia status on age, sex, years of education and nWBV
  (`statsmodels`). MMSE and CDR were not used as predictors, because they are part of the
  clinical assessment of dementia.

## Limitations

- Small volunteer sample from one US research centre; results may not generalise.
- The 8 excluded participants were all in the Demented group.
- The analysis uses one visit per person, so it shows differences between people,
  not change within individuals.
- Age had an unexpected negative association once brain volume was in the model,
  likely because age and brain volume are closely related and because of how participants
  were recruited.
- Results are associations, not causes. The model describes status at one point in time;
  it does not predict who will develop dementia and is not a diagnostic tool.

## Next steps

- Use the repeated visits to measure each person's change in brain volume per year,
  and compare the rates of change between groups.
- Validate the model with cross-validation.

## How to run

Python 3 with pandas, numpy, matplotlib, seaborn, scipy, statsmodels and scikit-learn.
Open `FirstLook.ipynb` and run the cells in order.

