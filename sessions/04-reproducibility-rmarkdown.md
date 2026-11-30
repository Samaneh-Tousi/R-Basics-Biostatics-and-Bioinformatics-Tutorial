# IMPORTANT
Join us in the [**`r-course-2026` Slack channel**](https://join.slack.com/share/enQtMTI3NTE2OTExOTg3MTAtNWZlODVjNWM1OTA4NzhhMjlhZjZhYmZmMDI1MmZmYzc2MzE4NGQ3N2NiNGVmYWNkMzNjMGFiYWZkOTFhMDlhNg) to practice R, work on the monthly exercises, and ask questions along the way.

# Session 04 (Reproducibility and R Markdown)

## Introduction

In the previous sessions, we learned how to work with R and RStudio, organize and clean datasets, and visualize data with `ggplot2`. In this session, we will bring these skills together to create a reproducible scientific report.

Imagine that you have created a figure for a research meeting. A few weeks later, you receive an updated dataset. Instead of manually copying new results, tables, and figures into a Word document, you can rerun your analysis and regenerate the report automatically.

This is one of the main advantages of **R Markdown**.

### Learning objectives

By the end of this session, you should be able to:

- Explain what reproducibility means in data analysis and why it matters in biomedical research.
- Organize a project so that its analysis can run without relying on your current R environment.
- Create an R Markdown (`.Rmd`) document and understand its main components.
- Write formatted text, execute R code, and include tables, figures, and inline results.
- Control the appearance of a report using YAML settings and code chunk options.
- Knit a document to HTML, Word, or PDF and investigate common rendering errors.
- Document data exclusions, random-number generation, and the R computing environment.
- Prepare and share a reproducible report using the dataset from Sessions 02 and 03.

---

## 1. What is reproducibility?

In this tutorial, **computational reproducibility** means being able to regenerate the results of an analysis using the same input data, code, and an appropriately documented computing environment.

For example, if you send a colleague a figure showing LDL levels across smoking-status groups, they should be able to understand how the figure was produced and, given the appropriate data and software, regenerate it.

Reproducibility does not mean that a result is necessarily correct, or that it will be confirmed in a new study. A reproducible analysis can still contain mistakes. Repeating an experiment with newly collected data is a different question, often referred to as **replicability**.

### 1.1. A reproducible workflow

```text
Original data
    ↓
Data import and cleaning
    ↓
Data analysis and visualization
    ↓
Tables, figures and interpretations
    ↓
Scientific report
```

Each step should be documented in code. Keep the original data unchanged, and save cleaned datasets and generated figures separately.

A few common examples:

| Less reproducible | More reproducible |
|---|---|
| Manually editing values in a spreadsheet | Documenting data transformations in an R script |
| Copying numerical results into a report by hand | Generating results directly from R code |
| Using an object already present in the Environment pane | Importing or creating the object in the document |
| Using an absolute path specific to your computer | Using a consistent project-relative path |
| Deleting every row containing any missing value without checking | Documenting which observations are excluded for each analysis |
| Generating random numbers without recording the seed | Setting a seed where random operations are used |
| Not recording software versions | Including `sessionInfo()` and, when needed, a package lockfile |

> [!IMPORTANT]
> R Markdown supports reproducibility, but it does not guarantee it. You still need the appropriate input data, code, package versions, and other software dependencies.

### 1.2. Organizing your R Project

Continue working in the R Project you created in Session 01. A suggested structure for this session is:

```text
r_tutorial_project/
├── r_tutorial_project.Rproj
├── assets/
│   ├── messy_human_health_data.csv
│   └── clean_human_health_data.csv
├── figures/
│   └── session03_health_summary.png
├── practice_00_01.R
├── practice_02.R
├── practice_03.R
├── example-report.Rmd
└── example-report.html
```

Your existing project may have a slightly different organization. For the main examples in this tutorial, save the `.Rmd` file at the **project root**, next to your `.Rproj` file. This allows you to continue using paths such as `assets/clean_human_health_data.csv`.

A more detailed explanation of file paths when knitting is provided in Section 10.

---

## 2. What is R Markdown?

**R Markdown** is a document format that combines written explanations and executable code. An `.Rmd` source file contains the instructions for generating the report; the rendered report can include the calculated results, tables, and figures.

| File extension | Purpose |
|---|---|
| `.R` | R script containing R code and comments |
| `.md` | Markdown text, useful for documentation such as this GitHub tutorial |
| `.Rmd` | R Markdown source containing formatted text and executable code |
| `.html` | Rendered document that opens in a web browser |
| `.pdf` | Rendered document with a fixed page layout |
| `.docx` | Rendered Word document that can be edited in Word |

A normal `.md` file can display a block of R code, but displaying that file on GitHub does not execute the code. Likewise, GitHub does not automatically knit an `.Rmd` file simply because you upload it.

### 2.1. How does R Markdown work?

```text
.Rmd source file (YAML + Markdown text + R code)
                 ↓ knitr
Intermediate Markdown with generated results
                 ↓ Pandoc
Final report (.html, .pdf, .docx, ...)
```

- **rmarkdown** coordinates the rendering process.
- **knitr** evaluates the code and incorporates its output into the intermediate document.
- **Pandoc** converts the intermediate document into the requested output format.

This workflow allows you to modify the source document and regenerate the report without manually copying results.

### 2.2. Running code versus knitting a document

| Running R code interactively | Knitting an R Markdown document in RStudio |
|---|---|
| Runs selected lines or chunks | Processes the document in order |
| Uses the current R session | Normally starts a separate R session |
| Can access previously created objects | Must load or create the required objects in the document |
| Useful for developing and testing code | Useful for checking that the complete analysis works |

For example, you might have created `health_clean` in the Console during Session 02. If your report uses `health_clean` without importing or creating it first, the code might work interactively but fail when you click **Knit**.

> [!TIP]
> Do not consider an analysis reproducible just because all the plots appear when you run individual chunks. Test the complete document using **Knit**. Calling `rmarkdown::render()` directly from the Console can use the current R session, so it is not automatically equivalent to a fresh-session test.

---

## 3. Preparing your R environment

### 3.1. Check and install the required packages

Run this code in the **R Console**, not inside your final report:

```r
packages <- c("rmarkdown", "knitr", "tidyverse", "patchwork")

for (pkg in packages) {
  if (!requireNamespace(pkg, quietly = TRUE)) {
    install.packages(pkg)
  }
}
```

Recall from Session 01 that `requireNamespace()` checks whether a package can be loaded. The loop installs a package if that check fails. `quietly = TRUE` suppresses the usual diagnostic messages from the check.

Installation and loading are different: packages are normally installed once per R library (or when an update is needed), but they must be loaded in each new R session if you want to call their functions without the `package::function()` notation.

For the examples below, the report itself will load `tidyverse` and `patchwork`. Functions such as `knitr::kable()` and `rmarkdown::render()` can be called without attaching their packages using `library()`.

Do not repeatedly install packages every time you knit a report. Installation can require an internet connection and can change package versions unexpectedly.

### 3.2. Check Pandoc

RStudio normally provides Pandoc. You can check whether it is available:

```r
rmarkdown::pandoc_available()
rmarkdown::pandoc_version()
```

Start with HTML output. PDF rendering has additional requirements, explained in Section 9.

---

## 4. Creating your first R Markdown document

1. Open your R Project in RStudio.
2. Select **File → New File → R Markdown...**.
3. Enter a title and author, and choose HTML as the output format.
4. Click **OK**. If prompted to install supporting packages, follow the instructions.
5. Save the document at the project root as `example-report.Rmd`.
6. Replace the default example content with the following code, including the YAML header and the three backticks around the R chunk.

````rmd
---
title: "My First R Markdown Report"
author: "Your Name"
output: html_document
---

# Introduction

This is my first R Markdown report.

## R code example

```{r calculate-mean}
values <- c(10, 15, 20, 25, 30)
mean(values)
```

The mean of these values is `r mean(values)`.
````

Click **Knit**. The report should show the mean, 20, and include that value inside the last sentence.

The `.Rmd` file is your **source document**. The generated `example-report.html` is the output. If you want to modify the analysis, edit the source and knit it again, rather than editing the generated HTML file.

### 4.1. The three main parts of an R Markdown document

| Part | Purpose |
|---|---|
| YAML header | Document metadata and rendering settings |
| Markdown text | Explanations, headings, lists, and other written content |
| R code chunks | R instructions that produce calculations, tables, and figures |

Inline R expressions can also be inserted inside Markdown text (Section 7).

### 4.2. Source and Visual editing modes

RStudio may offer **Source** and **Visual** editing modes. Source mode shows the Markdown syntax directly; Visual mode provides a more document-like editor. Both edit the same `.Rmd` file. For this tutorial, use Source mode initially so that you can understand the syntax.

---

## 5. The YAML header

The YAML header is placed at the top of the `.Rmd` file between two lines containing three dashes (`---`). YAML is a way of specifying settings in a readable key-value format.

```yaml
---
title: "Human Health Data Analysis"
author: "Your Name"
date: "2026-12-01"
output: html_document
---
```

`title`, `author`, and `date` describe your document. `output` specifies the type of report to generate. The date above is an example; use the appropriate date for your report.

To generate the date automatically each time you knit, you may use:

```yaml
date: "`r Sys.Date()`"
```

A dynamic date records the rendering date, not necessarily the date when the analysis was first performed.

### 5.1. Customizing HTML output

```yaml
---
title: "Human Health Data Analysis"
author: "Your Name"
output:
  html_document:
    toc: true
    toc_float: true
    number_sections: true
    code_folding: hide
    self_contained: true
---
```

| Setting | Meaning |
|---|---|
| `toc: true` | Adds a table of contents |
| `toc_float: true` | Keeps the table of contents accessible while scrolling |
| `number_sections: true` | Numbers the document sections |
| `code_folding: hide` | Collapses displayed code initially, with an option to expand it |
| `self_contained: true` | Embeds many supporting resources into the HTML file for easier sharing |

These are HTML-specific settings. Not all options are supported in Word or PDF. Some externally hosted resources may still need an internet connection.

> [!NOTE]
> YAML is indentation-sensitive. Use spaces rather than tabs, keep the indentation consistent, and enclose values containing special characters (such as a colon) in quotation marks. In YAML we usually write `true` and `false`; in R chunk options we use `TRUE` and `FALSE`.

---

## 6. Writing Markdown text

Markdown is a lightweight language for formatting text. Write explanations outside the R code chunks. Blank lines separate paragraphs.

### 6.1. Headings, emphasis, and lists

```markdown
# Introduction
## Study population
### Smoking status

**Bold text**
*Italic text*
***Bold and italic text***

- First item
- Second item

1. Import the dataset.
2. Inspect the dataset.
3. Visualize the results.
```

For example, `**Bold text**` becomes **Bold text**, and `*Italic text*` becomes *Italic text*. Use heading levels in logical order; do not use headings only to make text larger.

### 6.2. Links, code, and images

```markdown
[R Project](https://www.r-project.org/)

The function `mean()` calculates an arithmetic mean.

![Health summary from Session 03](figures/session03_health_summary.png)
```

Single backticks display code as text. Three backticks around multiple lines create a code block. For example, a fenced block beginning with ` ```r ` displays R code without running it. A block beginning with ` ```{r} ` is an executable R chunk in an `.Rmd` file.

The image example assumes that the `.Rmd` file is at the project root and that you saved the figure in Session 03. The description inside square brackets provides alternative text for the image.

For cross-format reports, use `knitr::include_graphics()` (Section 8) instead of relying on raw HTML tags for image sizing. HTML-specific markup may not work in Word or PDF.

### 6.3. Static Markdown tables

```markdown
| Variable | Description |
|---|---|
| sample_id | Participant identifier |
| sex | Recorded sex category |
| bmi | Body mass index |
| ldl_level | LDL cholesterol measurement |
```

This creates a static table. It is useful for describing variables, but its contents do not automatically change if your dataset changes. To display calculated results, use an R-generated table (Section 8).

### 6.4. Mathematical notation (optional)

Use dollar signs for inline mathematics and double dollar signs for a displayed equation:

```markdown
The mean is denoted by $\bar{x}$.

$$
\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i
$$
```

This is useful for writing statistical methods. The rendering mechanism depends on the selected output format.

---

## 7. Executing R code in a report

### 7.1. R code chunks

A code chunk starts with three backticks followed by `{r}` and ends with three backticks on a separate line.

````rmd
```{r calculate-average}
scores <- c(85, 90, 78, 92, 88)
mean(scores)
```
````

The chunk label, `calculate-average`, is a name for the chunk, not an R object. Use short, descriptive, unique labels without spaces, such as `import-data`, `summary-table`, and `plot-ldl`.

When knitting, chunks are processed from top to bottom. Objects created in an earlier evaluated chunk are available to later chunks in that rendering session.

You can insert a chunk using **Insert → R**, or the keyboard shortcut in Section 14. The green Run button beside a chunk runs that chunk interactively. Use **Knit** to generate the full report.

### 7.2. Chunk options

Options go in the chunk header, separated by commas. Keep the header on one line.

````rmd
```{r mean-result, echo=FALSE}
mean(c(10, 20, 30))
```
````

This evaluates the code and displays its result (20), but hides the code from the rendered report.

| Option | What it controls |
|---|---|
| `echo = FALSE` | Hide the R code, but still execute it and show its output |
| `eval = FALSE` | Do not execute the code; show it if `echo = TRUE` |
| `include = FALSE` | Execute the chunk but omit its code and output from the report |
| `message = FALSE` | Suppress messages from the chunk |
| `warning = FALSE` | Suppress warnings from the chunk |
| `error = FALSE` | Stop rendering on an R error (normal R Markdown behavior) |
| `results = "hide"` | Hide ordinary printed text results, not plots |
| `fig.show = "hide"` | Hide generated plots |
| `fig.width = 7` | Width of the generated figure in inches |
| `fig.height = 4` | Height of the generated figure in inches |
| `fig.align = "center"` | Center the figure in the document |
| `out.width = "85%"` | Display the figure at 85% of the available width |
| `fig.cap = "Figure description"` | Add a figure caption |
| `dpi = 300` | Set the resolution of raster figures in dots per inch |

Notice the difference between `echo`, `eval`, and `include`:

| Option | Is the code executed? | Is the code displayed? | Is normal output displayed? |
|---|---|---|---|
| Default | Yes | Yes | Yes |
| `echo = FALSE` | Yes | No | Yes |
| `eval = FALSE` | No | Yes | No |
| `include = FALSE` | Yes | No | No |

For example, a chunk with `eval = FALSE` will not create the objects defined within it. A later chunk relying on those objects may fail.

> [!WARNING]
> Hiding warnings does not fix them. Investigate the reason for a warning first. Missing-value warnings from `ggplot2`, for example, indicate that observations could not be used by a particular plotting layer. Decide whether this is appropriate and document exclusions before suppressing warnings. Avoid setting `error = TRUE` simply to make an otherwise failing report render.

### 7.3. The setup chunk and global options

Most reports have a setup chunk immediately after the YAML header.

````rmd
```{r setup, include=FALSE}
knitr::opts_chunk$set(
  echo = TRUE,
  message = FALSE,
  warning = TRUE,
  fig.width = 7,
  fig.height = 4,
  fig.align = "center"
)

library(tidyverse)
library(patchwork)
```
````

`knitr::opts_chunk$set()` defines defaults for subsequent chunks. A setting in an individual chunk overrides the corresponding default. Here, package-loading messages are hidden, but warnings remain visible while you develop the analysis.

The setup chunk is executed even though `include = FALSE` prevents it from appearing in the report. Required packages are therefore loaded for subsequent chunks. Use `library()` here rather than `install.packages()`.

### 7.4. Inline R code

Inline R code inserts the result of an R expression directly into a sentence. Unlike a code chunk, it uses a single pair of backticks and begins with `r` followed by a space.

````rmd
```{r create-values}
values <- c(10, 15, 20, 25, 30)
```

The dataset contains `r length(values)` observations, with a mean of `r mean(values)`.
````

Rendered text:

> The dataset contains 5 observations, with a mean of 20.

In a real analysis, we can use the same approach:

```markdown
The dataset contains `r nrow(health_data)` participants.

The mean BMI is `r round(mean(health_data$bmi, na.rm = TRUE), 1)` kg/m².
```

These examples require `health_data` to be imported before the text is evaluated. If the dataset changes, the reported numbers update automatically when you knit the report again. Written interpretations should still be reviewed: inline code does not automatically update the scientific meaning of a result.

---

## 8. Presenting tables and figures

### 8.1. Creating tables from R data

During exploratory analysis, printing a data frame or using `head()` is useful. For a report, `knitr::kable()` converts a data frame or tibble into a formatted table.

````rmd
```{r biomarker-table}
patients <- data.frame(
  patient_id = paste0("P", 1:6),
  group = rep(c("Control", "Treatment"), each = 3),
  biomarker = c(11.2, 12.1, 11.8, 15.4, 16.1, 15.8)
)

knitr::kable(patients, caption = "Example biomarker measurements.")
```
````

The values above are artificial. To summarize them by group, use the functions from Session 02 (load `tidyverse` first, or use the setup chunk from Section 7):

````rmd
```{r biomarker-summary}
summary_table <- patients %>%
  group_by(group) %>%
  summarise(
    n = n(),
    mean_biomarker = mean(biomarker),
    sd_biomarker = sd(biomarker),
    .groups = "drop"
  )

knitr::kable(
  summary_table,
  digits = 2,
  col.names = c("Group", "Number of samples", "Mean", "SD"),
  caption = "Summary of biomarker measurements by group."
)
```
````

`digits = 2` controls the rounding used for display. It does not change the stored measurements. `caption` describes the table and `col.names` supplies readable labels.

For introductory reports, `kable()` is sufficient. More advanced table packages (e.g. `gt`, `flextable`) can be explored later.

### 8.2. Creating plots inside R Markdown

The same `ggplot2` code you learned in Session 03 can be used in a code chunk.

````rmd
```{r biomarker-plot, fig.width=6, fig.height=4, fig.cap="Example biomarker values by treatment group."}
ggplot(patients, aes(x = group, y = biomarker)) +
  geom_boxplot(outlier.shape = NA) +
  geom_jitter(width = 0.1, height = 0, size = 2) +
  labs(x = "Group", y = "Biomarker value") +
  theme_minimal()
```
````

The plot is automatically included in the report. If you assign a plot to an object, display that object explicitly at the end of the chunk (or use `print(plot_object)`).

`fig.width` and `fig.height` control the dimensions at which R generates the plot, while `out.width` controls its displayed size in the rendered document. Increasing only the displayed size does not necessarily increase resolution or make the original axis labels more readable.

### 8.3. Including an existing figure

If you have the PNG saved in Session 03, you can include it directly:

````rmd
```{r previous-figure, echo=FALSE, out.width="100%", fig.cap="Combined health summary figure from Session 03."}
knitr::include_graphics("figures/session03_health_summary.png")
```
````

This displays the existing image; it does not regenerate the analysis that produced it. If the input data change, an old image may become outdated. To make the report update automatically, generate the plot within the report (or call a documented script that creates it).

### 8.4. Saving a figure separately

You do not need `ggsave()` merely to include a plot in an R Markdown report. Use it if you also want a separate image for a presentation or manuscript.

```r
p <- ggplot(patients, aes(x = group, y = biomarker)) +
  geom_boxplot(outlier.shape = NA) +
  geom_jitter(width = 0.1, height = 0) +
  theme_minimal()

p

dir.create("figures", showWarnings = FALSE)
ggsave("figures/biomarker_plot.png", plot = p,
       width = 6, height = 4, dpi = 300)
```

Open the exported image to check readability. Remember that knitting will execute `ggsave()` again and may overwrite the previous file at that path.

---

## 9. Knitting and output formats

### 9.1. Knit in RStudio

Save your `.Rmd` file, then click **Knit**. If several output formats are configured, use the menu next to Knit to choose one. Watch the rendering messages for warnings and errors. The generated document is normally saved beside the source file.

### 9.2. Choosing an output format

| Format | YAML setting | Typical use |
|---|---|---|
| HTML | `output: html_document` | Course submissions, exploratory reports, sharing via a browser |
| Word | `output: word_document` | Reports that collaborators need to edit or comment on |
| PDF | `output: pdf_document` | Fixed-layout reports and printable documents |
| Markdown for GitHub | `output: github_document` | A rendered Markdown report with generated results and associated figures |

HTML is the recommended format for this module. Word and PDF do not support all HTML features; interactive HTML widgets, for example, cannot generally be used as interactive objects in those formats.

You can define more than one output format in YAML:

```yaml
---
title: "Human Health Report"
output:
  html_document:
    toc: true
  word_document:
    toc: true
  pdf_document:
    toc: true
---
```

### 9.3. PDF and LaTeX (optional)

The standard `pdf_document` format requires a LaTeX distribution. If one is not already available, TinyTeX is a lightweight option. Install it **from the Console**, once:

```r
install.packages("tinytex")
tinytex::install_tinytex()
```

On a university-managed computer, network or installation restrictions may require assistance from IT. If PDF rendering is not available, continue with HTML for the course. An ordinary PDF printer is not a replacement for LaTeX rendering, although an HTML report can also be printed to PDF for sharing.

### 9.4. Rendering programmatically

You can also generate a report from R code, without pressing Knit. Run from the project root:

```r
rmarkdown::render("example-report.Rmd", output_format = "html_document")
```

For a clean-session test using the terminal (optional), run from the project root with `Rscript` available:

```bash
Rscript -e 'rmarkdown::render("example-report.Rmd")'
```

The command above uses Unix-style shell quoting; quoting conventions differ across Windows shells. It starts a new R process, but installed packages and relevant startup settings still matter. The RStudio Knit button is sufficient for beginners.

---

## 10. Understanding file paths when knitting

This is one of the most common causes of errors in R Markdown.

When you open an R Project, the Console normally starts with the project root as its working directory. However, **by default, R code chunks are evaluated relative to the folder containing the `.Rmd` file**.

If your document is located at the project root, this works:

```r
health_data <- read_csv("assets/clean_human_health_data.csv")
```

If you instead place it in `reports/`, the default relative path would be:

```r
health_data <- read_csv("../assets/clean_human_health_data.csv")
```

`..` means move one folder up. Check the directory and whether the file exists by temporarily adding these commands to a chunk and knitting:

```r
getwd()
list.files()
file.exists("assets/clean_human_health_data.csv")
```

For this course, keeping `.Rmd` files at the project root is the simplest approach. Do not solve path errors by hard-coding your personal `C:/Users/...` or shared-drive path. A `setwd()` inside one chunk does not reliably set the directory for subsequent chunks.

### 10.1. Project-root paths with `here` (optional)

For larger projects with reports in different folders, the `here` package can help construct paths from the project root. Install it in the Console if necessary:

```r
install.packages("here")
```

For a document saved at `reports/example-report.Rmd` inside your R Project, add this near the top of the report before using `here::here()`:

```r
here::i_am("reports/example-report.Rmd")
health_data <- readr::read_csv(
  here::here("assets", "clean_human_health_data.csv")
)
```

Adjust the document path in `i_am()` to match its actual location relative to the root. `here::here()` then constructs the path independently of your personal folder names. See [the here documentation](https://here.r-lib.org/) for details.

Remember that setting the directory for R code does not necessarily change how ordinary Markdown image links are resolved. When using project-root paths for images, `knitr::include_graphics()` with `here::here()` is a useful option.

---

## 11. Complete example: a reproducible human health report

Now we will reuse the cleaned dataset from Session 02 and combine it with the data visualization skills from Session 03.

The report below assumes:

- Your `.Rmd` file is at the project root.
- `assets/clean_human_health_data.csv` is the full, cleaned **wide-format** dataset saved at the end of Session 02, with the standardized column names used in that session.
- You have installed the packages listed in Section 3.

If you saved `health_long` instead of `health_clean`, or used different column names, return to your Session 02 script and correct the exported file or adapt the column references consistently. A cleaned dataset is not necessarily a dataset with no missing values. Numerical missing values remain `NA` unless an appropriate, documented method is used to handle them.

Save the following complete document as `health-analysis-example.Rmd`. The same source is provided as a separate `.Rmd` file alongside this tutorial when distributed together.

````rmd
---
title: "Human Health Data: A Reproducible Report"
author: "Your Name"
date: "`r Sys.Date()`"
output:
  html_document:
    toc: true
    number_sections: true
    code_folding: hide
    self_contained: true
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(
  echo = TRUE,
  message = FALSE,
  warning = TRUE,
  fig.align = "center",
  fig.width = 7,
  fig.height = 4
)

library(tidyverse)
library(patchwork)
set.seed(123)
```

# Introduction

This report summarizes the artificial human health dataset used in Sessions 02 and 03. We will describe the study population and explore BMI, smoking status, LDL cholesterol, and blood sugar measurements.

This is a small example dataset for practice. The patterns observed here should not be generalized to larger populations or interpreted as evidence of causal relationships.

# Data import and inspection

```{r import-data}
health_data <- read_csv(
  "assets/clean_human_health_data.csv",
  na = c("", "NA")
)

head(health_data)
glimpse(health_data)
dim(health_data)
colnames(health_data)
```

The dataset contains `r nrow(health_data)` participant records and `r ncol(health_data)` variables.

```{r organize-categories}
health_data <- health_data %>%
  mutate(
    smoking_status = factor(
      smoking_status,
      levels = c("Never", "Former", "Current", "Unknown")
    ),
    sex = factor(sex, levels = c("Female", "Male", "Unknown"))
  )
```

The input is the full cleaned dataset from Session 02. We keep the original file unchanged and use the explicit factor levels to give the categories a consistent order in our tables and figures.

# Missing values

```{r missing-values}
missing_table <- data.frame(
  variable = names(health_data),
  n_missing = colSums(is.na(health_data))
)

knitr::kable(missing_table,
             col.names = c("Variable", "Missing values"),
             caption = "Number of missing values per variable.")
```

We keep missing numerical measurements as `NA`. For each figure, we exclude only observations missing a measurement required by that figure. Participants whose categorical information is recorded as `Unknown` remain in the analysis where possible.

# Study population

```{r smoking-summary}
smoking_summary <- health_data %>%
  group_by(smoking_status) %>%
  summarise(
    n_participants = n(),
    n_bmi = sum(!is.na(bmi)),
    mean_bmi = mean(bmi, na.rm = TRUE),
    n_ldl = sum(!is.na(ldl_level)),
    median_ldl = median(ldl_level, na.rm = TRUE),
    .groups = "drop"
  )

knitr::kable(
  smoking_summary,
  digits = 1,
  col.names = c("Smoking status", "Participants", "BMI available",
                "Mean BMI", "LDL available", "Median LDL"),
  caption = "Descriptive summaries by smoking status."
)
```

The total number of participants and the number with available measurements may differ. The means and medians are calculated from available measurements only. If a group has no available values for a measurement, the corresponding summary is undefined.

```{r smoking-counts}
smoking_counts <- health_data %>%
  count(smoking_status, sort = TRUE)
```

The largest smoking-status group is `r as.character(smoking_counts$smoking_status[1])`, with `r smoking_counts$n[1]` participants in the supplied example dataset.

```{r smoking-plot, fig.cap="Number of participants by smoking status and sex."}
ggplot(health_data, aes(x = smoking_status, fill = sex)) +
  geom_bar() +
  labs(x = "Smoking status", y = "Number of participants", fill = "Sex") +
  theme_minimal()
```

# BMI distribution

```{r bmi-data}
bmi_data <- health_data %>%
  drop_na(bmi)
```

The BMI figure includes `r nrow(bmi_data)` participants; `r nrow(health_data) - nrow(bmi_data)` records with missing BMI are excluded from this figure only.

```{r bmi-plot, fig.cap="BMI distributions separated by sex; bin width = 2."}
ggplot(bmi_data, aes(x = bmi, fill = sex)) +
  geom_histogram(binwidth = 2, color = "white", show.legend = FALSE) +
  facet_wrap(~ sex) +
  labs(x = "BMI (kg/m²)", y = "Number of participants") +
  theme_minimal()
```

In this example dataset, male participants appear to have generally higher BMI values than female participants. The sample sizes are small, so this is a descriptive observation only.

# LDL and blood sugar measurements

```{r prepare-plot-data}
ldl_data <- health_data %>%
  drop_na(ldl_level)

scatter_data <- health_data %>%
  drop_na(blood_sugar, ldl_level)
```

The LDL distribution includes `r nrow(ldl_data)` participants. The scatterplot includes `r nrow(scatter_data)` participants with both measurements available.

```{r create-health-plots}
report_theme <- theme_minimal(base_size = 12) +
  theme(plot.title = element_text(face = "bold"),
        legend.position = "bottom")

p_ldl <- ggplot(ldl_data, aes(x = smoking_status, y = ldl_level)) +
  geom_boxplot(outlier.shape = NA, alpha = 0.5) +
  geom_jitter(
    aes(color = sex),
    position = position_jitter(width = 0.15, height = 0, seed = 123),
    size = 2.5
  ) +
  labs(title = "LDL by smoking status", x = "Smoking status",
       y = "LDL (mg/dL)", color = "Sex") +
  report_theme

p_scatter <- ggplot(scatter_data, aes(x = blood_sugar, y = ldl_level)) +
  geom_point(aes(color = smoking_status), size = 2.5, alpha = 0.8) +
  labs(title = "Blood sugar and LDL", x = "Blood sugar (mg/dL)",
       y = "LDL (mg/dL)", color = "Smoking status") +
  report_theme
```

```{r combined-figure, fig.width=10, fig.height=5, out.width="100%", fig.cap="LDL distributions and the association between blood sugar and LDL in the example dataset."}
combined_figure <- (p_ldl | p_scatter) +
  plot_annotation(tag_levels = "A")

combined_figure
```

The Former smoking group appears to have the highest median LDL among the main smoking groups in this example. The Unknown smoking-status category has only one participant in the supplied dataset; a single observation does not characterize a group distribution.

The scatterplot suggests a positive association between blood sugar and LDL. Never-smokers appear to cluster at lower values of both measurements than current and former smokers in this example. These observations do not establish that smoking causes the differences or that the relationship is statistically significant.

# Save the combined figure

```{r export-figure}
dir.create("figures", showWarnings = FALSE)

ggsave(
  filename = "figures/session04_health_summary.png",
  plot = combined_figure,
  width = 10,
  height = 5,
  dpi = 300,
  bg = "white"
)
```

# Conclusion

This report integrates data import, descriptive summaries, visualization, interpretation, and documented handling of missing observations. The analysis is illustrative and does not provide population-level conclusions. Review the written interpretations whenever the input data change.

# Computing environment

```{r session-information}
sessionInfo()
```
````

### 11.1. What makes this example reproducible?

The document imports its own data, loads its required packages, documents missing observations, and generates its tables and plots from code. The figure is saved separately using a new filename so that it does not overwrite your Session 03 output. Inline code updates the reported sample sizes when the report is regenerated.

Notice that the report separates the original imported data from the subsets used for plotting (`bmi_data`, `ldl_data`, and `scatter_data`). A missing LDL measurement is a reason to exclude a participant from an LDL plot, not necessarily from the BMI analysis or a count of the study population.

The jitter layer uses a fixed seed so that the points are displaced consistently when the plot is displayed in the report and when it is exported using `ggsave()`. The original measurements are not changed.

The `n_bmi` and `n_ldl` columns are also important: two groups can have the same number of participants but different numbers of available measurements. Remember that `n()` counts rows, including those with missing measurements.

The conclusions are written specifically for the supplied example dataset. They are not automatically regenerated by R. When new data are used, review them and the group counts before sharing the report.

We deliberately use descriptive statistics and visualization rather than introducing a new statistical test here. The purpose of this module is to learn reproducible reporting; statistical inference requires its own explanation of hypotheses, assumptions, and interpretation.

---

## 12. Reproducibility beyond R Markdown

### 12.1. Random numbers and `set.seed()`

Recall from Session 01 that random operations may produce different results each time you execute them.

```r
sample(50:200, size = 5, replace = TRUE)
```

To reproduce a random operation, set the seed before running it:

```r
set.seed(123)
sample(50:200, size = 5, replace = TRUE)

set.seed(123)
sample(50:200, size = 5, replace = TRUE)
```

Both calls should give the same numbers when using the same R random-number settings. The number `123` is arbitrary: it initializes the random-number generator rather than specifying the values that should be selected.

Randomness is also relevant to visualization. `geom_jitter()` slightly shifts point positions to help separate overlapping observations. You can make that displacement reproducible by setting a seed before the plot is generated, or by specifying a seed explicitly in the jitter position:

```r
geom_jitter(
  position = position_jitter(width = 0.15, height = 0, seed = 123)
)
```

This is an optional refinement to the plots in Session 03. The seed does not alter the original measurements. A seed alone cannot guarantee identical results across all R versions, packages, or computing environments.

### 12.2. Record the computing environment

Packages and R itself change over time. An analysis that works today may produce a different result or fail after an update.

```r
R.version.string
packageVersion("ggplot2")
sessionInfo()
```

`sessionInfo()` reports information about R, the platform, and attached or loaded packages. It is useful when sharing an analysis or diagnosing differences between computers.

Place it at the end of a report, for example:

````rmd
# Computing environment

```{r session-information, echo=FALSE}
sessionInfo()
```
````

`sessionInfo()` records information about the environment; it does not install or restore those software versions. For that purpose, a package-management tool is useful.

### 12.3. Introduction to `renv` (optional)

In a research project, you may need to keep a record of the specific versions of packages used in the analysis. The `renv` package helps manage project-specific package environments.

After installing `renv`, run the following in the Console of the project you want to manage:

```r
install.packages("renv")
renv::init()
```

This initializes a project-specific environment. It creates supporting project files, including a lockfile called `renv.lock`, and configures the project to use its own package library. Review the prompts and changes before proceeding, especially in an existing shared project.

When your analysis and packages are ready, record the environment:

```r
renv::snapshot()
```

A colleague with a copy of the project can use the lockfile to restore the recorded package versions:

```r
renv::restore()
```

| Function | Purpose |
|---|---|
| `renv::init()` | Initialize an R project environment |
| `renv::snapshot()` | Record the project's package dependencies in the lockfile |
| `renv::restore()` | Install the recorded package versions into the project environment |

Share the lockfile and relevant project configuration, not the entire installed package library. The lockfile can record the R version but does not automatically install it or reproduce every system library, compiler, or external program. Old package versions may also become difficult to install.

> [!NOTE]
> `renv` is introduced here for awareness. It is not required for the introductory exercise. Do not initialize it inside a report chunk or run it repeatedly while knitting. If you want to experiment, start in a separate test project.

### 12.4. Version control and sharing (optional)

Git allows you to record changes to your source files over time. GitHub is one service for hosting Git repositories and collaborating on those files. Version control is valuable for recording which code produced a particular report. It does not replace backups or dependency management.

For a reproducible report, share the `.Rmd` source, the required input data (if permitted), any scripts or supporting files, a description of how to run the analysis, and, where used, the package lockfile. A rendered report can be shared as an additional convenient result.

For real biomedical projects, never upload identifiable patient information, confidential data, credentials, or restricted files to a public repository. Use appropriate institutional storage and access controls. Even a generated table, figure, or HTML report can contain sensitive information. The datasets used in this course are artificial examples.

---

## 13. Common R Markdown errors and troubleshooting

When knitting fails, first read the rendering output. Look for the first relevant error and the chunk in which it occurred. Fix that problem before changing unrelated parts of the report.

| Error or symptom | Possible cause | What to check |
|---|---|---|
| `there is no package called ...` | Package is unavailable in the active R library | Install it in the Console; check `.libPaths()` if necessary |
| `could not find function ...` | Required package is not attached, or function name is incorrect | Load the package in the setup chunk or use `package::function()` |
| `object ... not found` | Object was never created, was created later, or exists only in the interactive session | Check chunk order, spelling, and `eval` options |
| File cannot be opened | Incorrect path, filename, or knitting directory | Check `getwd()`, `list.files()`, `file.exists()` and capitalization |
| `unexpected symbol` or `unexpected end of input` | Missing comma, quotation mark, bracket, or parenthesis | Inspect the indicated chunk and the preceding lines |
| YAML parsing error | Incorrect indentation, missing colon, or quotation marks | Check the YAML header and use spaces rather than tabs |
| Duplicate chunk label | Two chunks have the same name | Give each chunk a unique label |
| Code appears as plain text | Incorrect chunk delimiters or missing `{r}` | Check the opening and closing backticks |
| Plot does not appear | Chunk or figure options suppress it, or a plot object was assigned but never displayed | Check `include`, `eval`, `fig.show`, and print the plot object |
| `Removed ... rows` | Missing or non-finite values, or values excluded by plot scale limits | Check the relevant variables and the plot's scale settings |
| Pandoc or LaTeX error | Missing rendering dependency or incompatible content | Check Pandoc, TinyTeX, and whether HTML output works |
| Old values in the report | Stale output or cached computations | Save the source, render again, and check caching settings |

### 13.1. My code works in the Console but not when knitting

Suppose you run this in the Console:

```r
health_data <- readr::read_csv("assets/clean_human_health_data.csv")
```

Then, in your `.Rmd` file, you include only:

````rmd
```{r inspect-data}
head(health_data)
```
````

The chunk may run interactively because `health_data` already exists. But knitting in RStudio may fail with `object 'health_data' not found`.

The solution is to include the data import in the `.Rmd` file before the chunk that uses it:

````rmd
```{r import-data}
health_data <- readr::read_csv("assets/clean_human_health_data.csv")
```

```{r inspect-data}
head(health_data)
```
````

The same principle applies to loaded packages, transformed data frames, plots, and custom functions. Do not depend on previously saved workspace objects.

### 13.2. Warning, message, or error?

| Type | Meaning |
|---|---|
| Message | Information about what a function or package is doing |
| Warning | A possible problem or important condition; computation may continue |
| Error | A problem that prevents a computation from completing normally |

For example, `ggplot2` may produce a warning because a participant has a missing LDL value. It can still generate the plot using the available measurements. Check the number of excluded observations, and decide whether excluding them is justified for the question.

```r
sum(is.na(health_data$ldl_level))

ldl_data <- health_data %>%
  drop_na(ldl_level)
```

This makes the exclusion explicit without modifying `health_data`. Do not replace missing numerical measurements with zero just to avoid warnings. Missing information is not equivalent to a measured zero.

### 13.3. A practical debugging sequence

1. Save your `.Rmd` file.
2. Read the error message and identify the affected chunk.
3. Run the setup chunk and preceding chunks, then test the affected chunk.
4. Check the required packages, object names, column names, and file paths.
5. Correct the source file, then knit the complete document again.
6. Review the generated output and check that all expected tables and figures are present.

For a more reliable test, restart R using **Session → Restart R** before checking the workflow. In RStudio, consider disabling automatic workspace restoration and saving (`.RData`) in your project settings so that old objects do not conceal missing code.

Caching is an advanced feature (`cache = TRUE`) that allows some chunk results to be reused. It can save time in long analyses, but cached results may be outdated if external data change and those dependencies are not tracked. Keep caching disabled for this introductory module.

---

## 14. Useful RStudio keyboard shortcuts

| Action | Windows/Linux | macOS |
|---|---|---|
| Insert R code chunk | Ctrl + Alt + I | Cmd + Option + I |
| Run current line or selection | Ctrl + Enter | Cmd + Enter |
| Knit document | Ctrl + Shift + K | Cmd + Shift + K |
| Comment or uncomment R code | Ctrl + Shift + C | Cmd + Shift + C |

Shortcuts may vary with your operating system, RStudio version, and customized settings. You can always use the corresponding menu commands.

---

## 15. Further possibilities (optional)

These features are useful when preparing more advanced research reports but are not required for this module.

### 15.1. References and bibliographies

Scientific reports often need citations. R Markdown can generate citations and reference lists using a bibliography file, commonly in BibTeX (`.bib`) format.

For example, if you have a `references.bib` file beside your `.Rmd`, add the following to the YAML header:

```yaml
bibliography: references.bib
```

Use a citation key from your bibliography in the text, for example `[@article-key]` for a parenthetical citation or `@article-key` for a citation integrated into a sentence. Replace `article-key` with an actual reference key in your file. Pandoc generates the formatted citations and bibliography during rendering. You can use a citation style language (`.csl`) file if a specific journal style is required.

To find the recommended citation for an R package:

```r
citation("ggplot2")
citation()
```

The second command gives the citation for R itself. Recording package versions and citing software are complementary practices.

### 15.2. Parameterized reports

Instead of manually editing a report every time you want to analyze a different group or dataset, you can define parameters in the YAML header.

```yaml
---
title: "Example parameterized report"
output: html_document
params:
  minimum_age: 50
---
```

Inside an R chunk, after importing the data, you can use the parameter:

```r
older_participants <- health_data %>%
  filter(age >= params$minimum_age)
```

You can render this report with a different value from the Console:

```r
rmarkdown::render(
  "parameterized-report.Rmd",
  params = list(minimum_age = 60),
  output_file = "report-age-60.html"
)
```

This example assumes you have created `parameterized-report.Rmd` with the YAML above and the required setup and import chunks. A parameterized report can be useful for repeated analyses, but the analysis and conclusions must still be appropriate for each parameter value.

### 15.3. R Markdown and Quarto

Quarto is another publishing system for reproducible scientific and technical documents. Quarto documents typically use the `.qmd` extension and support R and other languages. R Markdown and Quarto share many concepts, including Markdown text, YAML settings, executable code, and multiple output formats, although their configuration syntax and some features differ.

In this course we focus on `.Rmd` and R Markdown. Learning these concepts provides a useful foundation for exploring Quarto later.

---

## 16. Practice during the tutorial

Try the following tasks in your own R Project before starting the monthly practice exercise. These are guided learning activities, not a separate submission.

1. Create a small `.Rmd` file with a title, author, and HTML output. Add a heading, a short paragraph, a list, and a link. Knit it.
2. Create a named R chunk with a numeric vector. Display its mean and then use inline R code to include that value inside a sentence. Change one value and knit again.
3. Create a chunk with `echo = FALSE`, then try `eval = FALSE` and `include = FALSE` separately. Compare the results. Restore the original settings after the experiment.
4. Use the artificial biomarker data from Section 8 to create a formatted table and a boxplot with individual points. Add a figure caption and a short descriptive interpretation.
5. Open `health-analysis-example.Rmd`, check the file paths, and knit it. Try changing a figure's dimensions or the HTML table-of-contents settings. Inspect the generated report.
6. Temporarily comment out a required data-import statement and try knitting. Read the error message, restore the statement, and knit again. Compare this with running individual chunks interactively.

The monthly practice exercise can then build on these activities using your own cleaned human health data and your previous visualizations. The aim is to produce a complete report, not to copy the example without understanding it.

---

## 17. Reproducibility checklist

Before sharing or submitting your report, check the following:

- [ ] The `.Rmd` file has an informative title, author, and appropriate output settings.
- [ ] All required packages are available and loaded or referenced explicitly.
- [ ] Package installation commands are not executed every time the report is rendered.
- [ ] The required data files are available and the paths work inside the R Project.
- [ ] The original data are preserved, and all relevant cleaning or filtering steps are documented.
- [ ] Objects are created before they are used; the report does not rely on the current Global Environment.
- [ ] Missing values and any exclusions have been checked and explained.
- [ ] Tables and figures are generated from the intended input data.
- [ ] Plot labels, measurement units (where known), legends, captions, and text are readable.
- [ ] Random operations are controlled where necessary.
- [ ] Reported values and scientific interpretations agree with the results.
- [ ] Conclusions reflect the limitations of the dataset and do not imply unsupported causal or population-level findings.
- [ ] The computing environment is documented, for example with `sessionInfo()`.
- [ ] The full report knits successfully in a fresh R session.
- [ ] The rendered report opens correctly, and the source and required supporting files can be shared appropriately.

---

## 18. Summary

In this session, you learned that reproducible research is not simply about saving an R script or making an attractive figure. It requires documenting the data, code, software, analysis decisions, results, and interpretation in a way that allows the analysis to be regenerated.

R Markdown provides a convenient way to combine these elements in a single source document and generate reports in different formats. Together with the R Project structure, data handling, and visualization skills from the previous sessions, it provides a foundation for reproducible biomedical and bioinformatics workflows.

---

## Further reading and useful resources

- [R Markdown: Get Started](https://rmarkdown.rstudio.com/lesson-1.html)
- [R Markdown: The Definitive Guide](https://bookdown.org/yihui/rmarkdown/)
- [R Markdown Cookbook: Working directory for R code chunks](https://bookdown.org/yihui/rmarkdown-cookbook/working-directory.html)
- [knitr: Code chunk options](https://yihui.org/knitr/options/)
- [rmarkdown::render() documentation](https://rmarkdown.rstudio.com/docs/reference/render.html)
- [Posit cheat sheets](https://posit.co/resources/cheatsheets/)
- [here: Project-relative paths](https://here.r-lib.org/)
- [Introduction to renv](https://rstudio.github.io/renv/articles/renv.html)
- [Quarto documentation](https://quarto.org/docs/guide/)
