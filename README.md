# 🔬 Why Psychiatric Trials Stop: A Look into Recruitment

## Project Background
Clinical trials help researchers learn which psychiatric treatments work and for whom. When a trial is terminated early, it may not have enough data to answer its question, even though staff time, funding and participants' effort have already gone into it. Difficulty recruiting enough participants is one reason trials stop. Running a study at several sites widens the pool of potential participants, but it also adds cost and coordination.

This project looks at interventional psychiatric trials worldwide, registered on [ClinicalTrials.gov](https://clinicaltrials.gov/), that started from 2010 to 2022 and were either completed or terminated. It examines how often trials were terminated because of recruitment problems, whether that rate differs between single-site and multi-site studies, and whether the pattern holds across disorder categories, funder types, and US vs. non-US trials. The goal is to help research teams think through recruitment risks before launching a study.

Insights and recommendations are provided based on the following questions:

1. Among trials that were completed or terminated, what share were terminated?

2. What are the most common stated reasons for termination?

3. How does the recruitment-related termination rate compare between single-site and multi-site trials?

4. Does that pattern hold across disorder categories, funder types, and US vs. non-US trials?

Link to the data source can be found here: [ClinicalTrials.gov](https://clinicaltrials.gov/) and [AACT](https://aact.ctti-clinicaltrials.org/).

The Jupyter notebook that uses Python to inspect, clean, and analyze data can be found [here](wpts-psychiatric-trials.ipynb).

## Data Overview & Tools
The data comes from a combination of two sources. The trial records were downloaded from [ClinicalTrials.gov](https://clinicaltrials.gov/) on 12/29/2026. The `why_stopped` column came from [AACT](https://aact.ctti-clinicaltrials.org/) on 12/28/2026 which was then joined on NCT ID. AI assistance was used to filter trials to psychiatric-focused studies and to sort stop reasons into categories.

**Tools**: Python (pandas, NumPy, Matplotlib, scripy), Claude

## Executive Summary
While single-site trials had a higher recruitment termination rate than multi-site trials, the difference is not consistent across all three groups (disorder category, funder type, and regions). Therefore, **site count is associated with recruitment-related termination** but can't be seen as the cause. Other factors, such as disorder category, funder type, region or trial phase, may also contribute.

### Trial share:

- From 4,137 trials, **449 trials were terminated (10.9%)** while the remaining 3,688 were completed (89.1%)

<p align="center">
<img src="img/share.png" alt="Trial Share by Status" width="600">
</p>

### Common termination reasons:

*Note: Category definitions can be found in data/filtered/StopCategory-Rules.csv*

- **Recruitment is the highest cause for terminations**, seen in 143 of 449 terminated trials (31.8%)

- Followed by funding (16.0%), sponsor decisions (12.0%), Covid-19 (11.6%), and efficacy (10.5%)

- Recruitment was cited about twice as often as funding (31.8% vs 16.0%)

<p align="center">
<img src="img/termination.png" alt="Reasons for Trial Termination" width="800">
</p>

### Recruitment-related termination rate:

####  Single-site vs Multi-site

- **Single-site trials had a higher recruitment-related termination rate** (4.0%, 112 of 2,828) than multi-site trials (2.4%, 31 of 1,309)
  
  - This 1.6 percentage point difference is significant with a p-value(0.009) < 0.05 and a 95% confidence interval in [0.5, 2.7]

<p align="center">
<img src="img/single-vs-multi.png" alt="Recruitment-related Termination Rate: Single-site vs Multi-site" width="600">
</p>

#### Across disorder categories, funder types, and US vs non-US trials

- Recruitment termination rate for **disorder categories were mixed**

  - Single-site was higher in most, especially for mood disorders (5.0% vs 1.8%) but Substance use and multiple went the opposite direction and many groups were too small to judge

- Recruitment termination rate for **funder type were inconsistent**

  - Single-site was higher for industry (3.6% vs 1.1%) and academic, hospital and other (4.2% vs 3.7%) but lower for government (1.7% vs 6.6%)

- Recruitment termination rate for **regions was also inconsistent**

  - Single-sites led in the US (4.4% vs 2.4%) but not outside the US (3.4% vs 3.4%)

- While single-site trials were terminated for recruitment more often than multi-site trials, **the gap didn't hold consistently across all three groups**

## Recommendations
- Since single-site trials were associated with higher recruitment-related termination, **consider multiple sites** to ensure enough participants are enrolled

- Recruitment and funding were the most common reasons for termination, so research teams should **consider reviewing enrollment feasibility and budget before launch**

- Further investigation is encouraged to identify other factors that may influence recruitment-related terminations, such as trial phase, along with funder type and disorder category together

## Limitations
- These results show an association, not proof that site count causes recruitment-related termination

- Trial phase, size and other factors were not controlled for

- Many subgroups had few recruitment terminations, so their comparisons may be unreliable

- AI-assisted trial filtering and stop-reason categorization may have misclassified some trials, and they were not fully verified manually

- Trials were selected by keyword screening, and the results may not apply to trials involving medical illnesses

- Only completed and terminated trials with a listed location were included

- ClinicalTrials.gov does not capture all trials worldwide

## Repository Structure
```
psychiatric-trials/
│
├── data/                                # Raw and cleaned CSVs
│   ├── filtered/ 
│   │   ├── psychiatric-trials.csv
│   │   ├── StopCategory-Rules.csv
│   │   ├── StopCategory.csv
│   │   └── WhyStopped.csv
│   └── raw/ 
│       ├── ctg-studies.csv
│       └── studies.txt
│
├── img/                                 # PNG images
│   ├── disorder-category.png
│   ├── funder-type.png
│   ├── region.png
│   ├── share.png
│   ├── termination.png
│   └── single-vs-multi.png
|
├── wpts-psychiatric-trials.ipynb        # Jupyter notebook for analysis
|
└── README.md                            # Project overview
```

<br>

*Completed December 2026*
