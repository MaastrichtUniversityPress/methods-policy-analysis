# Handling, Cleaning, and Preparing Data

## The analyst's nightmare

Sarah Mwangi had been working as a policy analyst at Kenya's Ministry of Education for six months when she received what seemed like a straightforward assignment. The ministry was evaluating its primary school enrollment initiative, and Sarah's supervisor handed her a flash drive containing data from 234 schools across five counties. "We need an analysis by next month," her supervisor said. "The data's all there -- enrollment numbers, demographic information, test scores. Should be simple enough."

Sarah returned to her desk, inserted the flash drive, and opened the file labeled "final_data_FINAL_v3.xlsx." What appeared on her screen made her stomach sink.

The first column was titled "q3_4b_rev_final_2" -- whatever that meant. Another column read "SchoolIDNumber_2020_ver3_UPDATED." The "gender" variable showed only the numbers 1 and 2, with no indication of which was which. The age column displayed in red text (a warning sign in STATA that the data was stored as text rather than numbers) and contained entries like "15", "15 years", "refused", and "99." The household income variable showed values like "1,234.56" -- complete with commas that would prevent any mathematical calculations.

Sarah scrolled through the spreadsheet, and the problems multiplied. Some cells marked missing data with blank spaces, others with "99", still others with "N/A" or "-999." The school identification codes that she would need to merge this data with the ministry's school characteristics database didn't match -- one dataset used "SCH001" while the other used simply "1." Even the "final" dataset wasn't final; Sarah found three more versions on the flash drive, each labeled "final" with different dates and version numbers.

:::{container} placeholder
**Screenshot** of messy Excel spreadsheet showing the problems described above
:::

If Sarah tried to analyze this data in its current state, the results would be meaningless. She couldn't calculate average age from text entries. She couldn't merge datasets with mismatched identifiers. She couldn't distinguish between a household income of zero and a missing value coded as "0." Any policy recommendations based on such an analysis would be, at best, misleading -- at worst, actively harmful to the students and communities the ministry aimed to serve.

Yet Sarah also knew this situation was normal. A widely-cited survey of data scientists found that 60 percent report spending most of their time cleaning and organizing data -- and that 57 percent find it the least enjoyable part of their work {cite:p}`crowdflower2016data`. Sarah was not looking at a uniquely bad dataset. She was looking at reality. Data rarely arrives in analysis-ready form. The question was not whether the data needed cleaning, but whether Sarah knew how to clean it systematically and document her work so others could verify and trust her analysis.

This chapter teaches the skills Sarah needed -- and that you will need throughout your career in policy research. By the chapter's end, you will be able to transform messy, real-world data into a clean, well-documented, analysis-ready dataset. You will learn to rename cryptic variables into clear ones, convert improperly formatted numbers, label coded values so your output is self-explanatory, create new variables from existing data, handle missing values appropriately, and combine data from multiple sources. Most importantly, you will learn to document every step of this process so your work is transparent, replicable, and trustworthy.

Data cleaning is not a detour from "real" analysis. It is analysis -- the essential foundation that separates credible policy research from amateur mistakes. Sarah's data is messy. By the chapter's end, you will know exactly how to fix it.

:::{admonition} Your feedback is welcome!
:class: seealso no-audio
If you have criticism or advice after reading this chapter, please [share them with us](https://maastrichteducation.qualtrics.com/jfe/form/SV_1F97hKQXH0hamua?loc=Chapter%20B.04). All feedback is collected anonymously and is shared with the authors confidentially.
:::
