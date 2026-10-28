# Getting Started with FT-ITC Analysis

The [FT-ITC Analysis user manual](https://ft-itc.org/manual/) is the primary source for current procedures. Use the [manual source in the repository](https://github.com/FrederikTheisen/FT-ITC-Analysis/tree/master/Documentation/UserManual) as a fallback or when reviewing the source edition. This wiki page provides orientation only; it does not duplicate the manual's step-by-step instructions.

## Installation

Download the package for your operating system from the [latest GitHub release](https://github.com/FrederikTheisen/FT-ITC-Analysis/releases/latest): a macOS DMG, Windows x64 installer, or compatible Debian-based Linux `.deb`, according to the assets available for that release. Follow the [installation instructions](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/03-installation-files-projects.md#install-the-application) and release notes for platform requirements and operating-system security prompts.

## First analysis

The ordinary workflow is:

1. Open compatible experiment data or a `.ftxtc` project through **File > Open...** or drag and drop.
2. Review concentrations, cell volume, temperature, instrument identity, and relevant attributes in the experiment details.
3. For a raw thermogram, select a baseline, inspect integration boundaries, and process the data. Imported integrated heats go directly to fitting.
4. In **Analyze Data**, choose a model, inspect starting values and options, select an uncertainty method, and choose **Run Fit**.
5. Review residuals, parameter bounds, uncertainty, and any binding assessment. Optimizer success alone does not establish that the model explains the experiment.
6. Save as `.ftxtc` to retain processing, fits, and results, then create figures, tables, or an analysis report.

Follow the [Quick start](https://ft-itc.org/manual/quick-start), also available as [repository source](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/02-quick-start.md), for the complete workflow. Raw input files are read without being modified.

## Choose the appropriate input

Raw imports include MicroCal `.itc`, TA Instruments `.nitc` / `.ta`, and PEAQ-ITC `.apj`. Integrated heats can be imported from `.dat`, `.aff`, and `.dh`; Origin `.opj` imports the first recognized ITC worksheet. PEAQ processing and fits are not imported, and Origin `.opju` is unsupported. See [Supported input formats](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/03-installation-files-projects.md#supported-input-formats) for import choices and limits.

Nano ITC and Affinity ITC are distinct instrument identities. Review the imported instrument and effective cell volume when the file lacks explicit instrument metadata.

The [Using the Software](Using-the-Software) page provides additional wiki context. For complete current procedures, supported formats, model options, advanced analyses, exports, and troubleshooting, use the [user manual](https://ft-itc.org/manual/).

## Technical background

[Implementation Details](Implementation-Details) documents implementation-level behavior for readers who need numerical or persistence details. It is supplementary to the user manual, not a replacement for it.
