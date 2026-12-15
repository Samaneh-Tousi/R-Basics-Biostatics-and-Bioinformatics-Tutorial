# Session 05: Functions, Conditions, and Loops

**Course Slack:** [Join the `r-course-2026` channel](https://join.slack.com/share/enQtMTIxMDUwNzQzNDQ5MTUtZmQ1MDIwMzZkOTY4OGIzYzFkNDk3MTlmNGZiNjA1YmVjODA0ZGFjMDY3YTgyOWE3MTg1ZGQxOTRjZjA5OGMwMA) to practise R, work on exercises, and ask questions.

This session introduces three ways to make R code reusable and flexible: functions, conditional statements, and loops. Examples use a small synthetic gene-expression dataset.

## Learning objectives

By the end of the session, you should be able to:

- Write and use a simple R function.
- Use `if`, `else if`, and `else` to make decisions.
- Use `for` and `while` loops to repeat code.
- Recognize when vectorized code is simpler than a loop.
- Combine these ideas in a small biomedical example.

## 1. Setup and example data

The examples use base R and the `tidyverse`. The base pipe `|>` requires R 4.1 or later.

```{r}
# Run once if tidyverse is not installed:
# install.packages("tidyverse")

library(tidyverse)
```

Create a small dataset with four control and four treatment samples:

```{r}
gene_expression <- tibble(
  sample_id = paste0("Sample_", 1:8),
  condition = c(rep("Control", 4), rep("Treatment", 4)),
  TP53 = c(8.2, 7.9, 8.5, 8.1, 12.4, 11.9, 12.8, 13.1),
  MYC = c(5.1, 5.4, 5.2, 5.0, 9.8, 10.2, 9.5, 10.0),
  GAPDH = c(15.2, 15.5, 15.1, 15.3, 15.4, 15.6, 15.2, 15.5)
)

genes <- c("TP53", "MYC", "GAPDH")
gene_expression
```

`sample_id` identifies each sample, `condition` identifies its group, and the remaining columns contain example expression values. These are invented teaching values, not raw RNA-seq counts. Thresholds used below are illustrative and should not be treated as biological or clinical cutoffs.

## 2. Functions

A function packages code so that you can reuse it with different inputs. You have already used functions such as `mean()` and `log2()`.

```{r}
mean(c(1, 2, 3, 4, 5))
```

Define a function with `function()`. R returns the value of the last expression automatically:

```{r}
calculate_mean <- function(values) {
  mean(values)
}

calculate_mean(gene_expression$TP53)
calculate_mean(gene_expression$MYC)
```

Here, `values` is the input argument. The function can be reused with any numeric vector.

A function can also take more than one argument. For positive treatment and control means, log2 fold change is `log2(treatment / control)`:

```{r}
calculate_log2fc <- function(treatment_mean, control_mean) {
  log2(treatment_mean / control_mean)
}

calculate_log2fc(treatment_mean = 12.55, control_mean = 8.175)
```

The input means must be positive for this log2 calculation.

## 3. Conditions

An `if` statement runs code only when its condition is `TRUE`. Add `else if` for another condition and `else` for the remaining cases. This example classifies one value at a time:

```{r}
classify_expression <- function(value) {
  if (value > 10) {
    "High"
  } else if (value >= 5) {
    "Moderate"
  } else {
    "Low"
  }
}

classify_expression(12)
classify_expression(8)
classify_expression(3)
```

Because this function uses `if`, give it one value at a time. `map_chr()` applies it to every value in a vector and returns character results:

```{r}
map_chr(gene_expression$TP53, classify_expression)
```

For column-wise decisions in a data frame, `case_when()` is often more direct:

```{r}
gene_expression |>
  mutate(
    TP53_category = case_when(
      TP53 > 10 ~ "High",
      TP53 >= 5 ~ "Moderate",
      TRUE ~ "Low"
    )
  )
```

`case_when()` checks conditions from top to bottom. `TRUE ~ "Low"` supplies the result when no earlier condition matches. The expression cutoffs above are only for demonstrating the syntax.

## 4. Loops

A `for` loop repeats code for each item in a vector:

```{r}
for (gene in genes) {
  print(gene)
}
```

To select a column whose name is stored in a character value, use `[[ ]]`:

```{r}
gene <- "TP53"
gene_expression[[gene]]
```

The same idea lets us calculate and store a mean for each gene:

```{r}
mean_results <- setNames(numeric(length(genes)), genes)

for (gene in genes) {
  mean_results[[gene]] <- mean(gene_expression[[gene]])
}

mean_results
```

For many data-frame summaries, a vectorized `dplyr` operation is shorter than a loop:

```{r}
gene_expression |>
  summarise(across(all_of(genes), mean))
```

Loops are still useful when each iteration needs several steps or a decision.

### `while` loops

A `while` loop repeats as long as its condition is true. Make sure the loop changes something that can eventually make the condition false:

```{r}
counter <- 1

while (counter <= 5) {
  print(counter)
  counter <- counter + 1
}
```

This example lowers a quality-control threshold until at least four of the example samples pass it. The threshold is bounded at zero so the loop can stop even if the target cannot be reached.

```{r}
qc_values <- c(1000, 1500, 2200, 3000, 4500, 5000)
threshold <- max(qc_values)
samples_passing <- sum(qc_values >= threshold)

while (samples_passing < 4 && threshold > 0) {
  threshold <- threshold - 500
  samples_passing <- sum(qc_values >= threshold)
}

threshold
samples_passing
```

With these values, the loop stops at a threshold of `2000`, where four samples pass. Real quality-control thresholds must be selected for the data and analysis; this is only a loop demonstration.

## 5. Worked example: compare mean expression by condition

First, reshape the data and calculate each gene's mean in each condition:

```{r}
mean_by_condition <- gene_expression |>
  pivot_longer(
    cols = all_of(genes),
    names_to = "gene",
    values_to = "expression"
  ) |>
  group_by(condition, gene) |>
  summarise(mean_expression = mean(expression), .groups = "drop")

mean_by_condition
```

Put the condition means in separate columns, then calculate log2 fold change and classify the result:

```{r}
mean_wide <- mean_by_condition |>
  pivot_wider(names_from = condition, values_from = mean_expression)

classify_fold_change <- function(log2fc) {
  if (log2fc > 1) {
    "More than 2-fold higher"
  } else if (log2fc < -1) {
    "More than 2-fold lower"
  } else {
    "Within 2-fold"
  }
}

gene_results <- mean_wide |>
  mutate(
    log2FC = calculate_log2fc(Treatment, Control),
    fold_change_class = map_chr(log2FC, classify_fold_change)
  )

gene_results
```

This is a rule-based calculation on a tiny synthetic dataset. It does not test statistical significance or establish differential expression. Real RNA-seq analyses need appropriate count-based methods and study design.

A plot makes the direction and size of these example fold changes easier to see:

```{r}
ggplot(gene_results, aes(x = gene, y = log2FC, fill = fold_change_class)) +
  geom_col() +
  geom_hline(yintercept = 0, linetype = "dashed") +
  labs(
    title = "Example log2 fold changes",
    x = "Gene",
    y = "log2 fold change",
    fill = "Fold-change class"
  ) +
  theme_minimal()
```

## 6. Common mistakes

- Use `==` to compare values; use `<-` to assign a value.
- Use braces `{ }` around the code in a function, condition, or loop. They make the code easier to read and reduce mistakes.
- A basic `if` statement expects one `TRUE` or `FALSE`. For a vector, use `case_when()`, `if_else()`, or apply a scalar function with `map_*()`.
- In a `while` loop, update the value used by the condition so the loop can stop.
- Use vectorized operations when they express the task more clearly than a loop.

For example, `==` tests whether two values are equal:

```{r}
condition <- "Control"
condition == "Control"
```

## 7. Practice exercises

Try the exercises before checking the solutions.

1. Write `calculate_range(x)` to return `max(x) - min(x)`. Test it with `c(4, 8, 10, 15)`; the result should be `11`.
2. Write `classify_p_value(p)` to return `"Significant"` when `p < 0.05` and `"Not significant"` otherwise. What does it return for `p = 0.05`?
3. Use a `for` loop over `genes` to print the mean expression of each gene in `gene_expression`.
4. Write `classify_cell_quality(n)` with these example rules: fewer than 200 detected genes is `"Low quality"`; 200 to 2500 is `"Good quality"`; above 2500 is `"Possible doublet"`. Use `map_chr()` to classify `c(100, 500, 1800, 3000)`.
5. Create a tibble with six cells and detected-gene counts, then use `mutate()` and `map_chr()` to add a `qc_status` column. The thresholds are illustrative, not universal QC recommendations.

## 8. Exercise solutions

### Exercise 1

```{r}
calculate_range <- function(x) {
  max(x) - min(x)
}

calculate_range(c(4, 8, 10, 15))
```

### Exercise 2

```{r}
classify_p_value <- function(p) {
  if (p < 0.05) {
    "Significant"
  } else {
    "Not significant"
  }
}

map_chr(c(0.01, 0.2, 0.049, 0.05), classify_p_value)
```

A p-value of `0.05` is not significant here because the rule uses `< 0.05`, not `<= 0.05`.

### Exercise 3

```{r}
for (gene in genes) {
  gene_mean <- mean(gene_expression[[gene]])
  print(paste("Mean expression of", gene, "is", round(gene_mean, 2)))
}
```

### Exercise 4

```{r}
classify_cell_quality <- function(n) {
  if (n < 200) {
    "Low quality"
  } else if (n <= 2500) {
    "Good quality"
  } else {
    "Possible doublet"
  }
}

map_chr(c(100, 500, 1800, 3000), classify_cell_quality)
```

### Exercise 5

```{r}
cell_qc <- tibble(
  cell_id = paste0("Cell_", 1:6),
  detected_genes = c(150, 300, 1200, 2400, 2800, 5000)
) |>
  mutate(qc_status = map_chr(detected_genes, classify_cell_quality))

cell_qc
```

## Key takeaways

- Functions let you reuse code with different inputs.
- Conditions choose which code to run.
- `for` and `while` loops repeat code; `while` loops need a clear stopping condition.
- R can operate on whole vectors, so a loop is not always necessary.
- In biomedical analyses, example thresholds and fold-change rules must not be mistaken for validated analysis methods.
