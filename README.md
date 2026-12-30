# Educational Attainment and Diabetes Prevalence in the United States

### A County-Level Analysis of Social Determinants of Health

**Author:** Sanjay Kumar Chhetri  
**Program:** TruBridge Healthcare Data Analytics Externship  
**Year:** 2026

## Published Healthcare Practitioner's Brief

[Read the Healthcare Practitioner's Brief](https://trubridge-healthcare-externship.vercel.app/)

## Project Overview

This project investigates the relationship between educational attainment and adult diabetes prevalence across U.S. counties and county-equivalent areas, using publicly available data from the 2025 County Health Rankings & Roadmaps.

The project implements an end-to-end analytical workflow, including dataset discovery, quality assessment, exploratory data analysis, data cleaning, statistical inference, sensitivity analysis, visualization, and communication of findings to healthcare practitioners.

## Research Question

Is the proportion of adults aged 25–44 with some postsecondary education associated with adult diabetes prevalence across U.S. counties and county-equivalent areas?

**Hypothesis:** Communities with higher postsecondary educational attainment are expected to exhibit lower adult diabetes prevalence.

## Data Source and Research Variables

**Source:** [2025 County Health Rankings & Roadmaps](https://www.countyhealthrankings.org/), University of Wisconsin Population Health Institute.

| Variable | Analytical Role |
|---|---|
| Some College | Primary predictor |
| Adult Diabetes Prevalence | Primary outcome |
| Median Household Income | Potential confounder retained for future analysis |
| FIPS Code | Geographic identifier |

- Initial dataset: 3,152 geographic records.
- Final analytical sample: 3,143 geographic records.
- Data retention: 99.71%.
- Missing-value treatment: Complete-case selection.
- Unit of analysis: County or county-equivalent geographic area.

## Analytical Workflow

1. Dataset discovery and suitability assessment.
2. Variable selection and data quality profiling.
3. Data cleaning and geographic identifier validation.
4. Missingness assessment and analytical sample selection.
5. Exploratory data analysis and assumption assessment.
6. Pearson correlation analysis.
7. Spearman correlation as a robustness check.
8. Practitioner-oriented visualization.
9. Interpretation and communication through a practitioner brief.

## Key Statistical Findings

| Statistic | Result |
|---|---:|
| Sample size | 3,143 |
| Pearson correlation | −0.627 |
| Spearman correlation | −0.644 |
| Coefficient of determination (r²) | 0.393 |
| Conventional p-value | < 0.001 |
| Conventional 95% confidence interval for r | [−0.647, −0.605] |

The results demonstrate a strong negative association between postsecondary educational attainment and adult diabetes prevalence at the county level.

Approximately 39.3% of the observed county-level variation in diabetes prevalence is accounted for by its simple linear relationship with educational attainment.

The similar Pearson and Spearman coefficients support the robustness of the observed association to the choice of correlation method.

## Data Visualization

![Educational attainment and adult diabetes prevalence](outputs/figures/education_diabetes_practitioner.png)

Communities with higher postsecondary educational attainment generally exhibit lower adult diabetes prevalence, although substantial variability remains between communities.

## Methodological Limitations

- The observational, cross-sectional design does not establish causality.
- County-level relationships cannot be directly generalized to individual patients.
- Potential confounding variables, including household income, demographic characteristics, and healthcare accessibility, were not statistically controlled in the primary analysis.
- Geographic observations may exhibit hierarchical and spatial dependence, which can affect conventional significance tests and confidence intervals.
- Counties are weighted equally rather than by population size.
- Complete-case selection may introduce geographic selection bias.
- Spearman correlation provides an alternative assessment of the association but does not resolve confounding or geographic dependence.

## Repository Structure

| File | Purpose |
|---|---|
| `01_dataset_discovery_and_evaluation.ipynb` | Dataset discovery and evaluation |
| `project2_eda.ipynb` | Preliminary exploratory data analysis |
| `03_data_preparation.ipynb` | Data cleaning, validation, and missing-value treatment |
| `04_targeted_eda.ipynb` | Research-focused exploratory data analysis |
| `05_statistical_analysis.ipynb` | Hypothesis testing and correlation analysis |
| `06_practitioner_visualization.ipynb` | Practitioner-oriented visualization |
| `data/processed/` | Processed datasets |
| `data/analytical/analysis_ready_dataset.csv` | Final analytical dataset |
| `outputs/figures/` | Exported visualizations |
| `docs/index.html` | Published healthcare practitioner's brief |

## Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- VS Code
- Google Colab
- Git and GitHub
- HTML and CSS
- GitHub Pages

## Reproducing the Analysis

Clone the repository:

```bash
git clone https://github.com/sanjaykshetri/TruBridge-Healthcare-Externship.git
cd TruBridge-Healthcare-Externship
```

Install the core Python dependencies:

```bash
pip install pandas numpy scipy matplotlib seaborn jupyter
```

Open the notebooks in Jupyter, VS Code, or Google Colab and execute the analytical workflow in the order listed above, adjusting file paths if necessary.

## Future Research Directions

- Multiple regression and adjustment for socioeconomic confounders.
- Multilevel modeling of counties nested within states.
- Assessment of spatial autocorrelation.
- Population-weighted sensitivity analysis.
- Examination of additional social determinants of health.
- Investigation of geographic differences in the observed association.

## Healthcare Relevance

The findings provide a starting point for population health teams to investigate community-level differences in diabetes prevalence alongside educational, socioeconomic, and healthcare conditions.

They are intended to inform further investigation rather than establish individual patient risk, determine causal mechanisms, or prescribe resource allocation decisions.

## Author

**Sanjay Kumar Chhetri**

M.A. Psychological Sciences — Quantitative and Experimental Psychology  
Graduate Certificate in Advanced Quantitative Methods

Research interests: applied statistics, healthcare analytics, psychometrics, quantitative research, and data science.

- [Professional Portfolio](https://sanjayc-dev.vercel.app)
- [GitHub](https://github.com/sanjaykshetri)
- [LinkedIn](https://www.linkedin.com/in/sanjay-chhetri-b0a82a89/)

---

Completed as part of the TruBridge Healthcare Data Analytics Externship. The analyses and interpretations presented represent the author's work and do not constitute official clinical guidance or an official position of TruBridge.
