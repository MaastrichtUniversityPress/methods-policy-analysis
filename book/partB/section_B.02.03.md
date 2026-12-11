# Working with `.do` files

If you have worked with statistical software before, you may be familiar with programs that rely on menus and buttons -- point-and-click interfaces that guide you through analysis step by step. STATA can work this way too, but doing so undermines one of the most important principles in policy research: **reproducibility**. When you click through menus to analyze data, there is no record of exactly what you did. If someone asks you to verify your results, or if you need to repeat the analysis with updated data, you will struggle to remember the precise sequence of clicks you used.

Do-files solve this problem. A **do-file** is a plain text file that contains all the STATA commands needed to complete an analysis from start to finish. Think of it as a recipe: anyone who follows the instructions should be able to produce the same result. This makes your work transparent, verifiable, and -- most importantly -- reproducible.

In this section, you will learn what do-files are, how to create them, and how to structure them for professional policy research.

## What is a do-file?

A do-file is simply a text file with a `.do` extension that contains STATA commands. When you execute a do-file, STATA reads each line and runs the commands in order, producing the same results every time (assuming you use the same data). This is fundamentally different from clicking through menus, where each step happens once and then disappears into memory.

The benefits of working with do-files are substantial:

**Reproducibility**: Do-files create a permanent record of every step in your analysis. If a colleague questions your findings, you can share your do-file and data so they can verify your work. If you need to update your analysis when new data arrives, you simply run the same do-file again. This addresses the replicability criterion we discussed in chapter A.1 -- your analysis can be independently verified by others {cite:p}`long2009workflow`.

**Documentation**: A well-written do-file includes comments explaining what you are doing and why. This helps your collaborators understand your work, and it helps your future self remember what you were thinking when you wrote the code. Policy research often spans months or years, and documentation ensures continuity even as team members change.

**Efficiency**: While it takes time to write a do-file for your first analysis, subsequent analyses become much faster. Need to repeat the same analysis for five different countries? Run the same do-file five times with different datasets. Need to make a small adjustment to your methodology? Change one line in your do-file rather than clicking through fifty menu options.

**Collaboration and peer review**: Do-files make it easy to share your work with others. Rather than writing lengthy explanations of what you did, you can share a do-file that shows exactly what you did. This transparency builds trust in your findings and allows others to build on your work.

Consider a practical example. In 2019, researchers at the World Bank analyzed the impact of a conditional cash transfer program in Indonesia. The analysis involved importing survey data from multiple waves, cleaning variables, constructing outcome measures, running regression models, and producing tables. The entire analysis was documented in do-files that the research team could run, modify, and share. When peer reviewers requested additional robustness checks, the team could add new code to their existing do-files rather than starting over. This is the standard of professional policy research, and it begins with developing good do-file habits now.

:::{admonition} Common pitfall
:class: warning
Some students initially resist using do-files, preferring to work interactively by typing commands directly into the Command window or clicking through menus. This feels faster at first, but it creates serious problems later. Without a do-file, you cannot reproduce your work, you cannot share it with others, and you cannot document what you did. Make do-files a non-negotiable part of your workflow from day one. Your future self -- and your collaborators -- will thank you.
:::

## Creating your first do-file

Let us create a simple do-file to see how the process works. We will start with something very basic, then build up to more complex examples.

### Opening the do-file editor

To create a do-file, you need to open STATA's do-file editor. There are two ways to do this:

1. **Using the command window**: Type `doedit` and press Enter
2. **Using the toolbar**: Click the "Do-file Editor" icon (it looks like a pencil and paper)

Either method opens a new window called the Do-file Editor. This is where you will write your STATA code.

:::{container} placeholder
Annotated **screenshot** showing the do-file editor icon in the toolbar.
:::

The do-file editor looks like a simple text editor, similar to Notepad or TextEdit. You will notice a few features:

- **Line numbers**: Each line is numbered on the left side, which helps when debugging errors
- **Syntax highlighting**: STATA commands appear in different colors, making code easier to read
- **Execute button**: A toolbar button (often showing as a page with an arrow) that runs your code
- **File menu**: Standard options to save, open, and close files

### Writing and executing your first command

Let us write a very simple command. In the do-file editor, type the following:

```stata
display "Hello, policy world!"
```

This command tells STATA to display a message in the Results window. The `display` command is useful for printing text, numbers, or the results of calculations.

Now save your do-file. Go to File → Save As, and save it with the name `first_dofile.do`. Make sure to save it in a location you can easily find -- we will discuss file organization in the next section, but for now, your Documents folder or Desktop is fine.

To execute this code, you need to highlight it. Click at the beginning of the line, then drag to the end so the entire line is selected. Now click the Execute button in the toolbar (or use the keyboard shortcut).

:::{container} placeholder
Annotated **screenshot** showing the do-file editor with the display command highlighted
:::

The keyboard shortcut for executing highlighted code depends on your operating system:

| Operating system | Keyboard shortcut |
|-----------------|-------------------|
| Windows | Ctrl + D |
| Mac | Cmd + Shift + D |

When you execute the code, look at the Results window in the main STATA interface. You should see:

```
. display "Hello, policy world!"
Hello, policy world!
```

The first line (beginning with a dot) shows the command you ran. The second line shows the output. Congratulations -- you have just run your first do-file!

:::{admonition} Try it yourself
:class: tip

Modify your do-file to display a different message. Try adding a second `display` command on a new line. Highlight both lines and execute them together. Notice how STATA runs them in order.
:::

### Understanding the execution process

When you highlight code in the do-file editor and click Execute, STATA copies those commands to the Command window and runs them. You can think of the do-file editor as a way to prepare and organize commands before sending them to STATA.

This is different from typing commands directly into the Command window. Commands typed in the Command window run immediately and then disappear (though they are saved in the History window). Commands written in a do-file are permanent -- you can run them again and again, modify them, and share them with others.

For the remainder of this book, we will always work with do-files rather than typing commands directly. This ensures that everything you do is documented and reproducible.

## Adding comments

Code is read far more often than it is written. You might write a do-file once, but you will read it many times: when you debug it, when you modify it, when you explain it to a colleague, and when you return to it months later. **Comments** are notes to yourself and others that explain what the code does and why.

STATA ignores comments when executing code -- they exist purely for human readers. This means you can write comments in plain language without worrying about STATA syntax.

### Three types of comments

STATA recognizes three types of comments, each useful in different situations.

**1. Line comments (asterisk)**

If you put an asterisk `*` at the beginning of a line, STATA treats the entire line as a comment:

```stata
* This line is a comment and will be ignored
* You can write anything here
display "This line will run"
```

Line comments are useful for writing multi-line explanations or temporarily disabling code without deleting it.

**2. Inline comments (double slash)**

If you put `//` anywhere in a line, STATA treats everything after it as a comment but still executes the code before it:

```stata
display "Hello" // This comment explains what the command does
summarize income // Show summary statistics for income variable
```

Inline comments are useful for brief explanations next to specific commands.

**3. Block comments (slash-asterisk)**

For longer comments spanning multiple lines, you can use `/*` to start the comment and `*/` to end it:

```stata
/*
This is a longer comment that spans multiple lines.
Use this style for detailed explanations of complex code sections.
Everything between the opening and closing markers is ignored.
*/
display "This line will run"
```

Block comments are useful for headers, detailed documentation, and temporarily disabling multiple lines of code.

### Best practices for commenting

Effective comments make code readable without cluttering it. Here are some guidelines:

**Comment the purpose, not the obvious syntax**: Do not simply restate what the code does in technical terms. Instead, explain why you are doing it.

Poor comment:
```stata
summarize age // Summarize the variable age
```

Better comment:
```stata
summarize age // Check age distribution before filtering sample to adults
```

**Use comments to structure your do-file**: Divide your code into logical sections with clear headers. This makes it easy to navigate long do-files.

```stata
********************************************************************************
* Data preparation
********************************************************************************

* Load raw survey data
use "household_survey_2024.dta", clear

* Keep only completed interviews
keep if interview_status == 1

********************************************************************************
* Analysis
********************************************************************************

* Calculate poverty rates by region
tabulate region poverty_indicator
```

**Include metadata at the top of your do-file**: Start every do-file with a header explaining what it does, who wrote it, when, and what data it uses. This context is invaluable when you or someone else returns to the code later.

```stata
/*==============================================================================
Project: Education access and household income
Purpose: Analyze relationship between parental education and child enrollment
Author:  [Your name]
Date:    December 23, 2025
Data:    Household survey 2024 (household_survey_2024.dta)
Notes:   Analysis for Ministry of Education policy brief
==============================================================================*/
```

**Explain non-obvious decisions**: If you make a choice that requires justification, document it. For example:

```stata
* Drop households with missing income data rather than imputing
* because missingness is correlated with urban residence (see memo dated Dec 5)
drop if missing(income)
```

### Example: well-commented versus poorly commented code

Here is the same analysis written with poor comments and with good comments.

**Poorly commented code:**

```stata
use data.dta, clear
keep if age >= 18
gen employed = .
replace employed = 1 if work == 1
replace employed = 0 if work == 0
tab employed
```

**Well-commented code:**

```stata
/*==============================================================================
Employment analysis for working-age population
Author: Policy Analyst, Ministry of Labor
Date: December 23, 2025
==============================================================================*/

* Load household survey data
use "household_survey_2024.dta", clear

* Restrict sample to working-age adults (18 and over)
keep if age >= 18

* Create binary employment indicator
* Note: Original variable "work" is coded 1=employed, 0=not employed, .=missing
generate employed = .
replace employed = 1 if work == 1
replace employed = 0 if work == 0

* Display employment rate for working-age population
tabulate employed
```

The well-commented version takes slightly longer to write, but it is dramatically easier to understand. When you return to this code in six months, or when you share it with a colleague, the comments will save substantial time and prevent confusion.

## Do-file structure

Professional do-files follow a consistent structure that makes them reliable, readable, and reproducible. While you can technically write commands in any order, following a standard template helps prevent errors and makes your code easier to understand.

The template below is adapted from STATA workflow best practices {cite:p}`long2009workflow` and is widely used in policy research organizations. You should use this structure for all of your do-files, even simple ones. As you practice, it will become automatic.

### Recommended template

```stata
/*==============================================================================
Project: [Project Name]
Purpose: [Brief description]
Author:  [Your Name]
Date:    [Date Created]
Data:    [Data source/file]
==============================================================================*/

********************************************************************************
* Setup
********************************************************************************

clear all              // Clear memory
set more off          // Disable pause for --more-- messages
capture log close     // Close any open log files

********************************************************************************
* Set working directory
********************************************************************************

cd "/path/to/project/folder"

********************************************************************************
* Start log file
********************************************************************************

log using "log/analysis_log.log", replace

********************************************************************************
* Load data
********************************************************************************

use "input/dataset.dta", clear

********************************************************************************
* Analysis
********************************************************************************

// Your analysis code here with clear section headers

* Example: Descriptive statistics
summarize income age education

* Example: Cross-tabulation
tabulate region employed

********************************************************************************
* Save results (if applicable)
********************************************************************************

// save "output/modified_data.dta", replace

********************************************************************************
* Close log file
********************************************************************************

log close

/*==============================================================================
End of do-file
==============================================================================*/
```

### Explanation of each component

Let us walk through each section of this template to understand why it is structured this way.

**Header (lines 1-6)**: The header provides essential metadata. Anyone opening this do-file should immediately understand what it does, who wrote it, when, and what data it uses. This documentation is especially important in policy organizations where projects span years and staff turnover is common. If someone inherits your project, this header tells them where to start.

**Setup (lines 8-13)**: The setup section prepares STATA for analysis.

- `clear all` removes any data or stored results from memory, giving you a fresh start. This prevents confusion from previous work sessions.
- `set more off` disables STATA's default behavior of pausing when output fills the screen. This is essential when running do-files, because you do not want to manually press a key every time output scrolls.
- `capture log close` closes any log files that might be open from a previous session. The `capture` prefix prevents an error message if no log file is actually open. We will discuss log files in detail in section 7.

**Working directory (lines 15-19)**: Setting the working directory tells STATA where to look for files. Once you set the working directory, you can use relative file paths (like `input/dataset.dta`) instead of absolute paths (like `C:/Users/YourName/Documents/Project/input/dataset.dta`). This makes your code portable -- it will work on different computers without modification. We will explore file paths in detail in section 4.

**Log file (lines 21-25)**: Starting a log file creates a record of everything STATA does during this session. Log files are essential for reproducibility and documentation. We will cover logging in section 7.

**Load data (lines 27-31)**: This section imports the data you will analyze. The `clear` option replaces any data currently in memory.

**Analysis (lines 33-44)**: This is where your actual analysis happens. Use clear section headers and comments to organize your work. For long analyses, you might have multiple subsections here (data cleaning, descriptive statistics, regression models, robustness checks, etc.).

**Save results (lines 46-50)**: If you modify the dataset during analysis, save the modified version with a new filename. The commented-out example shows how to do this. Notice that we save to an `output/` folder, never overwriting the original data in the `input/` folder.

**Close log file (lines 52-56)**: Always close your log file at the end of the session. This ensures all output is written to disk.

**Footer (lines 58-60)**: The footer marks the end of the do-file. This is helpful when reviewing long log files -- you can quickly see where the code ends.

### Why this structure matters

This structure might seem overly formal for simple analyses, but it serves several important purposes:

**Prevents errors**: By always clearing memory and closing logs at the start, you avoid problems caused by leftover data or open files from previous sessions.

**Ensures reproducibility**: Every step is documented in order. Someone else can run your do-file and get identical results.

**Supports collaboration**: The consistent structure makes it easy for colleagues to understand your work, even if they did not write the original code.

**Builds professional habits**: Policy organizations expect this level of documentation. Developing these habits now will serve you throughout your career.

:::{admonition} International perspective
Whether you work for a ministry in Nairobi, a research institute in Bangkok, or an NGO in Lima, the principles of reproducible research are the same. The structure shown here is used by the World Bank, UN agencies, and national statistical offices worldwide. Learning it now gives you a professional skill that transcends borders.
:::


:::{admonition} Try it yourself 
:class: tip

**Exercise 3.2**

Create a new do-file using the template structure above. Fill in the header with information about a hypothetical project (for example, analyzing education outcomes in your country). Add at least one simple command in the analysis section (like `display "Analysis complete"`). Save the file and run it to make sure it executes without errors.
:::

### Adapting the template

As you gain experience, you will adapt this template to suit different types of analyses. For example:

- Data cleaning scripts might have a more elaborate "Analysis" section with subsections for each cleaning step
- Simple descriptive analyses might not need to save modified data
- Projects using multiple datasets might have several "Load data" sections

The key principle remains constant: your do-file should clearly document every step from raw data to final results.

### Common mistakes to avoid

**Forgetting to save the do-file**: Do-files are just text files, and they are not saved automatically. Use File → Save or Ctrl+S (Windows) / Cmd+S (Mac) regularly.

**Not testing the do-file from start to finish**: After writing a do-file, clear STATA's memory and run the entire file from the beginning to make sure it works. Errors often creep in when you develop code interactively and then assemble it into a do-file.

**Using absolute file paths**: Hardcoding full file paths (like `C:/Users/YourName/Project/data.dta`) makes your code non-portable. Set a working directory instead and use relative paths.

**Mixing interactive work and do-file work**: Decide whether you are working interactively (exploring data by typing commands in the Command window) or writing a do-file. Do not do both simultaneously, or you will lose track of which commands are documented.

