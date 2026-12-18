Effectiveness of Recombinant Zoster Vaccination in Preventing Herpes Zoster Among Adults With Rheumatic Diseases
=============

<img src="https://img.shields.io/badge/Study%20Status-Started-blue.svg" alt="Study Status: Started">

- Analytics use case(s): **Population-Level Estimation**
- Study type: **Clinical Application**
- Tags: **Herpes Zoster, Shingles, Rheumatic Diseases, Recombinant Zoster Vaccine, Pneumococcal Vaccine, Vaccine Effectiveness, Comparative Effectiveness**
- Study lead: **TBD**
- Study team: **Johns Hopkins University OMOP Project Team — Group 4**
- Study lead forums tag: **TBD**
- Protocol: **Version 1.0 developed**
- Phenotype Development: **Cohort definitions developed in OHDSI ATLAS**
- Study Analysis Package: **Pending**

## Description

This study aims to evaluate whether recombinant zoster vaccination (RZV) is associated with a lower risk of herpes zoster among adults aged 18 years or older with rheumatic diseases compared with pneumococcal vaccination without prior zoster vaccination, using observational health data standardized to the OMOP Common Data Model (CDM).

Pneumococcal vaccination was selected as the active comparator because its clinical indications overlap with those of RZV, particularly among immunosuppressed patients with rheumatic diseases. Comparing two vaccinated populations may help reduce healthy vaccinee bias and differences in healthcare-seeking behavior.

The study focuses on patients initiating RZV, regardless of whether they subsequently receive a second dose. Three cohort definitions have been developed using OHDSI ATLAS. Formal phenotype validation and comparative effectiveness analysis using real-world observational data are pending.

## Research Question

Among adults aged 18 years or older with rheumatic diseases and no documented prior zoster vaccination, is initiation of recombinant zoster vaccination (RZV) associated with a lower risk of developing herpes zoster compared with pneumococcal vaccination?

## Study Progress

| Study Attribute | Value |
|---|---|
| Cohort definition available | Yes |
| Study protocol | Version 1.0 developed |
| Concept set development | Completed; final validation pending |

## Phenotype Development

Three cohort definitions have been developed using OHDSI ATLAS:

- Target: Patients with rheumatic diseases initiating recombinant zoster vaccination.
- Comparator: Patients with rheumatic diseases receiving pneumococcal vaccination without prior zoster vaccination.
- Outcome: New episode of acute herpes zoster supported by systemic antiviral treatment.

The study population includes the following seven rheumatic disease groups:

- Systemic lupus erythematosus (SLE)
- Dermatomyositis
- Rheumatoid arthritis (RA)
- Spondyloarthritis
- Systemic sclerosis (scleroderma)
- Giant cell arteritis (GCA)
- ANCA-associated vasculitis

Phenotype library submission is pending.

## Cohort Definitions

| Cohort | ATLAS ID |
|---|---|
| Target: RZV first dose in patients with rheumatic diseases | 1798882 |
| Comparator: Pneumococcal vaccination in patients with rheumatic diseases | 1798969 |
| Outcome: New herpes zoster infection | 1799033 |

### Target Cohort

Index date: First qualifying recombinant zoster vaccination date.

- Adults aged 18 years or older.
- At least one recorded dose of recombinant zoster vaccine.
- At least 365 days of prior continuous observation.
- At least two qualifying rheumatic disease diagnoses recorded 30–365 days apart, before or on the index date.
- No documented prior zoster vaccination (RZV or ZVL).
- No pneumococcal vaccination on the index date.
- No documented acute herpes zoster in the preceding 365 days or on the index date.
- Subsequent RZV doses are permitted without resetting follow-up.

Concept sets:

- Recombinant zoster vaccine (RZV)
- Zoster vaccine (any)
- Pneumococcal vaccines
- Rheumatic diseases (seven combined)
- Herpes zoster (acute, excluding postherpetic sequelae)

### Comparator Cohort

Index date: First qualifying pneumococcal vaccination date.

- Adults aged 18 years or older.
- At least one qualifying pneumococcal vaccination.
- At least 365 days of prior continuous observation.
- At least two qualifying rheumatic disease diagnoses recorded 30–365 days apart, before or on the index date.
- No documented prior or concurrent zoster vaccination.
- No documented acute herpes zoster in the preceding 365 days or on the index date.
- Previous pneumococcal vaccination is permitted.
- Censoring before subsequent zoster vaccination.

Concept sets:

- Pneumococcal vaccines
- Zoster vaccine (any)
- Rheumatic diseases (seven combined)
- Herpes zoster (acute, excluding postherpetic sequelae)

### Outcome Cohort

Index date: Recorded start date of the acute herpes zoster diagnosis.

- Documented diagnosis of acute herpes zoster.
- Exclusion of postherpetic sequelae.
- At least 365 days of prior continuous observation.
- Systemic antiviral drug exposure within 14 days before or after diagnosis.
- No documented acute herpes zoster during days −365 to −1 relative to diagnosis.
- Administrative episode duration of 30 days from the diagnosis start date.
- All qualifying episodes retained during cohort generation.

Concept sets:

- Herpes zoster (acute, excluding postherpetic sequelae)
- Systemic antiviral medications for herpes zoster:
  - Acyclovir
  - Valacyclovir
  - Famciclovir

The recorded herpes zoster diagnosis start date will serve as the operational outcome date. This date may differ from actual symptom onset. Potential date shifting in deidentified databases will be assessed before finalizing the analysis.

## Phenotype Evaluation

Preliminary cohort generation was performed using the SynPUF 5% dataset for earlier cohort definitions to assess cohort implementation and feasibility.

Since SynPUF contains data from 2008–2010, before the approval of RZV, it is suitable for preliminary testing of cohort logic but not for evaluating RZV effectiveness.

Generation and formal validation of the updated cohort definitions using real-world observational data are pending.

## Cohort Diagnostics

Pending.

Planned cohort diagnostics include:

- Cohort attrition and population counts.
- Baseline patient characteristics.
- Distribution of rheumatic diseases.
- Distribution of immunosuppressive medications.
- Outcome event counts and incidence rates.
- Propensity score overlap.
- Covariate balance before and after adjustment.
- Assessment of statistical power.

## Analysis Specifications

- Study design: Retrospective active-comparator cohort study.
- Target exposure: Initiation of recombinant zoster vaccination (RZV).
- Active comparator: Pneumococcal vaccination without prior zoster vaccination.
- Study population: Adults aged 18 years or older with rheumatic diseases.
- Primary outcome: New episode of acute herpes zoster.
- Baseline observation period: 365 days.
- Outcome washout period: 365 days.
- Antiviral confirmation window: ±14 days relative to herpes zoster diagnosis.
- Time-at-risk: Day 14 through day 365 after vaccination.
- Covariate adjustment: Propensity score matching.
- Statistical model: Cox proportional hazards regression.
- Primary effect estimate: Adjusted hazard ratio with 95% confidence interval.
- Censoring: First outcome occurrence, death, end of observation, database cutoff, day 365, or subsequent zoster vaccination in the comparator cohort.

### Covariates

- Age and sex.
- Individual rheumatic diseases.
- Immunosuppressive treatment.
- Corticosteroids.
- Existing medical conditions.
- Previous vaccination history.
- Healthcare utilization.

### Sensitivity Analyses

- Herpes zoster diagnosis-only outcome definition.
- Herpes zoster diagnosis with documented rash.
- Antiviral confirmation within 14 days after diagnosis only.
- Alternative follow-up periods of 90 and 180 days.
- Follow-up beginning on day 1 after vaccination.
- Restriction to adults aged 50 years or older.
- Restriction to patients receiving immunosuppressive treatment.
- Alternative rheumatic disease identification criteria.
- Alternative propensity score adjustment and censoring methods.

## Next Steps

1. Validate the rheumatic disease concept sets.
2. Verify recombinant zoster and pneumococcal vaccine concept set coverage.
3. Validate the acute herpes zoster concept set.
4. Refine the systemic antiviral concept set to exclude topical and ophthalmic formulations.
5. Generate the updated target, comparator and outcome cohorts.
6. Confirm database availability, study calendar dates and date-shifting practices.
7. Conduct cohort diagnostics and formal phenotype evaluation.
8. Assess cohort comparability and statistical power.
9. Finalize negative control outcomes.
10. Develop the reproducible study analysis package.
11. Conduct the primary statistical analysis and sensitivity analyses.
