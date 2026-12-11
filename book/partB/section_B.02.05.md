# Loading and saving data

You have learned how to navigate STATA, write do-files, and manage working directories. Now you need data to analyze. Policy research draws on diverse data sources -- household surveys, administrative records, monitoring reports -- often delivered in different file formats. This section teaches you how to load data into STATA, work with it in memory, and save your results.

## STATA's native format (.dta)

STATA's native file format uses the **`.dta`** extension. When you save datasets in this format, STATA preserves not just the data values themselves, but also critical metadata that makes analysis more efficient and reliable {cite:p}`statacorp2023user`.

The `.dta` format offers several advantages for policy research. First, it preserves variable labels (descriptive names like "household monthly income in local currency") alongside variable names (like `income`). Second, it stores value labels that map numeric codes to meaningful categories -- for example, coding education levels as 1, 2, 3 while displaying "Primary," "Secondary," and "Tertiary." Third, it maintains variable formatting, missing value codes, and data types. These features make your datasets self-documenting and reduce errors when you or collaborators return to the analysis weeks or months later.

Loading a `.dta` file requires the `use` command:

```stata
use "input/household_survey.dta", clear
```

The `clear` option tells STATA to remove any data currently in memory before loading the new dataset. STATA can only hold one dataset in memory at a time, so this option prevents accidental data loss by forcing you to explicitly acknowledge that you are replacing existing data. If you are certain no data is in memory, you can omit `clear`, but including it is safer practice -- especially when you are running a do-file multiple times.

:::{admonition} Common pitfall
:class: warning
If you try to load data without the `clear` option while other data is already in memory, STATA will return the error "no; dataset in memory has changed since last saved." Always include `clear` in your `use` commands to avoid this error, or ensure you have saved and cleared memory first.
:::

## Importing data from other formats

Real-world data rarely arrives in `.dta` format. Government ministries, international organizations, and research partners typically share data as Excel spreadsheets or comma-separated value (CSV) files. STATA provides straightforward commands to import both formats.

### Importing from Excel

Many policy datasets arrive as Excel files. Perhaps a ministry of agriculture sends you farmer registration data, or a health clinic provides patient visit records. The `import excel` command handles both `.xls` and `.xlsx` formats.

Consider this example: you receive an Excel file containing data from a 2024 agricultural census in Peru. The file `peru_farmers_2024.xlsx` has data starting in row 1 with variable names in the first row.

```stata
import excel "input/peru_farmers_2024.xlsx", ///
    sheet("MainData") firstrow clear
```

Let's break down this command. The `sheet()` option specifies which worksheet to import -- Excel files can contain multiple worksheets with names like "Sheet1," "MainData," or "Resumen" (Spanish for "Summary"). You can find the worksheet name at the bottom of the Excel window. The `firstrow` option tells STATA to use the first row as variable names rather than treating it as data. The `clear` option works the same as with `use` -- it removes any existing data from memory. Finally, the `///` symbol allows you to continue a command on the next line, making your code more readable without changing its function.

:::{admonition} Platform note
:class: note
Excel files created on computers with different language settings may use different default worksheet names. A file created on a Spanish-language computer might have "Hoja1" instead of "Sheet1." Always check the actual worksheet name in Excel and copy it exactly.
:::

Sometimes your data doesn't start in cell A1, or you only want to import a specific range. You can specify the exact cell range:

```stata
import excel "input/colombia_harvest_2024.xlsx", ///
    sheet("Regional") cellrange(A5:M150) firstrow clear
```

This imports only cells A5 through M150 from the "Regional" worksheet, useful when Excel files contain multiple tables, headers, or footnotes that should not be imported as data.

### Importing from CSV

Comma-separated value files are plain text files where each row represents an observation and commas separate the values. Many databases and statistical agencies provide data in this format because it is simple, universal, and not tied to proprietary software.

STATA's `import delimited` command handles CSV files:

```stata
import delimited "input/bolivia_land_parcels_2024.csv", clear
```

STATA automatically detects that commas separate the values and that the first row contains variable names. The command also attempts to identify whether each variable should be numeric or string (text). This usually works well, but you should always inspect your data after importing.

For files that use different delimiters -- semicolons are common in some countries, tabs in others -- you can specify explicitly:

```stata
import delimited "input/data.csv", delimiter(";") clear
```

:::{admonition} Common pitfall
:class: warning
STATA sometimes imports numeric variables as strings, especially when the source data contains non-numeric characters like currency symbols or decimal commas instead of decimal points. After importing, use the `describe` command to check variable types. If a numeric variable appears as `str` (string), you will need to clean it with the `destring` command, covered in detail in Chapter B.2.
:::

### What about other formats?

STATA can import data from other statistical software (SAS, SPSS), databases, and XML files. These formats are less common in policy work, but if you encounter them, STATA's File → Import menu provides import dialogs that guide you through the process. The dialog shows a preview of the imported data so you can verify that the import settings are correct before finalizing. If you use the dialog, make sure your log file is active so STATA captures the import command it generates -- you will need this command in your do-file for reproducibility.

:::{admonition} Try it yourself
:class: tip

**Exercise 5.1: Import and inspect data**

Practice importing data from different formats:

1. Download the sample files `crop_yield.xlsx` and `farmer_survey.csv` from the course materials
2. Create a new do-file with proper header and setup commands
3. Import the Excel file, specifying the correct sheet name
4. Use `describe` to inspect the imported variables
5. Clear the data from memory
6. Import the CSV file
7. Use `describe` again to compare the variable types

**Reflection**: Did any numeric variables import as strings? How can you tell? (We'll learn how to fix this in Chapter B.2.)
:::

## Saving data

After importing and working with data, you need to save it. This is especially important when you import from non-STATA formats, clean the data, or create new variables. Saving in `.dta` format preserves your work and allows you to load the data quickly in future sessions without re-importing.

The `save` command writes the data currently in memory to a file:

```stata
save "output/farmers_imported.dta"
```

If a file with this name already exists, STATA protects you from accidentally overwriting it by returning an error. To intentionally replace an existing file, add the `replace` option:

```stata
save "output/farmers_imported.dta", replace
```

**Never overwrite your original raw data files.** This is a fundamental principle of reproducible research {cite:p}`long2009workflow`. Your do-file should show every transformation you make to the data, starting from the original source. If you overwrite the raw data, you cannot verify your work or correct mistakes.

Follow this organization:
- Store original data files in an `input/` folder
- Save modified or cleaned data to an `output/` folder
- Use descriptive file names that indicate content and date: `peru_farmers_cleaned_2024-12-20.dta`

This practice ensures you can always return to the original data if needed, and it makes your workflow transparent to collaborators and reviewers.

:::{admonition} Versioning strategy
:class: tip
As you develop your analysis, you may create multiple versions of a dataset: one after importing, another after cleaning, a third after creating new variables. Use descriptive names that make the progression clear:

- `farmers_01_imported.dta`
- `farmers_02_cleaned.dta`
- `farmers_03_analysis_ready.dta`

This numbering system makes the workflow immediately clear when someone reads your `output/` folder or reviews your do-file.
:::

:::{figure} /_static/figures/B.02.05.1.png
---
align: center
---
Recommended folder structure.
:::

When you save data, STATA uses the format version that matches your STATA version. Older versions of STATA cannot read files saved in newer formats. If you need to share data with someone using an older STATA version, you can specify the format version:

```stata
saveold "output/farmers_compatible.dta", replace version(14)
```

This ensures compatibility, though you may lose some features available only in newer versions.

The workflow of importing, working with, and saving data embodies the reproducibility principles discussed in Chapter A.1. Your do-file documents every step: the original source file, the import command with all its options, any operations you perform, and the final saved output. Anyone with access to your do-file and source data can reproduce your exact results -- this is the foundation of credible, transparent policy research {cite:p}`christensen2019transparent`.

