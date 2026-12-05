# econ3916-lab24-double-ml
# The Effect of 401(k) Eligibility on Savings, with Double Machine Learning

## Objective

I estimated how much eligibility for a 401(k) plan changes a household's net
financial assets, using Double Machine Learning (Double ML) to adjust for
observed differences between eligible and ineligible households.

## Methodology

- I started with simulated data where I set the true treatment effect to 5.0.
  I regressed Y on D and X with LASSO and read off the coefficient on D, then
  estimated the same effect with Double ML using LASSO for both nuisance
  models, so I could compare each estimate to the known answer.
- I moved to real data: 9,915 households from the 1991 Survey of Income and
  Program Participation (SIPP). The treatment was 401(k) eligibility and the
  outcome was net financial assets.
- I fit Double ML with random forests for the outcome and treatment models and
  used 5-fold cross-fitting, so each household's residuals came from models
  trained on the other folds. I reported the point estimate and a 95%
  confidence interval.
- I added three bad controls (nifa, tw, p401) to the model. These variables
  are themselves affected by eligibility, so I expected them to distort the
  estimate, and I re-ran Double ML to see by how much.
- I split households into income quartiles and estimated the effect
  separately within each one.
- I wrote my own function, dml_by_hand(), which does cross-fitted
  partialling-out step by step: predict the outcome and the treatment from
  the controls on held-out folds, take the residuals, and regress the
  outcome residuals on the treatment residuals. I checked its result against
  the Double ML package.

## Key Findings

- **Simulation:** With a true effect of 5.0, plain LASSO on Y ~ D + X gave
  [YOUR VALUE], and Double ML with the same LASSO gave [YOUR VALUE].
- **401(k) eligibility:** Double ML with random forests and 5-fold
  cross-fitting estimated an effect of [YOUR VALUE] on net financial assets,
  with a 95% interval of [YOUR VALUE].
- **Bad controls:** Adding nifa, tw and p401 changed the estimate to
  [YOUR VALUE]. This shows why controls that are outcomes of the treatment
  should stay out of the model.
- **By income quartile:** The estimated effects were [YOUR VALUES].
- **Estimator by hand:** My dml_by_hand() function returned [YOUR VALUE],
  matching the Double ML estimate.
