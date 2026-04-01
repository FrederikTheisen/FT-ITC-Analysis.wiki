## Welcome to the FT-ITC-Analysis wiki!

FT-ITC Analysis is a macOS desktop application for processing, analysis, and presentation of isothermal titration calorimetry (ITC) data. It is a standalone GUI program: install it like any other macOS application and launch it using the icon. All workflows are available through the interface, so no programming or scripting is required.

### What you can do with it

* **Work on your own computer:** analyse ITC data outside of the laboratory, in the office or while on the move.
* **Import from multiple sources:** read raw data from MicroCal-style instruments (`.itc`), exports from TA Instruments (`.ta`), PEAQ-ITC save files (`.apj`), and integrated heats from Origin (`.dat`).
* **Process data:** baseline handling and injection integration with automated tools and manual editing where needed.
* **Fit models:** single-experiment fitting and global optimisation across multiple experiments, including optional temperature-dependent constraints (e.g., van ’t Hoff relations and ΔCp where applicable).
* **Export figures:** generate publication-ready plots in the classic calorimetric style, with optional residuals for diagnostics.

### Additional tools

* **Experiment designer** for planning experiments without using instrument software.
* **Tandem experiment merger** supporting back-mixing during syringe reload.
* **Buffer subtraction** by selecting a reference buffer experiment and one or more target experiments.

Derived analyses for temperature dependence, salt/ionic-strength effects, and buffer protonation contributions (when supported by the available metadata).

### Why this workflow is useful

FT-ITC Analysis is designed to make ITC work less tied to a specific instrument computer or vendor software installation. You can process and analyse data on your own computer – at your desk, while travelling, or right before a meeting or talk – without needing access to the calorimeter workstation. This also supports collaboration: datasets can be shared and analysed consistently even when different groups use different instruments or export pipelines. If your lab has multiple ITC instruments (or you combine data from different sites), keeping processing and analysis in one application helps keep baselines, integration choices, figures, and model fits comparable across experiments.