# Statistical Analysis of Dengue Fever Spread Patterns

Statistical modelling of dengue incidence data to identify environmental and demographic predictors of outbreak spread. Uses linear regression, ANOVA, and multicollinearity diagnostics.

## Methods

**Linear Regression** — Modelled dengue incidence as a function of climate, population density, and seasonal variables. Assessed predictor significance via t-tests.

**ANOVA** — Tested for statistically significant differences in dengue incidence across geographic regions and time periods.

**Multicollinearity Diagnostics** — Variance Inflation Factors (VIF) computed to detect and resolve correlated predictors before finalising the model.

## Key Findings

- Seasonal and climatic variables showed the strongest association with incidence rates
- Several predictors exhibited moderate multicollinearity (VIF > 5), addressed through variable selection
- ANOVA confirmed statistically significant regional variation (p < 0.05)

## Tech Stack

Python · pandas · statsmodels · scipy · Matplotlib · Excel

## Relevance

Dengue fever affects millions annually across tropical and subtropical regions. Statistical models of spread patterns support public health planning by identifying high-risk periods and locations, enabling targeted vector control interventions.
