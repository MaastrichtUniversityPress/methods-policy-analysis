# Exporting graphs for reports and presentations

Creating effective visualizations in STATA is only half the battle -- to communicate your findings, you need to export graphs in formats suitable for reports, presentations, and publications. This section covers the essential technical aspects of saving and exporting graphs from STATA.

## Understanding file formats

When exporting graphs from STATA, you need to choose an appropriate file format. The two main categories are vector formats and raster formats, each suited to different purposes.

**Vector formats** store graphs as mathematical instructions for drawing shapes and lines. This means they can be scaled to any size without losing quality -- a graph that looks sharp in a policy brief will look equally sharp on a conference poster. STATA's primary vector export format is PDF, which works seamlessly with word processors, presentation software, and professional typesetting systems.

**Raster formats** store graphs as grids of colored pixels. They have a fixed resolution, so enlarging them beyond their original size will make them appear blurry or pixelated. The most common raster format is PNG, which produces high-quality images suitable for web display and presentations when exported at appropriate resolution.

For most policy research work, PDF is the preferred format. Use PNG when you specifically need a raster image (for example, when inserting graphs into web-based dashboards or when file size is a concern). Other formats -- TIFF for academic publications, EPS for legacy publishing systems -- are available but rarely necessary for routine policy work.

## Exporting graphs in STATA

STATA offers two approaches to saving graphs. The first saves graphs during creation using the `saving()` option, which creates files in STATA's native `.gph` format. While useful for preserving graphs within your STATA workflow, this format requires STATA to view and is unsuitable for inclusion in documents.

The second and more practical approach uses the `graph export` command to save the most recently created graph in formats you can use in reports and presentations. This is the method we recommend.

### Basic export workflow

Consider a policy-relevant example: you have analyzed child vaccination data from the Ethiopia Socioeconomic Survey (part of the LSMS program) and created a box plot comparing vaccination coverage rates across the country's regions. After creating and refining your graph, you export it with a single command:

```stata
// Create the graph
graph box vaccination_rate, over(region) ///
  title("Vaccination coverage varies substantially across Ethiopian regions") ///
  ytitle("Vaccination rate (%)") ///
  note("Source: Ethiopia Socioeconomic Survey 2023 (LSMS)")

// Export to PDF for your policy brief
graph export "vaccination_by_region.pdf"
```

The `graph export` command takes the filename as its argument. STATA determines the format from the file extension you provide (`.pdf`, `.png`, `.tiff`, or `.eps`).

### Controlling export quality

For PDF exports, STATA automatically produces high-quality vector graphics suitable for printing and professional publication. No additional options are typically needed.

For PNG exports, you should specify the width in pixels to ensure adequate resolution. A width of 2000 pixels works well for most purposes:

```stata
// Export the same graph as PNG for a presentation
graph export "vaccination_by_region.png", width(2000)
```

Higher widths produce larger files with better quality when enlarged; lower widths create smaller files that may appear blurry at large sizes. For graphs destined for PowerPoint presentations or web display, widths between 1500 and 2500 pixels typically strike a good balance between quality and file size.

### Managing files

If you run the same export command twice, STATA will refuse to overwrite the existing file and return an error. Use the `replace` option to intentionally overwrite previous versions:

```stata
// Overwrite the previous export
graph export "vaccination_by_region.pdf", replace
```

This is particularly useful when iterating on graph designs. You might create a graph, export it, review how it appears in your document, make adjustments, and export again with `replace` to update the file.

### Practical workflow

In practice, your workflow for creating presentation-ready graphs should follow this sequence:

1. Create the graph in STATA with basic commands
2. View it in the STATA graph window
3. Refine labels, titles, and design options
4. When satisfied with the appearance, export using `graph export`
5. Verify the exported file appears as expected
6. Insert the file into your document or presentation

Here is the complete workflow for our vaccination example:

```stata
// Step 1-3: Create and refine the graph
graph box vaccination_rate, over(region) ///
  title("Vaccination coverage varies substantially across Ethiopian regions") ///
  ytitle("Vaccination rate (%)") ///
  note("Source: Ethiopia Socioeconomic Survey 2023 (LSMS)") ///
  scheme(s1mono)

// Step 4: Export to PDF for the policy brief
graph export "fig1_vaccination_by_region.pdf", replace

// Also export PNG version for the PowerPoint presentation
graph export "fig1_vaccination_by_region.png", width(2000) replace
```

Notice the systematic filename (`fig1_vaccination_by_region`) that makes the graph's content clear and includes a figure number for easy reference in text.

## Quality verification

After exporting, always verify the quality of your graph file before including it in your final document. The most common issues and how to check for them:

**Text readability**: Open the exported file and view it at the size it will appear in your final document. Are axis labels, titles, and numbers clearly legible? If text appears too small, you may need to increase font sizes in the original STATA graph or export PNG files at higher resolution.

**Color rendering**: Verify that colors appear as you intended. Some color schemes that look good in STATA's graph window may appear differently when exported, particularly when viewed on different screens or printed. If your graph will be printed in black and white, check how it appears without color -- schemes like `s1mono` are designed specifically for grayscale printing.

**Overall appearance**: Does the exported graph maintain the same proportions and layout as the version you saw in STATA? Occasionally, very complex graphs with unusual aspect ratios may export differently than they appear on screen.

For critical documents -- reports going to senior policymakers, submissions to academic journals, or presentations to international audiences -- consider exporting a test version, inserting it into your document, and reviewing it carefully before finalizing your work.

:::{tip} STATA tip
Build graph export commands directly into your do-files along with the commands that create the graphs. This ensures your workflow is reproducible -- when you update your data or refine your analysis, you can regenerate all your exported graphs by simply re-running the do-file. This saves substantial time during the revision process and ensures consistency across all your figures.
:::

## Common export scenarios

Different policy research contexts require different export approaches. Here are solutions to common scenarios:

**Multiple versions for different audiences**: Export the same graph in multiple formats or with different design schemes to suit different contexts:

```stata
// Create the graph once
graph box vaccination_rate, over(region) ///
  title("Vaccination coverage by region") ///
  ytitle("Vaccination rate (%)")

// Export formal version for written brief (grayscale, PDF)
graph export "brief_fig1.pdf", replace

// Export color version for presentation (PNG)
graph export "presentation_fig1.png", width(2000) replace
```

**Series of related graphs**: When creating multiple related visualizations, use systematic filenames that reflect their sequence and content:

```stata
// Vaccination coverage
graph box vaccination_rate, over(region)
graph export "fig1_vaccination.pdf", replace

// Healthcare access
graph box clinic_access, over(region)
graph export "fig2_clinic_access.pdf", replace

// Health outcomes
graph box child_mortality, over(region)
graph export "fig3_mortality.pdf", replace
```

**Exploratory vs. presentation quality**: During exploratory analysis, skip the export step and simply view graphs in STATA. Export only the final, polished versions you will actually include in deliverables. This saves time and prevents your folders from filling with dozens of unused graph files.

## roubleshooting export issues

If `graph export` produces an error, the most common causes are:

**File already exists**: Add the `replace` option or choose a different filename.

**Invalid file path**: Verify the destination folder exists. STATA will not create new folders automatically. If you want to export to a subfolder, create it first or use the full path to an existing location.

**Missing graph**: The `graph export` command exports the most recently created graph. If you have closed the graph window or created multiple graphs, you may export the wrong one. Create the intended graph immediately before exporting, or use graph names with `graph save` and `graph use` to manage multiple graphs.

**Format not supported**: Verify you are using a supported extension (`.pdf`, `.png`, `.tiff`, or `.eps`). Check the spelling of the extension in your filename.

