# Session 05 Practice: Functions, Conditions, and Loops with Health Data

This exercise reuses the artificial health dataset from **Practice 4: Visualize the health measurements** in Session 04. You will use functions, conditions, and loops to classify BMI values and summarize measurements. The cutoffs are for programming practice only; they are not clinical recommendations.

## Prepare the data

Continue in the R Project used for Session 04. If `health_data` is not already loaded, import the cleaned, wide-format file:

```{r}
library(tidyverse)

health_data <- read_csv(
  "assets/clean_human_health_data.csv",
  show_col_types = FALSE
)
```

Check the column names before starting:

```{r}
names(health_data)
```

The tasks below use `BMI`, `LDL`, `blood_sugar`, and `smoking_status`. If your file spells or capitalizes any of these names differently, update the names in the code to match `names(health_data)`.

## Exercise 1. Write a function with conditions

Create a function called `classify_bmi()` that takes one BMI value and returns:

- `"Missing"` if the value is missing.
- `"Below 25"` if it is less than 25.
- `"25 to <30"` if it is at least 25 but less than 30.
- `"30 or above"` if it is 30 or greater.

Use `if`, `else if`, and `else`. Test your function with `22`, `27`, `32`, and `NA_real_`.

These categories are simplified examples for practising conditional logic. Do not interpret them as a diagnosis.

## Exercise 2. Apply the function to a column

Use `map_chr()` inside `mutate()` to apply `classify_bmi()` to every value in `BMI`. Store the result in a new column called `bmi_group` and save the modified data as `health_data_s5` so that `health_data` remains unchanged.

Count the number of participants in each `bmi_group`, including the `"Missing"` group.

**Hint:** `classify_bmi()` handles one value at a time; `map_chr()` applies it to the whole column.

## Exercise 3. Use a `for` loop for overall summaries

Create a character vector containing the names of the three measurements:

```{r}
measure_vars <- c("BMI", "LDL", "blood_sugar")
```

Write a `for` loop that goes through `measure_vars`. In each iteration:

1. Select the corresponding column with `health_data[[variable]]`.
2. Count the available (non-missing) measurements.
3. Calculate the mean, ignoring missing values.
4. Print the variable name, available count, and mean rounded to two decimal places.

Use an `if` condition to handle a measurement with no available values: report `NA` instead of trying to calculate its mean.

**Hint:** `sum(!is.na(values))` counts non-missing values, and `mean(values, na.rm = TRUE)` ignores missing values.

## Exercise 4. Use nested loops by smoking-status group

Use a nested `for` loop to repeat the summaries from Exercise 3 separately for each smoking-status group:

- The outer loop should go through the observed values of `smoking_status`.
- The inner loop should go through `measure_vars`.
- For each group and measurement, print the number of available values and the mean.

Keep an `"Unknown"` smoking-status category if it appears in the data. If smoking status is stored as actual `NA` values, exclude those rows from the group loop and report how many there are separately.

**Hint:** When the column name is stored as text, use `health_data[["smoking_status"]]` or `health_data[[smoking_var]]` to select it. Check the `while` condition and the missing-value handling in your loop.

## Exercise 5. Practise a `while` loop

Use a `while` loop to print the BMI values for the first five rows, or for all rows if the dataset has fewer than five. Start with an index of 1, and increase it during each iteration so that the loop stops.

```{r}
i <- 1
while (i <= min(5, length(health_data$BMI))) {
  # Print the BMI value at position i
  # Increase i by 1
}
```

If your BMI column has a different name, replace `BMI` with the correct name.

## Review your results

Answer briefly in comments or below your code:

1. Which part of the exercise uses a function that handles one value at a time?
2. Why should missing values be handled explicitly when calculating means or assigning categories?
3. Did the summaries for `"Unknown"` smoking status include that group? How many actual missing smoking-status values were present?
4. Which task could be written more compactly with a vectorized `dplyr` operation, and why is it still useful to practise loops?

Save your work in the R Project as `practice_05_health_data.R`.
