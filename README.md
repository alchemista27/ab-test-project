# A/B Testing Project: Paid Plan Campaign

This project analyzes the results of an A/B test for a "First Month Free" promotion aimed at increasing paid plan signups for users who have been on the free plan for at least three months.

## Project Structure
- `Testdata.csv`: The raw dataset containing experiment assignments and results.
- `Testdata.txt`: Detailed business questions and project objectives.
- `ab_testing_laxc14.ipynb`: Comprehensive Jupyter Notebook containing the full data analysis, statistical testing, and ROI calculations.
- `Report of AB Test of Paid Plan Campaign.docx`: Final business report summarizing findings and recommendations (in English).
- `GEMINI.md`: Project instructions and interaction rules.

## Key Objectives
1.  Analyze the impact of the promotion on signup rates.
2.  Evaluate the impact on long-term retention (churn).
3.  Assess statistical reliability (Significance testing).
4.  Investigate interaction effects (Day of week, platform, timezone).
5.  Perform ROI and break-even analysis.
6.  Provide data-driven recommendations for rollout and future targeting.

## Summary of Findings
- **Signup Lift:** The promotion achieved a **+1.7% absolute lift** (p < 0.0001).
- **Retention:** Churn rates were stable between groups (p = 0.815), indicating high-quality user acquisition.

![Retention Rate](retention_rate.png)

- **ROI:** The campaign breaks even at a user lifetime of **4.7 months**.
- **Interaction Effects:** No significant variation by day of week was found.

![Conversion Rate by Day](conversion_rate_by_day.png)

- **Recommendation:** Full rollout recommended.

## How to Run
1. Ensure you have the required Python libraries installed: `pandas`, `numpy`, `seaborn`, `matplotlib`, `statsmodels`.
2. Open `ab_testing_laxc14.ipynb` in Jupyter Notebook or JupyterLab to view the full analysis.
