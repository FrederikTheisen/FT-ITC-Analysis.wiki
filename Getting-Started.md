# Getting Started with FT-ITC Analysis

This page explains how to install FT-ITC Analysis and complete a first analysis. Use [Using the Software](Using-the-Software) for the full workflow and [Implementation Details](Implementation-Details) for numerical methods.

## Installation

The repository contains packaging workflows for the cross-platform application:

* Windows: self-contained MSIX packages.
* Linux: Debian-compatible `.deb` packages.
* macOS: an application bundle distributed in a DMG.

Public release artifacts and signing status depend on the release being installed. Download the package for your operating system from the project’s [GitHub Releases](https://github.com/FrederikTheisen/FT-ITC-Analysis/releases) page when one is available.

### macOS

1. Download the latest DMG release and open it.
2. Drag `FT-ITC.app` into the Applications folder.
3. Eject the mounted disk image.

The macOS release is signed and notarized when the release workflow has completed those steps. If Gatekeeper blocks the application, open **System Settings → Privacy & Security**, choose **Open Anyway**, and confirm the launch.

### Windows

Install the signed MSIX package supplied with the release. If Windows shows a publisher or certificate warning, verify that the package came from the project’s release channel before continuing. The package registers the current `.ftxtc` and legacy `.ftitc` project formats when the release includes file associations.

### Linux

Install the Debian package on a compatible Debian-based distribution. The package includes the application and its runtime dependencies; package signing and repository trust depend on the distribution channel used to obtain it.

## Quick start: first analysis

### 1) Open data

Launch FT-ITC Analysis and use one of these current entry points:

* Click **Open File…** on the welcome screen.
* Choose **File → Open...**.
* Drag supported data files into the application window.

The application also accepts file activation for project files when the operating-system package has registered the association. Use **Open...** for raw data files or when you want to choose exactly what to load.

Supported inputs include MicroCal/VP-ITC raw files (`.itc`, `.vpitc`), TA Instruments exports (`.ta`), PEAQ-ITC exports (`.apj`), integrated heats (`.dat`, `.aff`, `.dh`), and FT-ITC project files (`.ftxtc`, `.ftitc`).

After loading, inspect the dataset in **Overview**. For an experiment, the main workspace contains **Overview**, **Process Data**, **Analyze Data**, and **Final Figure** views.

### 2) Check experiment details

Open **Details...** for the selected experiment and verify:

* Cell and syringe concentrations, including entered uncertainties where available.
* Temperature and instrument metadata.
* Buffer, salt, ionic-strength, competitor, or other attributes required by the selected analysis.

For merged tandem experiments, calculated segment concentrations are preserved by the merger and are not edited as ordinary experiment concentrations.

### 3) Process the thermogram

Open **Process Data** and choose a baseline:

* **Spline** for editable control points and manual refinement.
* **Polynomial** for a global polynomial baseline with iterative outlier rejection.
* **Segmented** for local polynomial behavior around injection regions.

By default, points inside selected integration regions are excluded from baseline fitting. Set the integration start and end using the controls or by dragging the region markers. Use **Time**, **Factor**, or **Fit** integration-length behavior as appropriate, then inspect the integrated heats and their uncertainty bars.

Polynomial and segmented baselines can be converted to spline baselines when point-level editing is needed. Lock processing only after the baseline and integration settings are ready; locking disables graphical processing edits.

### 4) Fit a model

Open **Analyze Data** and choose **Single experiment** or **Multiple experiments**. Select one of the available models, review the initial parameter values and constraints, and click **Run Fit**.

Exclude the first injection or other obvious artifacts only when justified by the data. Inspect the fitted curve, residuals, error bars, and—when uncertainty estimation is enabled—the confidence band.

### 5) Review and export results

An analysis can create an **Analysis Result** containing the fitted model, included experiments, constraints, convergence information, uncertainty settings, and fitted values. From the result you can inspect individual fits, copy the result table, and export associated final figures.

Use **File → Export Data...** or **File → Export Integrated Peaks...** for data exports. Use **Analysis Result Exporter...** for summary or replicate-level result tables in CSV or TSV format. Use **Supporting Figure...** to arrange multiple figures in a multi-panel PDF canvas.

### 6) Save the project

Use **File → Save As...** and save the project as an `.ftxtc` file. The current project preserves imported data, metadata, processing state, fit results, bootstrap/leave-one-out outputs, advanced-analysis results, and comments. Legacy `.ftitc` files can be opened, but saving them creates the current `.ftxtc` format.

## Recommended workflow for multi-experiment projects

1. Open all relevant experiments.
2. Review details and attributes consistently across experiments.
3. Process each experiment and decide which injections and datasets are included.
4. Use **Multiple experiments** when shared or temperature/condition-dependent parameters are appropriate.
5. Inspect the combined result and each member fit.
6. Save the project as `.ftxtc` before exporting figures or result tables.
