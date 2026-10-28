# Welcome to the FT-ITC Analysis wiki

FT-ITC Analysis is a desktop application for processing, analyzing, and presenting isothermal titration calorimetry (ITC) data. The application works locally on the computer and supports the workflow from imported experiment data through fitted results and publication-oriented output.

## Start with the user manual

The [FT-ITC Analysis user manual](https://ft-itc.org/manual/) is the primary guide for installation, processing, fitting, results, figures, exports, and supported tools. Start with [Quick start](https://ft-itc.org/manual/quick-start). The [manual source in the repository](https://github.com/FrederikTheisen/FT-ITC-Analysis/tree/master/Documentation/UserManual) also contains the latest documentation changes and remains accessible when the hosted manual is unavailable. Available controls depend on the installed release.

## What the application covers

* Thermogram processing and integrated-heats analysis.
* One-set-of-sites, two-sets-of-sites, sequential binding (2–4 steps), competitive binding, and dissociation models.
* Single- and multiple-experiment fitting, parameter constraints, residual bootstrap, leave-one-out sensitivity, and profile-likelihood intervals.
* Saved Analysis Results, binding assessments, parameter correlations, and temperature-, salt-, and buffer-dependent analyses.
* Final Figures, Supporting Figures, PDF analysis reports, and numerical export.
* Experiment Designer, Buffer Subtraction, and Experiment Merger tools.

## Local analysis and online services

Desktop processing, fitting, saving, printing, and export run locally. Optional launch-time checks retrieve release and citation metadata without uploading experiment data.

The browser-based Project Viewer uploads the entire project for display. Optional automated interpretation sends selected evidence, a question, and context through the FT-ITC service to the selected model provider. Review [Privacy and online checks](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/03-installation-files-projects.md#privacy-and-online-checks) before using these workflows. Hosted-service interruptions do not prevent local analysis; check the [repository home page](https://github.com/FrederikTheisen/FT-ITC-Analysis#readme) for service notices.

## Wiki pages

* [Getting Started](Getting-Started) — orientation and pointers for a first analysis.
* [Using the Software](Using-the-Software) — additional workflow context and operational notes.
* [Implementation Details](Implementation-Details) — numerical methods, persistence, validation, and other technical details.
