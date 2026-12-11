# File management and working directories

One of the most common frustrations for new STATA users has nothing to do with statistics or programming logic. Instead, it involves STATA's apparent inability to "find" files that you can clearly see on your computer. A researcher preparing an analysis of agricultural productivity in Bangladesh might have survey data sitting in a folder on their desktop, but when they try to load it into STATA, they receive an error message saying the file cannot be found. The problem is not that STATA cannot see the file -- the problem is that STATA is looking in the wrong place.

Understanding file management and working directories is essential for productive work in STATA. This section explains how STATA locates files, how to organize your research projects for efficiency and reproducibility, and how to write file paths that work across different computers and operating systems.

## Understanding the working directory

Every time you open STATA, it designates a specific folder on your computer as the **working directory**. This is the folder where STATA will look for files when you ask it to load data, and where it will save files when you ask it to save output -- unless you explicitly tell it to look elsewhere {cite:p}`long2009workflow`.

Think of the working directory as a "you are here" marker on a map. When you tell STATA to `use survey_data.dta`, STATA does not search your entire computer for a file with that name. Instead, it looks only in the working directory. If the file is somewhere else, STATA will report that it cannot find the file, even if the file exists.

**Checking your current working directory**

To see which folder STATA is currently using as the working directory, use the `pwd` command (which stands for "print working directory"):

```stata
pwd
```

When you execute this command, STATA displays the full path to the current working directory in the Results window. For example:

```stata
pwd
/Users/researcher/Documents
```

This tells you that STATA is currently looking in the `Documents` folder. If your data file is saved in a different location -- for example, in a folder called `maternal_health_kenya` -- STATA will not be able to find it until you either change the working directory or provide the full path to the file.

**Why the working directory matters**

The working directory determines:
- Where STATA looks for data files when you use commands like `use filename.dta`
- Where STATA saves files when you use commands like `save filename.dta` or `log using filename.log`
- What STATA considers the starting point when you use relative file paths (discussed in section 4.4)

Understanding and managing the working directory is crucial for reproducibility {cite:p}`long2009workflow`. If you share your do-file with a colleague but do not clearly specify the working directory, your code may work perfectly on your computer but fail completely on theirs -- even if they have all the same data files.

:::{admonition} Common pitfall: unknown working directory
:class: warning

Many beginners never check their working directory and simply hope STATA can find their files. This leads to frustration and wasted time. **Always** verify your working directory at the start of each session using `pwd`, especially when you encounter "file not found" errors.
:::

## Changing the working directory

To change the working directory, use the `cd` command (which stands for "change directory"), followed by the path to the folder you want STATA to use:

```stata
cd "path/to/your/folder"
```

For example, if you are working on a project analyzing maternal health outcomes in Ghana and your data is stored in a folder called `maternal_health_ghana` in your Documents folder, you would set the working directory like this:

**Windows:**
```stata
cd "C:/Users/researcher/Documents/maternal_health_ghana"
```

**Mac/Linux:**
```stata
cd "/Users/researcher/Documents/maternal_health_ghana"
```

After executing this command, STATA will confirm the change by displaying the new working directory. You can verify the change by running `pwd` again.

**Platform differences: critical details**

File paths are written differently on Windows, Mac and Linux systems. These differences can cause code that works on one computer to fail on another, so understanding platform-specific conventions is essential for writing portable, reproducible code.

| Aspect | Windows | Mac/Linux |
|--------|---------|-----------|
| **Path separator** | Backslash `\` or forward slash `/` | Forward slash `/` only |
| **Example path** | `C:/Users/Name/Project` | `/Users/Name/Project` |
| **Case sensitivity** | No (files and folders are not case-sensitive) | Yes (must match exact capitalization) |
| **Spaces in paths** | Must use quotes: `"My Folder"` | Must use quotes: `"My Folder"` |
| **Drive letters** | Used (e.g., `C:`, `D:`) | Not used |

**Windows users:** Although Windows traditionally uses backslashes (`\`) in file paths, STATA on Windows accepts forward slashes (`/`) as well. **We strongly recommend using forward slashes** because they work on all platforms, making your code more portable. If you must use backslashes, you need to escape them by doubling them: `"C:\\Users\\Name\\Project"`.

**Mac and Linux users:** Paths are case-sensitive. A folder named `Input` is different from a folder named `input`. This is a common source of errors when sharing code across platforms, since Windows users may not notice capitalization errors that will cause Mac/Linux code to fail.

**Handling spaces in folder names**

Folder and file names that contain spaces must be enclosed in quotation marks. Without quotes, STATA interprets each word as a separate argument and produces an error.

**Without quotes (incorrect):**
```stata
cd C:/Users/researcher/Maternal Health Ghana
```

This will produce an error:

```
Health: invalid name
r(198);
```

**With quotes (correct):**
```stata
cd "C:/Users/researcher/Maternal Health Ghana"
```

:::{admonition} Common pitfall: forgetting quotation marks
:class: warning

Forgetting to enclose file paths with spaces in quotation marks is one of the most common errors beginners make. If you see an error message like `invalid name` or `unexpected symbol`, check whether your path contains spaces and whether you have used quotes correctly.
:::

**Setting the working directory in your do-file**

Always set the working directory explicitly at the beginning of your do-file, immediately after the setup commands. This ensures that anyone running your code -- including your future self -- knows exactly where STATA should look for files.

```stata
* SETUP
clear all
set more off
capture log close

* SET WORKING DIRECTORY
cd "C:/Users/researcher/Documents/irrigation_bangladesh"
pwd  // Verify correct directory
```

Including the `pwd` command after `cd` is good practice because it provides visual confirmation in your log file that the working directory was set correctly.

## Recommended folder structure

A well-organized folder structure is essential for efficient, reproducible research {cite:p}`long2009workflow`. Rather than scattering data files, do-files, log files and output across multiple locations, create a clear, consistent structure for each research project.

We recommend the following standard structure:

```
project_name/
├── input/          # Original data files (READ ONLY)
├── code/           # Do-files
├── output/         # Modified datasets, tables
├── log/            # Log files
└── graphs/         # Visualizations
```

**Folder purposes:**

- **`input/`**: Store original, unmodified data files here. **Treat this folder as read-only.** Never overwrite files in the input folder. This ensures you can always return to your original data if something goes wrong {cite:p}`bjarkefur2021development`.

- **`code/`**: Store all do-files here. Use descriptive names like `01_import_clean.do`, `02_descriptive_stats.do`, `03_regression_analysis.do` to indicate the order in which they should be run.

- **`output/`**: Save modified datasets, cleaned data and exported tables here. Use version-controlled names (see section 4.3).

- **`log/`**: Save log files here (discussed in section 7). Keeping logs separate prevents clutter in other folders.

- **`graphs/`**: Save figures and visualizations here (covered in chapter B.4). Separating graphs makes it easier to locate them for reports or presentations.

**Example: maternal health project in Ghana**

Imagine you are conducting research on maternal health outcomes in Ghana using household survey data. Your folder structure might look like this:

```
maternal_health_ghana/
├── input/
│   ├── ghana_dhs_2022.dta
│   └── codebook_dhs_2022.pdf
├── code/
│   ├── 01_import_clean.do
│   ├── 02_create_variables.do
│   └── 03_analysis.do
├── output/
│   ├── ghana_dhs_cleaned_2024-12-15.dta
│   └── descriptive_tables.xlsx
├── log/
│   └── analysis_2024-12-15.log
└── graphs/
    ├── maternal_mortality_trends.png
    └── regional_comparison.png
```

This structure makes it immediately clear:
- Where the original data came from (`input/ghana_dhs_2022.dta`)
- What steps were taken to process it (`code/01_import_clean.do`, etc.)
- Where the cleaned data and results are stored (`output/` and `graphs/`)
- When the analysis was conducted (`log/analysis_2024-12-15.log`)

Anyone else examining this project -- including a supervisor, colleague or external reviewer -- can understand the workflow at a glance.

**Benefits of a standard folder structure**

1. **Organization**: Files are easy to locate when you return to a project after weeks or months.

2. **Collaboration**: Colleagues can navigate your project without needing detailed instructions.

3. **Reproducibility**: Clear separation between raw data (input), processing code (code), and results (output) makes the analytical pipeline transparent {cite:p}`long2009workflow`.

4. **Protection against errors**: Keeping original data in a read-only input folder prevents accidental overwriting or deletion.

5. **Portability**: If you share the entire project folder with a colleague, they can run your code by simply changing the working directory to the project folder -- all the relative paths will work correctly (see section 4.4).

:::{container} placeholder
**Screenshot** of the do-file editor window with a simple example do-file open.
:::

:::{figure} /_static/figures/B.02.04.1.png
---
align: center
---
Using folders to structure the data workflow.
:::


:::{tip} Professional practice
Many policy research organizations, including the World Bank, United Nations agencies and national statistical offices, use standardized folder structures for all projects {cite:p}`bjarkefur2021development`. Adopting this habit now will prepare you for professional research environments.
:::

**Creating your project folder structure**

You can create folders using your computer's file manager, but you can also create them directly from STATA using the `mkdir` command:

```stata
* Create project folders
mkdir "maternal_health_ghana"
mkdir "maternal_health_ghana/input"
mkdir "maternal_health_ghana/code"
mkdir "maternal_health_ghana/output"
mkdir "maternal_health_ghana/log"
mkdir "maternal_health_ghana/graphs"
```

However, most researchers find it easier to create the folder structure once using their file manager, then reuse the same template for each new project.

## File paths: absolute vs. relative

When you tell STATA to load a file, you can specify its location in two ways: using an **absolute path** or a **relative path**. Understanding the difference is crucial for writing reproducible, portable code.

**Absolute paths**

An **absolute path** specifies the complete location of a file starting from the root of your computer's file system.

**Windows example:**
```stata
use "C:/Users/researcher/Documents/irrigation_bangladesh/input/survey_data.dta", clear
```

**Mac/Linux example:**
```stata
use "/Users/researcher/Documents/irrigation_bangladesh/input/survey_data.dta", clear
```

Absolute paths have one major advantage: they work no matter what the current working directory is. If you execute the command above, STATA will find the file regardless of where you set the working directory.

However, absolute paths have a critical disadvantage for reproducible research: **they are not portable.** Your colleague's computer will not have a folder called `/Users/researcher/Documents/irrigation_bangladesh`. Their username is different, or they may be using Windows instead of Mac. If you share a do-file that uses absolute paths, it will fail on anyone else's computer -- and possibly even on your own computer if you move the project folder or switch to a new computer {cite:p}`long2009workflow`.

**Relative paths**

A **relative path** specifies the location of a file relative to the current working directory.

Suppose your working directory is set to:
```stata
cd "C:/Users/researcher/Documents/irrigation_bangladesh"
```

You can then load data using a relative path:
```stata
use "input/survey_data.dta", clear
```

STATA interprets this as "look in the `input` subfolder inside the current working directory." This achieves the same result as the absolute path above, but the code is now portable. If your colleague downloads the `irrigation_bangladesh` folder to their computer and sets their working directory to that folder, the exact same code will work -- even if their username is different, even if they are using Mac instead of Windows.

**Relative paths and folder navigation**

Relative paths can refer to files in subfolders (as shown above), in the current folder, or in parent folders:

```stata
* File in the current working directory
use "data.dta", clear

* File in a subfolder
use "input/survey_data.dta", clear

* File in a parent folder
use "../other_project/data.dta", clear

* File in a sibling folder (go up one level, then into another folder)
use "../other_project/input/data.dta", clear
```

The notation `..` means "go up one level to the parent folder."

**Best practice: set working directory, then use relative paths**

The recommended workflow combines the two approaches:

1. Set the working directory to your project folder at the start of your do-file using an absolute path
2. Use relative paths for all subsequent file operations

```stata
/*==============================================================================
Analysis: Irrigation and Agricultural Productivity in Bangladesh
Author: [Your Name]
Date: 2024-12-23
Data: Bangladesh Agricultural Census 2023
==============================================================================*/

* SETUP
clear all
set more off
capture log close

* SET WORKING DIRECTORY (absolute path -- change this for your computer)
cd "C:/Users/researcher/Documents/irrigation_bangladesh"
pwd  // Verify

* START LOG (relative path)
log using "log/analysis_2024-12-23.log", replace

* LOAD DATA (relative path)
use "input/agricultural_census_2023.dta", clear

* ANALYSIS
// Analysis code here

* SAVE RESULTS (relative path)
save "output/cleaned_data.dta", replace

* CLOSE LOG
log close
```

This approach has important advantages:

1. **Portability**: Anyone using your code only needs to change **one line** -- the `cd` command at the top -- to make the entire do-file work on their computer. All the relative paths will automatically work.

2. **Clarity**: The folder structure is visible in the relative paths (`input/`, `output/`, `log/`), making the workflow easy to follow.

3. **Reproducibility**: The explicit working directory setting at the top of the do-file documents exactly where the code expects to find files {cite:p}`long2009workflow`.

:::{admonition} Common pitfall: mixing absolute and relative paths
:class: warning

Some beginners set the working directory but continue using absolute paths throughout their do-file. This undermines portability. Once you set the working directory, **consistently use relative paths** for all file operations.
:::

**Making your code work across platforms**

If you collaborate with researchers using different operating systems, you can make your code more portable by using STATA's forward slash (`/`) convention for all paths -- even on Windows -- and by providing commented alternatives for different platforms:

```stata
* SET WORKING DIRECTORY
* Windows users:
cd "C:/Users/researcher/Documents/irrigation_bangladesh"

* Mac/Linux users (uncomment and modify):
* cd "/Users/researcher/Documents/irrigation_bangladesh"
```

Your colleagues can then comment out the Windows path and uncomment the Mac path (adjusting the username as needed).

An even more sophisticated approach uses STATA's `c(os)` system variable to detect the operating system automatically:

```stata
* SET WORKING DIRECTORY (automatic platform detection)
if c(os) == "Windows" {
    cd "C:/Users/researcher/Documents/irrigation_bangladesh"
}
else {
    cd "/Users/researcher/Documents/irrigation_bangladesh"
}
pwd
```

This allows the same do-file to run on both Windows and Mac/Linux without modification -- though you must still adjust the username for each computer.

