breastCancerPredictor
================
Zixiao Feng, Yuhan Zhou, Xi Yang
2026-12-12

# breastCancerPredictor

## Introduction

The `breastCancerPredictor` package provides a tool for predicting
whether a breast cancer sample is benign or malignant using a trained
machine learning model.

The package accepts a data frame containing the required diagnostic
features and returns the predicted class for each sample.

## Installation

You can install the package from GitHub using the following R code:

``` r
install.packages("remotes")
remotes::install_github("XiYangxjtlu/breastCancerPredictor")
```

## Usage

Load the package and prepare a data frame containing the required
diagnostic features.

``` r
library(breastCancerPredictor)

# Load the example input data
data <- read.csv(system.file("extdata", "example_input.csv", package = "breastCancerPredictor"))

# Predict the class of each sample
predictions <- predict_cancer(data)

print(predictions)
```

## Model Performance

The final random forest model was evaluated on 115 test samples. It
achieved an AUROC of 0.9874, an average precision (AP) of 0.9824, and an
accuracy of 93.04%.

| Metric                 | Final Random Forest |
|------------------------|--------------------:|
| AUROC                  |              0.9874 |
| Average Precision (AP) |              0.9824 |
| Accuracy               |              93.04% |
| Sensitivity            |              93.02% |
| Specificity            |              93.06% |
| Precision              |              88.89% |
| F1-score               |              0.9091 |
| Brier score            |              0.0428 |

These results indicate that the model showed strong classification and
discrimination performance on the test set. However, the test set was
relatively small, and preliminary test results had been viewed before
the expanded analysis. Therefore, the results should be interpreted with
appropriate caution.

### ROC Curve

<figure>
<img src="figures/01_ROC.png" alt="ROC Curve" />
<figcaption aria-hidden="true">ROC Curve</figcaption>
</figure>

### Precision-Recall Curve

<figure>
<img src="figures/02_PR.png" alt="Precision-Recall Curve" />
<figcaption aria-hidden="true">Precision-Recall Curve</figcaption>
</figure>

### Feature Importance

The following plot shows the permutation importance of the features used
by the random forest model. Features with higher importance contribute
more to the model’s predictive performance.

<figure>
<img src="figures/03_importance.png" alt="Feature Importance" />
<figcaption aria-hidden="true">Feature Importance</figcaption>
</figure>

### SHAP Summary Plot

The SHAP summary plot illustrates how individual features contribute to
the model’s predictions. It shows the distribution and direction of
feature effects across the samples.

<figure>
<img src="figures/05_SHAP_summary.png" alt="SHAP Summary Plot" />
<figcaption aria-hidden="true">SHAP Summary Plot</figcaption>
</figure>

### SHAP Global Importance

The SHAP global importance plot summarizes the overall contribution of
features to the model predictions.

<figure>
<img src="figures/06_SHAP_global.png" alt="SHAP Global Importance" />
<figcaption aria-hidden="true">SHAP Global Importance</figcaption>
</figure>
