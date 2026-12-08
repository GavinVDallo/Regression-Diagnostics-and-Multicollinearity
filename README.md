# Regression-Diagnostics-and-Multicollinearity
Something about cement again but more in-depth by data

# APM1205 – Linear Models: Concrete Compressive Strength Analysis

This repository contains the reproducible R Markdown code, data, and rendered reports for **Formative Assessment 7 (Model Selection)** and **Formative Assessment 8 (Regression Diagnostics & Multicollinearity Analysis)** using the [UCI Concrete Compressive Strength Dataset](https://uci.edu) ($n = 1,030$).

---

## Repository Structure

* `data/Concrete_Data.xls` — Complete UCI Concrete Compressive Strength dataset ($1,030$ observations, $8$ explanatory variables, $1$ response variable).
* `FA7/` — Model selection, Bayesian Model Averaging (BMA), and sample-splitting validation from Formative Assessment 7.
* `FA8/` — Complete regression diagnostics, remedial transformations, and PCA/collinearity analysis for Formative Assessment 8:
  * `FA8_Diagnostics.Rmd` — Reproducible R Markdown source code.
  * `FA8_Diagnostics.pdf` — Rendered report containing all diagnostic plots, statistical tables, and written interpretations.

---

## Formative Assessment 8: Regression Diagnostics & Multicollinearity

### 1. Baseline Specification (Selected in FA7)
Re-estimated on the full dataset ($n = 1,030$), the parsimonious 5-predictor Best BIC model (`M1`) predicts Concrete Compressive Strength ($\text{MPa}$) from:
$$\text{Strength} = \beta_0 + \beta_1\,\text{Cement} + \beta_2\,\text{Slag} + \beta_3\,\text{FlyAsh} + \beta_4\,\text{Water} + \beta_5\,\text{Age} + \varepsilon$$

### 2. Summary of Diagnostic Findings
* **Unusual & Influential Observations:** High-leverage and elevated Cook's distance cases correspond primarily to 1-year curing batches (`Age = 365` days). The Bonferroni outlier test confirmed **no statistically significant single outliers** ($p > 0.05$), and all $1,030$ legitimate engineering observations were retained.
* **Non-Normality & Heteroscedasticity:** Q-Q plots, Spread-Level plots, and formal tests (`bptest` and `ncvTest`, $p < 0.001$) revealed mild tail non-normality and heteroscedastic error spread in the untransformed linear model.
* **Nonlinearity:** Component-Plus-Residual (CR) and CERES plots identified **strong concave nonlinearity in `Age`**, reflecting rapid early hydration followed by diminishing strength gains over time.
* **Collinearity & PCA:** Because FA7 variable selection already excluded redundant mixture components (`Superplasticizer`, `CoarseAgg`, `FineAgg`), the 5-predictor model exhibits **low multicollinearity** ($\text{VIF} \in [1.03, 1.37]$). Principal Component Analysis confirmed distributed variance across components, making direct interpretable predictors preferable to Principal Component Regression (PCR).

### 3. Recommended Final Model
Replacing linear `Age` with **`log(Age)`** and computing **White-adjusted (`HC3`) robust standard errors** resolves the dominant functional form curvature, boosts $R^2$ from $\approx 0.58$ to $\approx 0.78$, and ensures valid statistical inference while preserving direct $\text{MPa}$ interpretability.

---

## How to Reproduce
1. Clone this repository and open `FA8/FA8_Diagnostics.Rmd` in RStudio.
2. Install required R packages if not already installed:
   ```r
   install.packages(c("tidyverse", "readxl", "broom", "knitr", "car", "lmtest", "sandwich", "MASS", "GGally"))
   ```
3. Click **Knit** to reproduce `FA8_Diagnostics.pdf`.
