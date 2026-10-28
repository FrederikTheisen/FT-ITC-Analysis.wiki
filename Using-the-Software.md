# Using FT-ITC Analysis

This wiki page is a short feature overview and directory. The [online FT-ITC Analysis User Manual](https://ft-itc.org/manual/) is authoritative for current workflows, interface labels, prerequisites, and platform notes. If the hosted manual is unavailable, use the [manual source in the repository](https://github.com/FrederikTheisen/FT-ITC-Analysis/tree/master/Documentation/UserManual).

## Feature map

* **Projects and data** — Open supported thermogram or integrated-heat data, review experiment details and attributes, manage project items, and save portable `.ftxtc` projects. See [Installation, files, and projects](https://ft-itc.org/manual/installation-files-projects) and [Workspace, experiments, and results](https://ft-itc.org/manual/workspace-experiments).
* **Thermogram processing** — Configure Spline, Polynomial, or Segmented baselines; set integration regions; inspect injection uncertainty; propagate processing; and lock accepted processing. See [Processing thermograms](https://ft-itc.org/manual/processing-thermograms).
* **Model fitting** — Fit one-set-of-sites, two-sets-of-sites, sequential binding (2–4 steps), competitive binding, or dissociation models. Fit Active experiments independently or connect them through shared or temperature-dependent parameters. Choose residual bootstrap, leave-one-out sensitivity, or profile likelihood as appropriate. See [Single-experiment fitting](https://ft-itc.org/manual/fitting-models) and [Multiple-experiment fitting](https://ft-itc.org/manual/multiple-experiments).
* **Results and advanced analyses** — Review saved fits, validity, member binding assessments, parameter uncertainty, and bootstrap parameter correlations. Compatible one-set-of-sites results support Temperature, Salt, and Protonation analyses when their conditions and metadata permit them. See [Results and advanced analyses](https://ft-itc.org/manual/results-advanced-analysis).
* **Figures and export** — Build Final Figures and Supporting Figures, print graphs, export numerical data and Analysis Result tables, and prepare PDF analysis reports. Reports can include optional automated interpretation. See [Figures and export](https://ft-itc.org/manual/figures-printing-export).
* **Additional tools** — Simulate designs with Experiment Designer, apply Buffer Subtraction, and combine tandem segments with Experiment Merger. See [Additional tools](https://ft-itc.org/manual/additional-tools).
* **Preferences and reference** — Find application defaults in [Preferences](https://ft-itc.org/manual/preferences-troubleshooting) and terminology, shortcuts, and symbols in the [Reference](https://ft-itc.org/manual/reference).

## Numerical methods

For implementation-oriented descriptions of baseline correction, integration, fitting, uncertainty estimation, and advanced analyses, see [Implementation Details](Implementation-Details). The canonical manual remains the source for how those features are exposed to users.

## Choices that affect interpretation

* **Injection bookkeeping:** Discrete displacement, Ideal continuous mixing, and MicroCal use different concentration and displaced-heat conventions. The choice can affect fitted values; it is separate from background-heat subtraction and tandem reload mixing.
* **Weighting:** Weight by injection error requires a finite positive peak-area SD for every included injection. It changes the fitting objective; the displayed RMSD remains an unweighted summary.
* **Uncertainty:** The reported parameter value is the fit to the original data. Bootstrap refits estimate uncertainty, leave-one-out measures omission sensitivity, and profile likelihood searches the fit surface for interval endpoints.
* **Saved results:** Editing fit inputs can invalidate a saved result. Changing error-display format does not refit it. After editing salt-analysis inputs, rerun the affected analysis to obtain updated outputs.
* **Protonation and salt:** Net proton uptake is the slope against buffer ionization enthalpy. Salt-dependence slope uses the recorded concentration of one salt and is not itself a measured ion count.

See the corresponding manual chapters for assumptions and calculations. Before using the Project Viewer or automated interpretation, review [Privacy and online checks](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/03-installation-files-projects.md#privacy-and-online-checks).

## Manual directory

The manual’s main routes are:

* [Manual home](https://ft-itc.org/manual/)
* [Quick start](https://ft-itc.org/manual/quick-start)
* [Installation, files, and projects](https://ft-itc.org/manual/installation-files-projects)
* [Workspace, experiments, and results](https://ft-itc.org/manual/workspace-experiments)
* [Processing thermograms](https://ft-itc.org/manual/processing-thermograms)
* [Fitting models](https://ft-itc.org/manual/fitting-models)
* [Multiple-experiment analysis](https://ft-itc.org/manual/multiple-experiments)
* [Results and advanced analyses](https://ft-itc.org/manual/results-advanced-analysis)
* [Figures, printing, and export](https://ft-itc.org/manual/figures-printing-export)
* [Additional tools](https://ft-itc.org/manual/additional-tools)
* [Preferences](https://ft-itc.org/manual/preferences-troubleshooting)
* [Reference](https://ft-itc.org/manual/reference)
