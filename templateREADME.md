Effectiveness of Zoster Vaccination in Preventing Herpes Zoster Among Adults
=============

<img src="https://img.shields.io/badge/Study%20Status-Started-blue.svg" alt="Study Status: Started">

- Analytics use case(s): **Population-Level Estimation**
- Study type: **Clinical Application**
- Tags: **Herpes Zoster, Shingles, Recombinant Zoster Vaccine, Vaccine Effectiveness, Comparative Effectiveness**
- Study lead: **TBD**
- Study team: **Johns Hopkins University OMOP Project Team**
- Study lead forums tag: **TBD**
- Study start date: **TBD**
- Study end date: **-**
- Protocol: **In development**
- Phenotype Development: **Cohort definitions developed in OHDSI ATLAS**
- Phenotype Evaluation: **Preliminary evaluation using SynPUF 5%**
- Study Analysis Package: **In development**
- Data Partners: **TBD**
- Publications: **-**
- Results explorer: **-**

## Description

This study aims to evaluate whether zoster vaccination is associated with a lower risk of herpes zoster among adults aged 18 years or older compared with influenza vaccination without zoster vaccination, using observational health data standardized to the OMOP Common Data Model (CDM). The primary focus is on evaluating the effectiveness of the recombinant zoster vaccine (RZV) through an active-comparator new-user cohort study. Preliminary target, comparator, and outcome cohort definitions have been developed using OHDSI ATLAS and tested on the SynPUF 5% dataset. Since SynPUF contains data from 2008–2010, before the approval of RZV in 2017, all zoster vaccine formulations are currently included for preliminary cohort testing. The final study will focus specifically on RZV using real-world observational data.

## Research Question

Among adults aged 18 years or older, is zoster vaccination associated with a lower risk of herpes zoster compared with influenza vaccination without zoster vaccination?

## Study Progress

| Study Attribute | Value |
|---|---|
| IRB materials sufficient for review | TBD |
| Cohort definition available | Yes |
| Data partner recruitment status | TBD |
| Deadline for adding new data partners | TBD |
| Protocol building team recruitment status | TBD |
| Deadline for adding new protocol building team members | TBD |
| Manuscript preparation team recruitment status | Not Ready |
| Deadline for adding new manuscript preparation team members | TBD |

## Phenotype Development

Three cohort definitions have been developed using OHDSI ATLAS:

- Target: New users of zoster vaccine.
- Comparator: Influenza vaccine recipients without zoster vaccination.
- Outcome: New episode of herpes zoster confirmed by antiviral treatment.

Phenotype library submission is pending.

## Cohort Definitions

| Cohort | ATLAS ID | SynPUF 5% Count |
|---|---|---|
| Target: New users of zoster vaccine | 1798882 | 50 |
| Comparator: Influenza vaccine recipients without zoster vaccine | 1798969 | 148 |
| Outcome: Herpes zoster, new episode | 1798903 | 4 |

### Target Cohort

- Adults aged 18 years or older.
- First recorded zoster vaccination.
- At least 365 days of prior continuous observation.
- No documented acute herpes zoster in the preceding 365 days or on the index date.

### Comparator Cohort

- Adults aged 18 years or older.
- First recorded influenza vaccination.
- At least 365 days of prior continuous observation.
- No prior or concurrent zoster vaccination.
- No documented herpes zoster in the preceding 365 days or on the index date.
- Censoring upon subsequent zoster vaccination.

### Outcome Cohort

- Documented diagnosis of herpes zoster.
- Antiviral drug exposure within seven days before or after diagnosis.
- No documented herpes zoster in the preceding 365 days.
- Episode duration of 30 days.

## Phenotype Evaluation

Preliminary cohort generation was performed using the SynPUF 5% dataset to assess cohort implementation and feasibility.

Formal phenotype validation using real-world observational data is pending.

## Cohort Diagnostics

Pending.

## Analysis Specifications

- Study design: Retrospective active-comparator new-user cohort study.
- Target exposure: Zoster vaccination.
- Final exposure of interest: Recombinant zoster vaccine (RZV).
- Active comparator: Influenza vaccination without prior zoster vaccination.
- Primary outcome: New episode of herpes zoster.
- Baseline observation period: 365 days.
- Outcome washout period: 365 days.
- Time-at-risk: To be finalized.
- Covariate adjustment: To be finalized.
- Sensitivity analyses: To be finalized.

## Study Sites

| Data Source | Status |
|---|---|
| SynPUF 5% | Preliminary cohort testing completed |
| Real-world OMOP CDM data partners | TBD |

## Next Steps

1. Refine the zoster vaccine concept set to include only RZV.
2. Harmonize herpes zoster diagnosis concept sets across cohorts.
3. Remove postherpetic sequelae from acute herpes zoster definitions.
4. Refine the antiviral drug concept set.
5. Evaluate the suitability of influenza vaccination as an active comparator.
6. Finalize the time-at-risk period.
7. Conduct cohort diagnostics and phenotype evaluation.
8. Finalize the study protocol.
9. Develop the reproducible study analysis package.
10. Identify and recruit network study data partners.

Timeline: TBD.
