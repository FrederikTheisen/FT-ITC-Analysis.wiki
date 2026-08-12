# Welcome to the FT-ITC Analysis wiki

FT-ITC Analysis is a desktop application for processing, analysing, and presenting isothermal titration calorimetry (ITC) data. The current cross-platform application targets Windows, Linux, and macOS; the repository also retains the existing macOS distribution workflow. Core processing and analysis are performed locally on the computer.

## What you can do with it

* **Open common ITC data sources:** MicroCal and VP-ITC raw files (`.itc`, `.vpitc`), TA Instruments/NanoAnalyze exports (`.ta`), PEAQ-ITC project exports (`.apj`), and integrated-heat files (`.dat`, `.aff`, `.dh`).
* **Process thermograms:** choose spline, polynomial, or segmented baseline correction, then adjust integration regions globally or per injection.
* **Fit binding models:** use one-set-of-sites, two-sets-of-sites, competitive-binding, or dissociation models for single- or multi-experiment analyses.
* **Estimate uncertainty:** use residual bootstrapping or leave-one-out refitting, optionally including concentration uncertainty and fit weighting by injection error.
* **Inspect derived analyses:** compatible one-set-of-sites results can expose temperature, salt/ionic-strength, counter-ion, protonation, and structuring analyses when the required experiments and metadata are available.
* **Create figures and tables:** export integrated heats, processed data, fitted results, final figures, and multi-panel supporting figures.

## Project files

`.ftxtc` is the current native FT-ITC Analysis project format. It preserves imported data, metadata, processing state, fit results, uncertainty data, advanced-analysis outputs, and comments in a portable project package. `.ftitc` is the legacy project format and remains supported for import; saving a legacy project creates a current `.ftxtc` project.

Raw input files are read but not modified. Save the project when you need to preserve processing settings and analysis results independently of the original input-file location.

## Additional tools

* **Experiment Designer** for exploring concentrations, injection schedules, models, synthetic noise, and tandem designs before data collection.
* **Experiment Merger** for combining tandem titration segments and applying standard or back-mixing concentration bookkeeping.
* **Buffer Subtraction** for subtracting matched, linear, or exponential-decay background estimates from a reference experiment.
* **Analysis Result Exporter** for configurable summary or replicate-level CSV/TSV tables with uncertainty columns.
* **Supporting Figure** for arranging multiple final figures or result figures into a publication-oriented PDF canvas.

## Online checks and privacy

Experiment data stay on the local computer. The application may contact the FT-ITC online resources on launch for version information and citation metadata when **Check for updates and online resources on launch** is enabled in Preferences. Disable that preference to prevent launch-time checks; the application continues with local or default metadata when checks are disabled or unavailable.

## Where to start

* [Getting Started](Getting-Started)
* [Using the Software](Using-the-Software)
* [Implementation Details](Implementation-Details)
* [How to Reference](How-to-Reference)
