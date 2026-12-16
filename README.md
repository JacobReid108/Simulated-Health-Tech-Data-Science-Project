LinkedIn: https://www.linkedin.com/in/jacob-reid-541935334/
Email: jacobreid108@gmail.com

# Wearable Device Health Data Analysis

A data cleaning and exploratory analysis of a simulated multi-user
wearable dataset, demonstrating a full data science workflow from raw CSV to
statistical insights.

**👉 [View the full analysis notebook →](analysis.ipynb)**

---

## Overview

This project takes a simulated wearable dataset (5 users × 60 days of activity, sleep, heart rate, and SpO2 data), cleans it through a documented pipeline, engineers useful features, and extracts patterns about sleep, activity, and health.

The goal is to demonstrate the full analyst workflow: 
- Data quality assessment,
- Cleaning, 
- Feature engineering, 
- Statistical analysis, 
- Interpretation 

All applied to a realistic health tech use case.

---

## Key Findings

- **Strong activity correlations:** Steps, calories burned, and active minutes
  are highly correlated (Spearman r > 0.96 for all pairs). This confirms
  the three metrics capture the same underlying activity.

- **No significant weekend effect:** Weekend steps averaged ~3.3% higher than
  weekday steps, but the difference was not statistically significant
  (p = 0.314). No evidence was found that suggests activity patterns shift
  meaningfully across the week.

- **Sleep quality was not associated with sleep length:** The relationship between 
  sleep quality and sleep length was non-significant (p = 0.575). Mean sleep values were nearly identical across groups (Poor: 6.09h, Fair: 6.40h, Good: 6.27h, Excellent: 6.32h), further emphasising the absence of a relationship between the two sleep variables.

**Overall conclusion:** Only mechanical correlations held up under statistical
testing. The behavioural patterns expected in real-world wearable data (weekend
effects, sleep variable links) were not detected here, a finding that could
reflect limitations of the simulated dataset. Distinguishing these explanations 
would require real wearable data with a larger and more diverse sample.

---

## Dataset

- **Size:** 304 records (5 users × ~60 days each, after cleaning)
- **Source:** Simulated — designed to mimic real wearable output (see
  `generate_data.ipynb`)
- **Columns:**
  - `user_id` — anonymous subject identifier
  - `timestamp` — measurement time (mixed formats in raw data; parsed to datetime)
  - `steps`, `active_minutes`, `calories_burned` — activity metrics
  - `heart_rate_bpm`, `spo2_percent` — vitals
  - `sleep_hours`, `sleep_quality` — sleep metrics
  - `exercise_type` — activity category (Running / Cycling / Strength / Yoga / Walking)

The dataset intentionally contains realistic issues e.g. missing values, impossible
readings (HR = 0, SpO2 = 150%), duplicate rows, mixed-casing categories, and
inconsistent date formats. All are addressed in the cleaning pipeline. See the
notebook's cleaning section for documented reasoning on each decision.

---

## Approach

The analysis is structured in five phases:

1. **Data inspection** — shape, dtypes, missingness, duplicates, `describe()`
2. **Cleaning** — duplicates removed; timestamps parsed from 3 mixed formats
   (ISO, UK slash-format, textual); physiologically impossible values nulled;
   categorical labels standardised to canonical form
3. **Feature engineering** — `hour`, `day_of_week`, `is_weekend`, `did_exercise`,
   `step_intensity`, `activity_level`, `sleep_category`
4. **Exploratory analysis** — distributions, per-user comparisons, temporal
   patterns, correlation matrix
5. **Statistical analysis** — Welch's t-tests (weekend vs weekday), one-way
   ANOVA (sleep quality → activity), Spearman correlations

Full reasoning and decisions are documented in markdown cells throughout the
notebook — including a bug I found and fixed in the datetime parsing (mixed-format
ambiguity that silently flipped day/month on 20 rows).

---