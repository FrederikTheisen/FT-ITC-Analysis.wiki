# Using FT-ITC Analysis

This page describes the end-to-end workflow: opening data, processing thermograms, fitting models, inspecting results, exporting figures and tables, and saving a project. The application’s visible cross-platform workspace uses the labels **Overview**, **Process Data**, **Analyze Data**, and **Final Figure**.

## Loading data

Open files with **Open File…** on the welcome screen, **File → Open...**, or drag and drop them into the application window. The application can open multiple files and can either replace the current project contents or append project contents when a project file is opened.

### Supported file formats

The current readers recognize:

* MicroCal ITC200 raw data: `.itc`
* VP-ITC data: `.vpitc`
* TA Instruments/NanoAnalyze exports: `.ta`
* PEAQ-ITC project exports: `.apj`
* Integrated heats: `.dat`, `.aff`, and `.dh`
* Current FT-ITC project packages: `.ftxtc`
* Legacy FT-ITC project files: `.ftitc`

Integrated-heats inputs contain injection-level results rather than a raw thermogram, so thermogram-specific processing is not available for those imports. PEAQ exports are imported as the experiment information required by FT-ITC Analysis; unsupported content from the source project is not treated as a native FT-ITC project.

Raw input files are read but not modified. Once a file is loaded, the imported data and metadata are held in the current document. Save the project as `.ftxtc` to preserve the analysis state in a portable file rather than relying on the original raw-file path.

### Project loading and duplication

When a project is opened, choose whether to replace the current document or append the project contents. Datasets can be duplicated from the data-list menu when you want to try another processing or fitting workflow without re-importing the source file.

Use **Remove Data** or **Remove Result** for the selected item. Removing an item changes the current project; it does not delete the original raw input file.

### Experiment details and attributes

Select an experiment and open **Details...** to review or edit concentrations, concentration uncertainties, temperature, comments, and experiment attributes. Attributes such as buffer, salt, ionic strength, competitor concentration, and prebound species can affect model options, sorting, fitting constraints, or derived analyses.

Merged tandem experiments retain calculated segment starting concentrations. Those concentrations are part of the merged experiment’s bookkeeping and are not edited as if the merged document were an ordinary single-segment experiment.

## Processing data

Processing consists of baseline correction and injection integration. The application subtracts the configured baseline from the measured differential power, integrates the corrected signal over each injection’s selected time window, and stores the resulting raw peak area and uncertainty. Optional buffer subtraction produces a corrected peak area without replacing the raw peak area.

Open **Process Data** for the selected experiment. The processing controls expose the baseline type, baseline-specific settings, integration controls, graph visibility, zoom, and processing lock.

### Baseline types

FT-ITC Analysis provides three supported baseline choices in the current workspace:

* **Spline:** automatically places control points in the available baseline regions and interpolates between them. Choose **Linear** or **Smooth** interpolation, **Sparse**, **Balanced**, or **Dense** point density, and a representative-handle mode of **Mean**, **Median**, or **Min volatility**. Spline points can be added, moved, locked, or edited manually.
* **Polynomial:** fits one global polynomial to baseline points and iteratively removes points whose residual exceeds the configured z-limit. The polynomial degree controls the flexibility of the global fit.
* **Segmented:** fits local polynomial segments before and after the integrated regions and evaluates the piecewise baseline across the thermogram. The exposed degree is bounded by the implementation to constant, linear, or quadratic behavior.

By default, points inside integration regions are excluded from baseline fitting. Changing integration boundaries can therefore change both the integrated heat and the baseline used for that heat. The **Discard integrated regions** control changes this behavior.

Polynomial and segmented baselines can be converted to a spline baseline for point-level editing. Locking the processor freezes the processing result and disables integration-region and spline-point editing until it is unlocked.

### Integration regions

Each injection has an integration start delay and an end offset within its injection scope. Adjust all regions with the start and length controls, or drag the integration markers for an individual injection. The integration length can be managed by:

* **Time:** use a common time length.
* **Factor:** estimate a peak-dependent length from the injection shapes and apply a scale factor.
* **Fit:** fit injection peak shapes to estimate the end offsets when that workflow is selected.

Integration end times are kept within the injection scope and cannot be shorter than the minimum integration interval. Reprocess after changing the baseline or integration settings, then inspect the corrected thermogram, integrated heats, and excluded injections.

### Injection uncertainty

The uncertainty attached to an integrated injection heat is estimated from corrected baseline noise surrounding the injection and from the number of corrected samples in the integration region. The implementation uses a robust median/MAD noise estimate, caps extreme baseline samples, and applies an autocorrelation correction before combining the integration and baseline-level contributions:

$$
\sigma_q = \sqrt{\sigma_{q,int}^2 + \sigma_{q,bl}^2}
$$

This is an estimated measurement uncertainty, not a guarantee that the integration or baseline model is scientifically appropriate. It can be displayed as error bars and can be used to weight the fit.

## Analysing data

Open **Analyze Data** and choose **Single experiment** or **Multiple experiments**. Select a model, review initial values and parameter constraints, choose the solver and error-estimation settings, and click **Run Fit**.

The current model list contains:

* **One-Set-Of-Sites:** identical, non-interacting binding sites.
* **Two-Sets-Of-Sites:** two fitted classes of sites.
* **Competitive Binding:** competition in which a higher-affinity interaction partner is titrated into a preformed complex.
* **Dissociation:** dissociation of an injected preformed complex.

Injections can be included or excluded from the fit. Exclusion should be based on an identified data-quality or experimental reason; it does not repair an unsuitable model or baseline.

### Fit options

The current analysis workspace exposes:

* **Nelder-Mead** or **Levenberg-Marquardt** optimization.
* **None**, **Bootstrap residuals**, or **Leave-one-out** error estimation.
* Optional **Weight by injection error** fitting.
* Standard, expanded, or no parameter-limit policies.
* Single- or multiple-experiment fitting and the option to create an Analysis Result.

The fitted value is the solution found by the selected optimizer. Uncertainty estimation is a separate repeated-refit process and does not replace the best-fit value with an average.

### Concentration and syringe correction

The model uses the experiment’s cell and syringe concentrations together with injection-volume bookkeeping to calculate the actual concentrations and concentration ratio for each injection. Concentration uncertainties can be included in resampling-based error estimation when the option is enabled.

Models that expose **Use Syringe Correction** can replace the fitted apparent N-value with a syringe-side correction factor, reported as `α` in result tables and figures. In that mode, the model uses the configured fixed site stoichiometry while the fitted factor scales the active titrant concentration. This is a model option, not a separate item in the current model-selection list.

The core also contains a one-set-of-sites syringe-uncertainty model for persisted or internal solver workflows, but it is not returned by the current model-selection list. Do not confuse that model type with the ordinary one-set-of-sites model or with the **Use Syringe Correction** option.

### Multiple experiments and global fits

**Multiple experiments** fits the included experiments together and stores the result as a combined Analysis Result. Parameter constraints determine which quantities are shared, fixed, or allowed to vary. Temperature-dependent parameter relationships can be enabled where the model exposes them.

Before a multi-experiment fit:

1. Load all relevant experiments.
2. Review concentrations, temperatures, attributes, and processing state.
3. Enable or disable each experiment and injection deliberately.
4. Select **Multiple experiments**, the model, constraints, weighting, and uncertainty method.
5. Run the fit and inspect both the combined result and the member fits.

The result retains a validity snapshot of the fit inputs. If data, processing, concentrations, attributes, or fit settings later change, the result can be reported as no longer valid for the current data.

## Analysis results

An **Analysis Result** stores the global solution, member solutions, model options, constraints, convergence information, fit loss, weighting state, uncertainty method, and validity information. The result view provides parameter and selected-fit views, uncertainty display controls, and access to fitted values for individual experiments.

The result view can display standard deviations, 95% confidence intervals, or both when the result contains the corresponding uncertainty information. Changing the display style changes presentation only; it does not change the fitted solution or recalculate uncertainty.

### Advanced analyses

Advanced analysis tabs are available only for compatible one-set-of-sites results. They are enabled from the fitted result’s experiments and metadata, not merely by opening the result view:

* **Temperature:** available when the experiments span more than the configured minimum temperature range. It exposes temperature-dependent thermodynamic interpretation, including heat-capacity and structuring-related calculations where applicable.
* **Salt:** available when ionic strength varies sufficiently and every contributing experiment has salt metadata. The view can evaluate affinity-vs-salt, Debye-Hückel, or counter-ion-release modes.
* **Protonation:** available when all contributing experiments have buffer metadata and at least two buffer identities are represented.

Missing or insufficient metadata intentionally leaves the corresponding advanced analysis unavailable. Derived analysis results should be interpreted only for experiments that satisfy the relevant model and metadata assumptions.

## Presenting and exporting data

### Final Figure

The **Final Figure** view produces a publication-oriented figure from the current processing state and fitted result. It can include the thermogram, baseline and integration-region display, integrated heats, model curve, error bars, residuals, confidence bands, parameter information, and configurable axis and style options.

Changing processing or fit inputs invalidates dependent results and updates the figure after the relevant workflow is rerun.

### Supporting Figure

Choose **Supporting Figure...** to arrange multiple experiment or result figures on a configurable grid. The canvas validates that the selected figures fit within the chosen row and column capacity and can export the composition as a PDF. This tool is intended for multi-panel supporting figures rather than replacing the single-result Final Figure workflow.

### Data and result exports

Use the current menu actions for the appropriate output:

* **File → Export Data...** for raw or processed data according to the selected export format.
* **File → Export Integrated Peaks...** for injection-level integrated heats and related peak information.
* **Analysis Result Exporter...** for result tables.
* **Export Associated Final Figures...** for figures associated with a selected Analysis Result.

The Analysis Result Exporter supports summary rows or individual fitted rows, configurable uncertainty columns, standard deviations and/or 95% confidence bounds, and CSV or TSV output. It can copy the configured table to the clipboard or save it to a file.

## Additional tools

### Experiment Designer

Choose **Experiment Designer...** to simulate a proposed titration. The designer exposes instrument selection, cell and syringe concentrations, injection count and volumes, optional smaller first injections, model parameters, applicable model options, and synthetic noise. It can fit the simulated experiment to assess how well a proposed design recovers its known parameters.

Tandem design repeats an injection series across syringe-load segments and continues the concentration bookkeeping across the segments. Use it to explore whether a reload extends the useful titration range or improves parameter determination.

### Buffer Subtraction

Choose **Buffer Subtraction...** after loading a target experiment and a processed reference experiment. The reference experiment must be distinct from the target and must not itself be configured as a buffer-subtracted experiment.

The available methods are:

* **Matched:** evaluates a reference heat at the target injection number, using the nearest valid reference injection when an exact number is unavailable.
* **Linear:** fits a linear background trend to valid reference injection heats.
* **Exp. decay:** fits an exponential-decay background model when enough valid reference points are available.

The preview shows the selected reference model. Subtraction is stored as experiment state, subtracts from the corrected peak area, and leaves the raw integrated peak area available for inspection. Original input files are not changed.

### Experiment Merger

Choose **Experiment Merger...** to combine consecutive titration segments performed on the same cell contents after syringe reloads. The merger appends the thermogram and injection sequence, preserves segment boundaries, and stores the starting active cell and titrant concentrations for every segment.

Standard concatenation continues the concentration progression without a back-mixing correction. Back-mixing mode additionally models a syringe dead/overflow volume, optional removal of displaced solution, and a selected mixing fraction between the remaining dead volume and active cell. These settings affect the calculated concentrations used by subsequent fitting.

## Online checks and privacy

The application processes experiment data locally and does not upload experiment data as part of ordinary analysis. The launch-time **Check for updates and online resources on launch** preference controls version and citation metadata checks. Disable it in **Preferences...** when offline operation or no launch-time network access is required. A failed or disabled check does not prevent local analysis.

## Saved File Format

`.ftxtc` is the current native project format. It is a ZIP package with a manifest, normalized JSON object graph, typed binary matrices, and checksums. The package preserves:

* Experiment identity, source-format metadata, concentrations and uncertainties, instrument settings, attributes, injections, tandem segments, processor configuration, and raw thermogram data.
* The saved baseline, integration state, raw and corrected peak areas, and optional buffer-subtraction state.
* Single-experiment solutions, global results, fitted parameters, locks, constraints, convergence, validity snapshots, and uncertainty data.
* Completed advanced-analysis outputs such as temperature/structuring, electrostatics, and protonation analyses.

The reader validates package paths, manifest declarations, lengths, checksums, schema, and object references before publishing the restored document. A normal read does not rerun baseline interpolation or peak integration. Recovery mode can omit damaged optional components and produces a detached, dirty document that must be saved with **Save As...**.

`.ftitc` remains a legacy project format for import compatibility. Saving an imported legacy project creates a new `.ftxtc` file. See the repository’s [FTXTC format specification](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/FTXTC_FORMAT.md) for the maintainer-level package and wire-format details.
