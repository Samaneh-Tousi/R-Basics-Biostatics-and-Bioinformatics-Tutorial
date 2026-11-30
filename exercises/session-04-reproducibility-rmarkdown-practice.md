# Session 04 Practice: Reproducibility and R Markdown

In Sessions 02 and 03, you cleaned and organized a human health dataset, explored its measurements, and created figures. In this session, you will bring these steps together in a **reproducible scientific report** using R Markdown.

> [!IMPORTANT]
> This is a small, artificial dataset created for practice purposes. Any patterns observed here should not be generalized to larger populations or interpreted as evidence of causal relationships.

Continue working in the R Project you created in Session 01. Use the full cleaned, wide-format dataset exported at the end of Session 02:

```text
assets/clean_human_health_data.csv
```

You can reuse and adapt your own R code from Sessions 02 and 03. The aim is not to repeat every previous exercise, but to organize your analysis so that the report can be regenerated from its source code and input data.

## Practice 1. Create your R Markdown report

Create a new R Markdown file at the root of your R Project and save it as:

```text
practice_04.Rmd
```

- Give your report an informative title, author and date in the YAML header.
- Choose HTML as the output format and include a table of contents.
- Create a setup chunk to load the required packages and define suitable global chunk options.
- Organize your document using clear section headings, beginning with a short introduction describing the dataset and the purpose of the report.

Install any missing packages in the Console before knitting, rather than installing them each time the report is rendered.

## Practice 2. Import and inspect the data

Import the cleaned dataset as `health_data` using a project-relative file path.

Inspect the dataset and check that the variables required for your analysis are available. Confirm that you are using the full cleaned dataset rather than the reshaped long-format subset from Session 02. If necessary, correct your previous export or adapt your column references consistently.

- Report the number of participants and variables in a sentence using **inline R code**.
- Create a formatted table showing the number of missing values per variable, with an informative caption.
- Briefly explain how missing numerical and categorical information will be handled in the report. Keep the original data file unchanged.

## Practice 3. Summarize the study population

Create a formatted summary table for each smoking-status group showing:

- Number of participants.
- Number of available BMI measurements and mean BMI.
- Number of available LDL measurements and median LDL.

Use readable column names, an appropriate number of decimal places, and a table caption. Explain why the number of available measurements can differ from the total number of participants.

Identify the largest smoking-status group and report its name and number of participants using inline R code. Recreate the figure from Session 03 showing the composition of smoking-status groups by sex, including the `Unknown` category.

## Practice 4. Visualize the health measurements

Use your visualization skills from Session 03 to generate the following figures directly within your R Markdown report:

1. A histogram showing the distribution of BMI, separated by sex.
2. A figure comparing the distribution of LDL levels among smoking-status groups, including individual observations.
3. A scatterplot exploring the relationship between blood sugar and LDL levels, with smoking status visually distinguishable.

Exclude missing measurements only where necessary for the particular figure, rather than removing every participant with any missing value. Retain the `Unknown` categories where appropriate and explain any additional exclusions.

Use inline R code to report the number of participants included in each of these three analyses (and the number excluded due to missing measurements).

Give each figure clear labels and a meaningful caption. Below the figures, briefly describe the patterns you observe, keeping your interpretations specific to this small example dataset. A regression line is optional; if you include one, explain whether it represents an overall fit or a separate fit for each group.

## Practice 5. Prepare a combined figure for the report

Combine the LDL distribution figure and the blood sugar–LDL scatterplot into one figure. Use consistent styling, readable labels, and panel identifiers (A and B).

- Display the combined figure in your report and add an informative figure caption.
- Adjust the R Markdown figure dimensions so that both panels and their legends remain readable.
- Save the combined figure separately in your project as:

```text
figures/session04_health_summary.png
```

Use a suitable image size and resolution (300 dpi). Check that the exported figure opens correctly. If any random operations are used, such as jittering, make them reproducible.

## Practice 6. Complete and knit your report

Add a short conclusion summarizing the main descriptive observations and the limitations of this artificial dataset. Include information about your R version and package environment at the end of the report using `sessionInfo()`.

Use descriptive and unique chunk labels throughout the document. Use suitable chunk options to control the visibility of code, messages and output. Keep your analysis code accessible, and investigate warnings before deciding whether to suppress them.

Save the `.Rmd` file, restart your R session, and knit the complete document to HTML. Ensure that the report does not rely on any objects previously created in your Global Environment or packages loaded manually in the Console.

Open the HTML document and check that the table of contents, tables, calculated values, plots, captions and interpretations are displayed correctly. Make sure the figures and the written conclusions agree with the results.

## Submission

Submit the following two files via private Slack message:

```text
practice_04.Rmd
practice_04.html
```

Keep the exported PNG in the `figures` folder of your R Project. Submit the HTML as a self-contained document so that it can be opened without a separate folder of supporting files.

Before submitting, use the reproducibility checklist at the end of [Session 04 (Reproducibility and R Markdown)](../sessions/04-reproducibility-rmarkdown.md).

> [!NOTE]
> You may use different valid R functions or visualization approaches from those demonstrated in the tutorial. The important point is that your analysis is understandable, scientifically appropriate, and can be regenerated by knitting the entire report.
