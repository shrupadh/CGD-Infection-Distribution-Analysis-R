# Statistical Analysis of Infection Distribution in Chronic Granulomatous Disease (CGD) Patients

## Project Overview

This project analyzes infection count data from the **Chronic Granulomatous Disease (CGD)** dataset available in the **survival** package in R. The analysis includes exploratory data analysis, goodness-of-fit testing, probability calculations, and normal approximations for infection counts.

## Objectives

- Explore the CGD dataset
- Perform exploratory data analysis (EDA)
- Compare Poisson, Binomial, and Negative Binomial distributions
- Evaluate model fit using goodness-of-fit tests and hanging rootograms
- Calculate probabilities and expected values
- Apply normal approximations with and without continuity correction
- Repeat the analysis for adult patients (age ≥ 18 years)

## Dataset

- **Package:** `survival`
- **Dataset:** `cgd`
- **Language:** R
- **Environment:** RStudio

## Statistical Methods

- Exploratory Data Analysis (EDA)
- Summary Statistics
- Poisson Distribution
- Binomial Distribution
- Negative Binomial Distribution
- Goodness-of-Fit Tests
- Hanging Rootograms
- Probability Calculations
- Expected Value and Quantiles
- Normal Approximation
- Continuity Correction

## Repository Contents

- `Statistical_Analysis_CGD.Rmd` – Source R Markdown notebook
- `Statistical_Analysis_CGD.html` – Knitted HTML report
- `figures/` – Saved plots and rootograms
- `Analysis_files/` – Files generated during HTML knitting

## Key Findings

- The Poisson distribution provided a reasonable fit for the NIH infection count data.
- The Binomial distribution showed a poorer fit for the adult patient subset.
- The Negative Binomial distribution also provided a reasonable fit for adult patients.
- Normal approximations were compared with and without continuity correction.

## Skills Demonstrated

- R Programming
- Data Cleaning
- Exploratory Data Analysis
- Statistical Modeling
- Probability Distributions
- Goodness-of-Fit Testing
- Data Visualization
- R Markdown

