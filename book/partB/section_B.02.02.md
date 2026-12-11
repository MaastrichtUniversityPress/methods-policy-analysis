# The STATA environment

When you first open STATA, you're greeted with what might seem like an overwhelming array of windows, buttons, and blank spaces. Unlike point-and-click software such as Excel or SPSS, STATA's interface is designed around a different philosophy: every action you take should be documented, reproducible, and auditable. This design choice reflects the software's origins in academic research and its widespread adoption by policy organizations that demand transparency and accountability.

Understanding the STATA environment is not just about learning where things are located on your screen -- it's about understanding a workflow that will make your policy analysis more rigorous, your findings more credible, and your work more valuable to decision-makers. In this section, we'll explore the main components of STATA's interface and how they work together to support reproducible research.

## Main windows overview

STATA's interface consists of five primary windows, each serving a distinct function in your analytical workflow. Think of these windows as different workspaces in a policy research office: some are for active work, others for reference, and still others for keeping records.

:::{container} placeholder
Annotated **screenshot**  of STATA interface showing all five main windows.
:::

### The Results window

The **Results window** occupies the largest area of your screen (typically the top-left or center). This is where STATA displays the output of every command you run. When you ask STATA to calculate the average household income across different regions, summarize education enrollment rates, or count the number of health facilities in a province, the answer appears here.

The Results window serves as your analytical record. Imagine you're analyzing the impact of a school feeding program across 50 districts. You run several commands to calculate participation rates, average test scores, and budget allocations. Each result appears in this window, creating a chronological record of your exploration. You can scroll back through this window to review earlier results, though for permanent documentation you'll want to use log files (covered in section 7).

The text in the Results window uses different colors to help you quickly understand what happened:
- Commands you executed appear in one color
- Results and output appear in another
- Error messages (yes, you'll see these -- everyone does) appear distinctly to catch your attention

### The Command window

The **Command window** is a small input field typically located at the bottom-left of your screen. This is where you can type individual commands directly for immediate execution. Press Enter, and STATA runs the command immediately, displaying results in the Results window above.

Think of the Command window as a scratch pad for quick checks. You're writing a report on maternal health outcomes and need to quickly verify how many respondents in your survey reported hospital births. You could type `count if birth_location == "hospital"` in the Command window, press Enter, and get an immediate answer without opening any other files.

However -- and this is important -- the Command window is best used for quick, exploratory questions. For any analysis you need to reproduce, document, or share, you should use do-files (see section 2.2). Policy work requires reproducibility: your ministry director, a parliamentary committee, or peer reviewers may ask you to explain exactly how you reached your conclusions. Commands typed only in the Command window leave no permanent record.

### The Variables window

The **Variables window**, located on the right side of your screen, displays a list of all variables in your currently loaded dataset. When you're working with a national health survey containing 200 variables, this window becomes your roadmap.

Each variable appears with two pieces of information:
- **Variable name**: The short identifier STATA uses in commands (e.g., `hh_income`, `educ_level`, `region_code`)
- **Variable label**: A longer, human-readable description (e.g., "Household monthly income in local currency", "Highest education level completed", "Administrative region code")

Suppose you're analyzing labor force data from a national statistics office. The Variables window might show:

```
age                Person's age in years
gender             Gender of respondent
employ_status      Current employment status
sector             Economic sector of employment
wage_monthly       Monthly wage in local currency
hours_week         Typical hours worked per week
```

You use the variable **name** when writing STATA commands, but the **label** helps you remember what each variable represents. This distinction matters because variable names must be brief and cannot contain spaces, while labels can be descriptive and detailed.

### The Properties window

Directly below the Variables window sits the **Properties window**, which displays detailed information about whichever variable you've selected in the Variables window above. Click on any variable, and the Properties window reveals:
- The variable type (numeric or string)
- Storage format
- Value labels (if defined)
- Notes (if any have been added)

This window becomes particularly useful when working with coded variables. Many policy datasets use numeric codes to represent categories: perhaps `1` means "Urban", `2` means "Rural", and `3` means "Peri-urban" for a residence type variable. The Properties window shows you these mappings without needing to consult a separate codebook.

For example, working with an education dataset, you might click on a variable called `school_type`. The Properties window might reveal that values are coded as: `1 = "Government primary"`, `2 = "Government secondary"`, `3 = "Private primary"`, `4 = "Private secondary"`. This information is essential for correctly interpreting your analysis.

### The History window

The **History window** (sometimes called the Review window) typically appears at the bottom-right or bottom-left of your screen. This window maintains a running list of every command you've executed during your current STATA session, in chronological order.

Think of the History window as STATA's memory of your current session. You can:
- Scroll through to see what commands you ran earlier
- Click on any previous command to run it again
- Right-click to copy commands for use elsewhere

The History window is particularly helpful when you're still learning STATA's syntax. You ran a command an hour ago that worked perfectly, but now you can't quite remember the exact phrasing -- scroll through your History to find it. However, note that the History window only persists for your current session. Once you close STATA, this history is lost unless you've been saving your work in a do-file.

## The do-file editor

If STATA's five main windows form the foundation of your workspace, the **do-file editor** is where the real work of reproducible policy research happens. A do-file is a plain text file containing STATA commands -- essentially a script that tells STATA exactly what to do, step by step.

### Why do-files are essential

Consider this scenario: You're working for a ministry of health, analyzing vaccination coverage data to inform policy decisions. You spend a week importing data, cleaning variables, calculating coverage rates by region, generating tables, and creating visualizations. Your findings show concerning gaps in rural areas, and you submit a policy brief recommending targeted interventions.

Three months later, a legislative committee questions your methodology. They want to see exactly how you calculated coverage rates. Or perhaps new data arrives and you need to update your analysis. Or a colleague needs to perform a similar analysis for a different health program.

If you did all your work by clicking through menus and typing one-off commands in the Command window, you're in trouble. You likely can't remember every step you took, every decision you made, every filter you applied. You cannot easily reproduce your results, verify your calculations, or share your methods.

This is why do-files exist. A do-file is a complete, documented record of your analysis from start to finish. It operationalizes the principle of **replicability** we discussed in Chapter A.1 {cite:p}`statacorp2023user` -- anyone, including your future self, can run your do-file and obtain exactly the same results.

Every professional policy analysis should be done through do-files. No exceptions.

### Opening the do-file editor

To open a new do-file, you have two options:
1. Type `doedit` in the Command window and press Enter
2. Click the do-file editor icon in the toolbar (it looks like a pencil and paper)

Either method opens a new window -- the do-file editor -- which looks like a simple text editor. And in many ways, that's exactly what it is. But this simple text editor is the most powerful tool in your policy research arsenal.

:::{container} placeholder
**Screenshot** of the do-file editor window with a simple example do-file open.
:::

### Interface features

The do-file editor includes several features designed to make your work easier:

**Line numbers**: Each line is numbered on the left margin. This helps when debugging errors (STATA will tell you "error in line 23") and when discussing code with colleagues ("The issue is in line 45").

**Syntax highlighting**: STATA automatically colors different elements of your code:
- Commands (like `use`, `generate`, `summarize`) appear in blue
- Text strings (like file paths or variable labels) appear in red or orange
- Comments appear in green (more on comments in section 3)
- Numbers and operators have their own colors

This color-coding helps you spot errors before running your code. If you type a command and it doesn't turn blue, you probably misspelled it.

**Execute button**: The toolbar includes an Execute button (or you can use Ctrl+D on Windows, Cmd+D on Mac). To run code from your do-file:
1. Highlight the line(s) you want to run
2. Click Execute (or use the keyboard shortcut)
3. STATA executes those commands and displays results in the Results window

You can run one line, several lines, or your entire do-file at once. While developing your code, you'll typically run sections at a time. When you're finished, you should be able to run the entire do-file from top to bottom without errors, reproducing your complete analysis.

**Saving do-files**: Do-files are saved with a `.do` extension. You should save them frequently and use descriptive names that indicate their purpose:
- `import_health_survey_2024.do`
- `analyze_school_enrollment.do`
- `clean_household_income_data.do`

Save your do-files in a dedicated folder (we recommend a `code/` folder within your project directory -- see section 4 for file organization strategies).

## Data editor vs. data browser

STATA provides two ways to view your data in a spreadsheet-like format: the **Data Editor** and the **Data Browser**. Understanding the difference between these two tools is critical for maintaining the reproducibility of your research.

### The Data Browser: Safe viewing

The **Data Browser** allows you to view your data in a familiar spreadsheet format without being able to make changes. It's read-only. To open it:
- Click the Data Browser icon (a spreadsheet with a magnifying glass) in the toolbar, or
- Type `browse` in the Command or do-file window

Use the Data Browser whenever you want to inspect your data:
- Checking whether values look reasonable (Are incomes in the expected range? Are there suspicious outliers?)
- Verifying that a recoding worked correctly
- Exploring patterns in your data
- Double-checking specific observations

The Data Browser is safe because it cannot change your data. Click, scroll, and explore all you want -- you're just looking, not touching.

### The Data Editor: A reproducibility hazard

The **Data Editor** looks nearly identical to the Data Browser, but with one crucial difference: it allows you to manually edit data values. To open it:
- Click the Data Editor icon (a spreadsheet with a pencil) in the toolbar, or
- Type `edit` in the Command or do-file window

The Data Editor allows you to click on any cell and change its value, just like in Excel. You might think: "That's convenient! I can just click and fix errors directly."

**Don't do it.**

Using the Data Editor to manually change data is one of the most dangerous habits in data analysis, and here's why:

**Reproducibility**: When you manually edit a value, there's no record of what you changed. Your analysis cannot be reproduced. If someone asks, "How did you handle that outlier?" or "Why is this observation different?", you have no documentation of your decision.

**Auditability**: Policy research is often subject to scrutiny. Parliamentary committees, audit offices, peer reviewers, or the media may examine your work. Manual data changes are invisible to them. This erodes trust in your findings.

**Error propagation**: Imagine you're analyzing poverty data and you manually change several household income values that seemed incorrect. Later, you discover those values were actually coded in a different currency than you realized -- they weren't errors at all. But now you can't remember which values you changed or what the originals were. Your dataset is corrupted and you may need to start over.

**Collaboration**: If you share your dataset with colleagues after making manual edits, they have no idea what you changed. If you send them your do-file to reproduce your analysis, it won't work because their data is different from yours.

:::{admonition} Common Pitfall: The Manual Edit Trap
:class: warning

**Scenario**: You're analyzing an education survey and notice that one school reports 500 students in Grade 1 but only 50 in Grade 2. That seems wrong -- probably a data entry error. Your instinct might be to open the Data Editor, click on that cell, and type what you think is the correct value (maybe 500 for both grades, or 50 for both).

**Why this is dangerous**:
- You've now modified your original data with no record of what changed
- You based the correction on an assumption that might be wrong (maybe there really is an unusual enrollment pattern)
- If anyone questions this observation in your analysis, you cannot explain what happened
- If you need to revert your change, you can't because you don't remember the original value

**The reproducible alternative**: Write a command in your do-file to address the issue:

```stata
* Flag suspicious enrollment pattern for investigation
list school_name grade1_enroll grade2_enroll if grade1_enroll > 400 & grade2_enroll < 100

* After verification with data source, recode if needed
replace grade2_enroll = 500 if school_id == 237  // Confirmed as typo by district office 2024-02-15
```

Now your decision is documented, explained, and reproducible. Anyone reviewing your work can see exactly what you did and why.
:::

### The golden rule: All changes in code

The principle is simple: **every change to your data must be made through STATA commands in your do-file, not through manual clicking**.

If you find an error or need to modify a value:
1. Write a STATA command to make the change
2. Add a comment explaining why
3. Keep your original data file untouched

This way, your do-file contains a complete audit trail. Anyone can see what you did, verify it was appropriate, and reproduce your results exactly.

There is essentially only one acceptable use of the Data Editor: creating small example datasets for teaching or testing purposes. For all actual policy research, treat the Data Editor as if it doesn't exist. Use the Data Browser for viewing, and use STATA commands for any modifications.

