# Getting Started with FT-ITC Analysis

This page explains how to install FT-ITC Analysis and carry out a first analysis. More detailed descriptions of processing, fitting, models, and uncertainty estimation are provided elsewhere in the documentation.
## Installation

FT-ITC Analysis is distributed as a signed and notarized macOS application in a `.dmg` installer. It is not distributed through the Mac App Store.

1. Download the latest FT-ITC Analysis `.dmg` release.
2. Double-click the `.dmg` file to mount it.
3. Drag `FT-ITC Analysis.app` into the Applications folder.
4. Eject the mounted disk image.

### First time running (macOS Gatekeeper)
Because the application is not distributed through the App Store, macOS may show a security prompt the first time you open it.

If macOS blocks the application:
1. Try opening the app once.
2. Open **System Settings → Privacy & Security**.
3. Scroll to the **Security** section and click **Open Anyway** for FT-ITC Analysis.
4. Confirm by clicking **Open** when prompted.

## Quick Start: first analysis in FT-ITC Analysis

### 1) Load data
- Launch FT-ITC Analysis.
- At startup, press `ENTER` to browse for data files, or `SPACE` to load the most recently used project or data file.
- After loading, inspect the dataset in the **Overview** tab.

### 2) Inspect and edit experiment details
- Open the experiment details view and verify:
  - Cell and syringe concentrations
  - Temperature
  - Any relevant attributes (buffer/salt/competitor, if applicable)
- Concentrations and attributes can be edited here and are used during analysis.

### 3) Process the thermogram (baseline + integration)

- Go to the **Processing** tab.
- Choose a baseline method:
  - **Spline** for flexible baselines with manual point-level adjustment.
  - **Polynomial** for a smooth global baseline fit.
  - **Segmented** for baselines that drift differently in different parts of the thermogram.
- Ensure that the baseline follows the non-peak regions of the thermogram.
- Set integration start and end positions for the injections:
  - Use the global controls to adjust all injections, or
  - Zoom to individual injections and adjust their integration regions manually.
- Polynomial and segmented baselines can be converted to spline baselines when manual point-level refinement is needed.

### 4) Fit a model

- Go to the **Analysis** tab.
- Select a binding model and provide reasonable initial guesses.
- Exclude injections if needed (e.g., the first injection or obvious artifacts).
- Run the fit and inspect the result and residuals.

### 5) Export figures and/or data

- Export figures from an experiment or analysis result view.
- Export integrated heats and associated uncertainties as needed.
- For fitted results, open the **Analysis Result exporter** from an analysis result.
- The exporter can write one summary row per result or all fitted replicate rows.
- Exported uncertainty can be shown as standard deviation, 95% confidence interval bounds, or both.
- Result tables can be copied to the clipboard or saved as CSV or TSV files.

### 6) Save your work
- Save the project as a `.ftitc` file to preserve:
  - Imported datasets
  - Processing state (baseline + integration)
  - Fit results and metadata/attributes

## Recommended workflow for multi-experiment projects
If you have replicates, multiple temperatures, or multiple conditions:
1. Load all relevant experiments into the same project.
2. Process each experiment (baseline + integration) to consistent standards.
3. Use **Multiple Experiments** in the **Analysis** tab when appropriate.
4. Examine the results and compare in the AnalysisResult item created in the list on the left side.
5. Export figures with consistent axes/styling for direct comparison.