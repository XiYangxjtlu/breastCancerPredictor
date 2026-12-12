
#' Predict breast cancer diagnosis
#'
#' Predicts whether breast cancer samples are benign or malignant
#' using the trained Random Forest model.
#'
#' @param newdata A data.frame containing the 30 required numeric
#'   breast cancer features.
#'
#' @return A data.frame containing one predicted_class column.
#'   The possible results are "Benign" and "Malignant".
#'
#' @examples
#' # Load example data
#' example_data <- read.csv(
#'   system.file("extdata", "example_input.csv",
#'               package = "breastCancerPredictor")
#' )
#'
#' # Predict diagnosis
#' predict_cancer(example_data)
#'
#' @export

predict_cancer <- function(newdata) {

  # 1. Check input type
  if (!is.data.frame(newdata)) {
    stop("Input must be a data.frame.")
  }

  # 2. Check columns
  features <- breast_model$features

  if (!all(features %in% names(newdata))) {
    stop("Required feature columns are missing.")
  }

  # 3. Keep only the 30 required features
  x <- newdata[, features, drop = FALSE]

  # 4. Check that input is not empty
  if (nrow(x) == 0) {
    stop("Input data must contain at least one sample.")
  }

  # 5. Check if features are numeric
  if (!all(vapply(x, is.numeric, logical(1)))) {
    stop("All feature columns must be numeric.")
  }

  # 6. Check missing and infinite values
  if (!all(is.finite(as.matrix(x)))) {
    stop("Input must not contain missing or infinite values.")
  }

  # 7. Check if that measurements are positive
  if (any(as.matrix(x) < 0)) {
    stop("Morphology measurements must be nonnegative.")
  }

  # 8. Predict malignant
  probability <- stats::predict(
    breast_model$model,
    x,
    num.threads = 2
  )$predictions[, "Malignant"]

  # 9. Convert probabilities into final classes
  predicted_class <- ifelse(
    probability >= breast_model$threshold,
    breast_model$positive,
    breast_model$negative
  )

  # 10. Return results
  return(data.frame(
    predicted_class = predicted_class
  ))
}
