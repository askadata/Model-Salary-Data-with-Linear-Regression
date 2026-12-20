# Salary Regression — Sverker

My required submission files are `salary_prediction_project.ipynb` and `Salary_Regression_Sverker.pdf`.

## My analysis

I remove two completely blank records and retain 373 complete employee records. I preserve 49 repeated profiles because no employee identifier is available, and I keep the unusual $350 salary in the main analysis with a separate sensitivity check. I do not label salary as annual because the source file gives no pay period.

I fit the notebook's requested features using statsmodels OLS. Following the exercise's one-pass initial p-value screen at 0.05, I remove junior, analyst, and engineer indicators. My reduced model retains experience, male, master's, PhD, director, senior, and manager indicators, with an intercept. Female, bachelor's degree, and no active retained title flags define the reference levels.

The final point estimates are OLS, while uncertainty uses HC3 covariance and t-based inference to address unequal residual variance. Final R-squared is 0.91446, and adjusted R-squared is 0.91282. These measure in-sample explained variation, not the percentage of correct predictions. Five-fold out-of-fold RMSE is about $14,541, with variable screening repeated inside each training fold.

I interpret the coefficients as conditional mean associations rather than causal effects or guaranteed raises. Confidence intervals are nominal, conditional on the selected specification, and exclude model-selection uncertainty. The example fitted salary is $76,359.11 and the residual for an observed salary of $110,000 is +$33,640.89.

## Reproduce

I tested the notebook with Python 3.12.16. Create a virtual environment, install `requirements.txt`,  use Jupyter's Restart Kernel and Run All.

Written interpretations and the presentation summarize the supplied dataset and require review if inputs change. The presentation is not linked for automatic refresh. Original starter files are preserved separately in my working folder and omitted from the completed deliverables are unambiguous. The virtual environment and temporary exports are also excluded.

I retain responsibility for understanding my submission.
