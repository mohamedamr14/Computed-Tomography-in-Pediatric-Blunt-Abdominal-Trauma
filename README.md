Bayesian Meta-analysis of Pediatric Blunt Abdominal Trauma

This repository contains the full analysis code for a Bayesian systematic review and meta-analysis examining the prevalence, patterns, and severity of intra-abdominal injuries in pediatric blunt trauma.
The project synthesizes evidence from 15 studies (7,430 children) published between 1993 and 2025 and applies Bayesian hierarchical models to account for substantial clinical and methodological heterogeneity across cohorts.

The repository is intended to demonstrate:
Transparent, reproducible statistical workflows
Application of Bayesian modeling to real-world clinical data
Clear translation of complex methods into clinically interpretable results

Research Objectives

The analysis aimed to:
Estimate the overall prevalence of intra-abdominal injury following pediatric blunt trauma
Quantify organ-specific injury patterns (e.g., liver, spleen, bowel, kidney)
Assess intervention use and mortality rates
Explore whether study-level characteristics (age, sex distribution, injury severity) explain variation in injury prevalence
Evaluate model stability, robustness, and uncertainty
Data and Study Design

Studies included: 15 observational cohort studies

Population: Pediatric patients with blunt abdominal trauma

Outcomes:

Any intra-abdominal injury

Organ-specific injuries

Intervention use

Mortality

All analyses were conducted at the study level using aggregated data extracted from published reports.

Statistical Approach (High-Level)

Bayesian random-effects meta-analysis for prevalence estimation

Binomial outcome models with a logit link to ensure probabilities remain between 0–100%

Study-level random intercepts to account for between-study heterogeneity

Weakly informative priors to stabilize estimation in sparse data settings

Hamiltonian Monte Carlo (HMC) for efficient and stable posterior sampling

Posterior predictive checks to assess model fit

Leave-one-out cross-validation (LOO) to evaluate robustness and influence of individual studies

Detailed methodological explanations are provided in the Supplementary Statistical Methods.

Key Results (Summary)

Overall prevalence of intra-abdominal injury:

Median estimate: 84.5%

Substantial heterogeneity across studies

Most common organ injuries:

Liver (~13%)

Bowel (~11%)

Spleen (~11%)

Kidney (~9%)

Rare injuries:

Adrenal and pancreatic injuries (<5%)

Intervention use: ~8%

Mortality: ~1–2%

Meta-regression findings:

Studies with older patients and higher male proportions showed higher injury prevalence

Results reflect study-level associations, not individual risk prediction

Subgroup analysis (ISS):

Injury probability did not differ meaningfully across ISS categories after accounting for heterogeneity

Model Validation and Robustness

All models demonstrated good convergence and numerical stability

Posterior predictive checks showed good agreement with observed data

LOO diagnostics indicated no single study unduly influenced results

Sensitivity analyses produced consistent estimates

Evidence Certainty

Moderate certainty: Overall prevalence of intra-abdominal injury

Low certainty: Organ-specific injuries, intervention use, mortality, and meta-regression results

Limitations were primarily driven by heterogeneity, sparse events, and study-level data constraints 
