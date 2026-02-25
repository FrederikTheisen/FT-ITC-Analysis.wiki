# Getting Started with FT-ITC Analysis

This page explains how to install FT-ITC Analysis and run a first analysis. Detailed descriptions of processing, fitting, models, and error estimation are provided in the remaining documentation.

## Installation

FT-ITC Analysis is distributed as a signed and notarized macOS application in a `.dmg` installer (it is not distributed through the Mac App Store).

1. Download the latest **FT-ITC Analysis** `.dmg` release.
2. Double-click the `.dmg` file to mount it.
3. Drag **FT-ITC Analysis.app** to **Applications**.
4. Eject the mounted disk image.

### First time running (macOS Gatekeeper)
Because the application is not from the App Store, macOS may show a security prompt the first time you open it.

If macOS blocks the app:
1. Attempt to open the app once.
2. Open **System Settings → Privacy & Security**.
3. Scroll to **Security** and click **Open Anyway** for FT-ITC Analysis.
4. Confirm **Open** when prompted.

## Quick Start: first analysis in FT-ITC Analysis

### 1) Load data
- Launch FT-ITC Analysis.
- On startup, press `ENTER` to browse for data files, or `SPACE` to load the most recently used project/data file.
- After loading, inspect the dataset in the **Overview** tab.

### 2) Check and edit experiment details
- Open the experiment details view and verify:
  - Cell and syringe concentrations
  - Temperature
  - Any relevant attributes (buffer/salt/competitor, if applicable)
- Concentrations and attributes can be edited here and are used during analysis.

### 3) Process the thermogram (baseline + integration)
- Go to the **Processing** tab.
- Choose a baseline method (**Spline** or **Polynomial**) and ensure the baseline follows the non-peak regions.
- Set integration start and end for the injections:
  - Use the global sliders to adjust all injections, or
  - Zoom to an injection and drag the integration markers for fine control.
- Use zoom controls or drag-select zoom regions to focus on problem areas.

### 4) Fit a model
- Go to the **Analysis** tab.
- Select a binding model and provide reasonable initial guesses.
- Exclude injections if needed (e.g., the first injection or obvious artifacts).
- Run the fit and inspect the result and residuals.

### 5) Export figures and/or data
- Export figures from the experiment or analysis result view.
- Export integrated heats and fitted parameters as needed for reporting and downstream analysis.

### 6) Save your work
- Save the project as a `.ftitc` file to preserve:
  - Imported datasets
  - Processing state (baseline + integration)
  - Fit results and metadata/attributes

## Recommended workflow for multi-experiment projects
If you have replicates, multiple temperatures, or multiple conditions:
1. Load all relevant experiments into the same project.
2. Process each experiment (baseline + integration) to consistent standards.
3. Use **Multiple Experiments** or **Global Fitting** in the **Analysis** tab when appropriate.
4. Export figures with consistent axes/styling for direct comparison.