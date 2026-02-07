# Movie Success Analytics (Budget, Awards & Bechdel Impact)

## Overview
This project analyses what drives movie success by combining three film-related datasets—movie metadata, awards/recognition, and Bechdel Test results. The aim is to understand the factors influencing (1) **financial success** (gross revenue) and (2) **audience reception** (IMDb score) using a mix of descriptive analytics and statistical modelling.

## Problem Framing
Movies succeed for different reasons—big budgets, strong audience ratings, award recognition, genre trends, and even social factors like representation. This project tests those relationships using real-world datasets and regression-based models.

## Data Used
The analysis merges three complementary sources:
- **Movies dataset (Kaggle)**: 7,668 movies (approx. 1980–2016), including budget, gross, genre, release info, and IMDb score.
- **Awards dataset (Kaggle)**: 33,000+ movies (1960–2024), including wins, nominations, and Oscars.
- **Bechdel dataset (FiveThirtyEight / GitHub)**: ~1,800 movies with Bechdel PASS/FAIL and detailed test categories.

The merged dataset used for modelling contains ~1.5k+ records after alignment by title.

## Tools & Methods
- **R + Quarto** for reproducible analysis and reporting
- Data wrangling and joins: **readr, tidyr, dplyr**
- Feature engineering: **lubridate** (date parsing / month extraction), **countrycode** (standardising country info)
- Visual analytics: **ggplot2**, **plotly** (interactive charts), **leaflet** (interactive map)
- Modelling: **lm()** and **glm()** with Gaussian family
- Relationship documentation: **ERD diagram** (Mermaid-style workflow/relationship representation)

## Key Analyses (EDA)
The report includes multiple descriptive sections such as:
- Budget vs Gross relationship and correlation
- Global production and revenue distribution (country-level mapping)
- Genre popularity trends over time
- IMDb score vs box office performance
- Director influence patterns
- Oscars vs revenue comparisons
- Bechdel representation patterns (over time and across genres)

## Statistical Models & Findings
### Model 1 — Linear Regression: Gross ~ Budget
- Budget is a strong predictor of gross revenue.
- Correlation (budget vs gross) ≈ **0.695**
- Model fit: **R² ≈ 0.483**
- Budget coefficient ≈ **3.465**, statistically significant

### Model 2 — GLM (Gaussian): IMDb Score ~ Oscars + Runtime + Bechdel PASS
- Oscars and runtime show positive, significant relationships with IMDb score.
- Bechdel PASS has a negative coefficient in the fitted model (statistically significant).
- AIC ≈ **394**

### Model 3 — GLM (Gaussian): Gross ~ Bechdel PASS + Genre (and release timing conceptually)
- Bechdel PASS is not significant in the fitted gross model.
- Several genre effects are large and statistically significant.
- AIC ≈ **64634**

## Outputs
- A complete **Quarto HTML report** combining dataset documentation, ERD, EDA, interactive visualisations, and models.
- A **Learning Diary** capturing the problem-solving journey, technical challenges, and learning outcomes achieved.

## Notes / Limitations
- Title-based joins can reduce the final dataset size and may introduce matching noise if naming differs across sources.
- Revenue and awards coverage vary across datasets and time periods.
- Observational modelling here identifies associations, not causal effects.
