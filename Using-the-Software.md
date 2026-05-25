# Getting Started Using FT-ITC Analysis
This page gives an overview of the FT-ITC Analysis workflow: loading data, processing thermograms, fitting models, and exporting results. Technical details and formulas are included where they are directly relevant to using the software.

## Loading Data
FT-ITC Analysis is intended to support the full workflow from data import to publication-quality figures. When the program opens, you can either browse for files by pressing `ENTER` or load the most recently used project or data file(s) by pressing `SPACE`. After loading, inspect the dataset in the *Overview* tab.

The overview displays experiment metadata such as instrument information, experiment date and duration, and cell and syringe concentrations. Concentrations, temperature, and other experiment attributes can be edited in the *experiment details* view.

### Compatible File Formats
FT-ITC Analysis can read the following file types:
* Raw `.itc` files from MicroCal-style calorimeters (including Malvern Panalytical).
* TA Instruments exports in `.TA` format from TA NanoAnalyze.
* PEAQ-ITC `.apj` files containing data.
* Origin `.dat` files containing integrated peak data.
* FT-ITC Analysis project files (`.ftitc`).

Once loaded, datasets behave the same in the application independent of instrument type. FT-ITC Analysis does not modify raw data files.
After import, the raw file is parsed and stored in the current project/session. Moving or renaming the original raw file does not affect datasets that are already loaded. To make a project portable across computers, save it as a `.ftitc` file (see [Saved File Format](https://github.com/FrederikTheisen/FT-ITC-Analysis/wiki/Using-the-Software#saved-file-format)).
Species concentration in the cell and dilution from injection volume is handled as described by MicroCal:

$$
[cell] = [cell]_0 \cdot \frac{1 - \Delta V/2V_0}{1 + \Delta V/2V_0}
$$
$$
[syringe] = [syringe]_0 \cdot \frac{\Delta V}{V_0} \cdot (1 - \frac{\Delta V}{2V_0})
$$

where the initial concentrations are the concentrations in the cell and in the syringe before the injection step.

### Duplicating Data

Datasets can be duplicated within a project. This is useful when you want to compare different processing or fitting workflows without re-importing the same raw file.

### Removing Data
Datasets and analysis results can be removed from the current project by clicking the **X** icon of the item in the top-right of the data list. Removing data only affects the project; raw data files on disk are not modified.

## Processing Data
Processing is the first step in ITC analysis. It consists of defining the baseline and the integration region for each injection.

Integrated heats are calculated by numerically integrating the baseline-corrected thermogram over the selected integration window. In the *Processing* view, you can zoom using the control in the lower-left corner or by `dragging a zoom region`. To focus on a specific injection, `double-click` within its injection scope, that is, the interval from injection start to the next injection.

### Selecting a Baseline Type

FT-ITC Analysis supports three baseline approaches:

* **Spline:** interpolates between baseline handle points and provides the greatest manual control.
* **Polynomial:** fits a single polynomial baseline across the thermogram.
* **Segmented:** fits local baseline segments around injection regions and blends across integrated peaks.

**Spline baseline.** Baseline handle points are placed automatically in non-integrated regions around the injections. The spline can be configured as linear or smooth, and the number of automatically placed points can be adjusted. Handle points can be added, removed, moved or locked when manual correction is required.

**Polynomial baseline.** A polynomial baseline provides a smooth global fit with relatively little manual adjustment. The polynomial degree controls flexibility: low degrees may not capture drift, while high degrees may follow noise or local artefacts.

**Segmented baseline.** A segmented baseline fits local linear or quadratic behavior in baseline regions surrounding the injections and blends the fitted segments across the integrated peak windows. This is useful when baseline drift varies locally and cannot be represented adequately by one global polynomial.

By default, baseline fitting excludes points inside integration regions. Changing integration boundaries can therefore affect both the integrated heat and the fitted baseline.

Polynomial and segmented baselines can be converted to spline baselines when an automatically generated baseline needs manual point-level refinement.

### Setting the Integration Region
Choosing an appropriate integration region is important both for accuracy and for noise reduction. Integrating over the full injection scope often adds unnecessary noise. FT-ITC Analysis allows you to adjust all integration regions together using the **integration start delay** and **region length** slider controls. Two modes are available for the integration length:

* **Time-based:** apply the same integration length to all injections
* **Factor-based:** scale integration lengths according to the shape of each injection peak

You can also edit injections individually by dragging the blue region markers. When zoomed to a single injection, pressing `SPACE` copies the current integration length to the next injection and advances the view.

### Injection Error Estimation
The error bar shown for each injection point represents the program’s estimate of the standard uncertainty of the integrated heat, $\sigma_{q,i}$. This value is calculated from two contributions: integration noise and uncertainty in the baseline level.

$$
\sigma_{q,i} = \sqrt{\sigma_{q,i,int}^2 + \sigma_{q,i,bl}^2}
$$

Integration-noise contribution:

$$
\sigma_{q,i,int} = \sigma_{p,i} \cdot \Delta t \cdot \sqrt{N_{int,eff}}
$$

Here, $\sigma_{p,i}$ is the baseline RMS noise level estimated from non-integrated points surrounding injection $i$, $∆t$ is the sampling interval, and $N_{int,eff}$ is the effective number of integrated samples. $N_{int,eff}$ is based on the actual number of integrated samples ($N_{int}$), adjusted to compensate for autocorrelation in the baseline noise.

Baseline-level contribution:

$$
\sigma_{q,i,bl} = \sigma_{p,i} \cdot \frac {T_{int}} {\sqrt{N_{bl,eff}}}
$$

Here, $T_{int}$ is the integration length (seconds), and $N_{bl,eff}$ is the effective number of baseline samples used to estimate the baseline level. As above, $N_{bl,eff}$ is adjusted to compensate for autocorrelation in the baseline noise.

These integrated peak errors can be propagated into the fitting as a residual weight in the objective function, resulting in a fit that puts less weight on data points with poor baseline.

## Analyzing Data
Model fitting is performed in the *Analysis* tab. FT-ITC Analysis currently supports four models:

* **One-set-of-sites:** Single binding process with one class of sites (typical parameters include stoichiometry, affinity, and binding enthalpy).
* **Two-sets-of-sites:** Two independent classes of binding sites fitted simultaneously.
* **Competitive:** Binding model including a competing species.
* **Dissociation:** Model describing a dissociation equilibria a preformed complex being diluted.

All models are implemented as described by MicroCal in their documentation.

### Single-Experiment Analysis
The default workflow is to analyze one experiment at a time. Select a model, set fitting options, and provide initial parameter guesses. Injections can be excluded prior to fitting (for example, the first injection or injections with obvious artifacts).

### Syringe Correction Mode

In most ITC workflows, a fitted N-value is interpreted in the traditional MicroCal-style way: it mainly compensates for uncertainty in the effective concentration of the species placed in the cell. This is often reasonable, but it is not the only possible source of concentration error.

*Syringe correction mode* is intended for cases where the main uncertainty is instead in the concentration of the material loaded in the syringe. When this mode is enabled, the fitted stoichiometry term is replaced by a correction factor which is interpreted as a correction of the syringe-side titrant concentration during fitting rather than as a correction of the cell-side concentration. The parameter is reported as $α_{syringe}$.

### Multi-Experiment Analysis
You can analyze multiple experiments at the same time using the **Multiple Experiments** mode. In this mode, all included datasets are analyzed in parallel and a combined analysis result is added to the data list.

If the experiments were performed at different temperatures, the analysis result can consider this temperature variation to estimate temperature-dependent behavior (including heat capacity change upon binding where applicable). Analysis results can also enable further analyses depending on temperature and buffer/salt conditions of the analyzed experiments.

### Global Fitting
FT-ITC Analysis can fit multiple experiments simultaneously using global optimization. Global fitting is useful for difficult interactions and for enforcing constraints across experiments (for example, shared parameters across replicates, concentrations, or conditions).

A global fit typically follows this workflow:
1. Load and process the relevant experiments.
2. Mark the experiments you want to include (Include/Exclude).
3. In the *Analysis* tab, enable global fitting and select the model.
4. Choose which parameters are shared and which are allowed to vary between experiments.
5. Run the fit.

Global fitting stores its output as a new result object in the data list. If you have experiments at multiple temperatures, global fitting can be used to estimate the heat capacity change upon binding, which is often useful for thermodynamic interpretation.

## Analysis Results

A completed fit creates an **Analysis Result** entry in the data list. An Analysis Result keeps the fitted model together with the experiments used in the fit, solver information, fitting loss, weighting state, uncertainty estimation method, model options and parameter constraints.

For analyses containing more than one fitted experiment, the result view provides both an overall summary and access to the fitted values for the individual experiments or replicates.

When the fitted datasets include relevant experimental variation, an Analysis Result may also expose derived analyses:

* Temperature-dependent thermodynamic values, including evaluation at a selected temperature where applicable.
* Ionic-strength dependence when suitable salt or ionic-strength metadata are present.
* Protonation enthalpy analysis when buffer metadata vary across suitable experiments.
* Structuring analysis when sufficient temperature-dependent information is available.

Derived analysis views are displayed only when the required data and metadata are available.

## Presenting Data
FT-ITC Analysis is designed to produce consistent, publication-oriented plots directly from raw data.

### The Final Figure
The publication figure layout follows the classical ITC presentation style:
* Thermogram (baseline-corrected power vs time).
* Integrated heats with model overlay (and optional residuals).

Figures are generated from the current processing state and analysis result. Changing baseline or integration settings updates integrated heats, which updates the fit and the final figure.

### Exporting Data

FT-ITC Analysis provides export tools for processed experiments, figures and fitted analysis results. Depending on the current view, exported data can include:

* Integrated heats and their estimated uncertainties.
* Raw or processed thermogram data.
* Fitted model parameters and derived thermodynamic quantities.
* Publication-oriented figures.

General experiment and figure export functions are available from **File > Export** and from relevant view-specific controls.

### Exporting Analysis Results

Open the **Analysis Result exporter** from an analysis result to export fitted results in a structured table. One or more analysis results can be selected for export.

The exporter provides the following options:

* **Rows:** export one summary row per analysis result or export all individual fitted replicate rows.
* **Uncertainty columns:** write values with uncertainty inline or place values and uncertainties in separate columns.
* **Uncertainty format:** export standard deviations, 95% confidence interval lower and upper bounds, or both.
* **File format:** export comma-separated CSV or tab-separated TSV output.

The configured result table can either be copied to the clipboard or written to a file.

# Additional Features

## Experiment Designer

The experiment designer simulates ITC experiments before data collection. It can be used to compare concentration choices, injection schedules and expected binding curves for the selected instrument and binding model.

The designer provides controls for:

* Instrument selection.
* Cell and syringe concentrations.
* Number of injections.
* Automatic or manually specified injection volumes.
* An optional smaller first injection.
* Model parameters and applicable model options.

The simulated isotherm updates as the experimental design or model parameters are changed. Synthetic noise can be added to the simulated experiment, and the simulated data can be fitted to evaluate how robustly the proposed design recovers the expected parameters.

### Tandem Designs

The experiment designer can also simulate tandem experiments consisting of multiple syringe loads applied to the same cell content. In tandem mode, the chosen injection series is repeated for each segment, and concentration bookkeeping is continued across the segments using the tandem back-mixing model.

When a small first injection is enabled, it is applied at the beginning of each tandem segment. Tandem simulation is useful when evaluating whether syringe reloads extend the useful titration range or improve parameter determination.

Typical uses include:
* Estimating concentration ranges for cell and syringe.
* Designing injection schemes (number of injections and injection volumes).
* Checking whether conditions are likely to produce interpretable isotherms for the chosen model.

## Experiment Attributes
Experiment attributes are metadata attached to each dataset. Attributes are used for derived analyses, and for applying constraints in multi/global fitting.

Attributes can be edited in the *experiment details* view and are stored in `.ftitc` project files.

### Buffer, Salt, Ionic Strength
Buffer and salt attributes can be assigned to experiments to support derived analyses that depend on ionic strength or buffer identity.

### Competitor Concentration
Competitor concentration attributes are used by the **Competitive** model. As with all concentrations in ITC, effective concentrations evolve during the titration due to dilution and displacement.

## Buffer Subtraction

Buffer subtraction removes background heats measured in a reference buffer experiment from one or more target experiments. The reference experiment and target experiments must first be loaded and processed in the project.

The subtraction tool supports three methods:

* **Matched injection:** subtracts the corresponding included buffer injection, using nearby valid injections when an exact match is unavailable.
* **Linear:** fits a linear background trend across the included buffer injections and evaluates that trend for each target injection.
* **Exponential decay:** fits a decaying background model across included buffer injections and evaluates the fitted background for each target injection.

The subtraction preview allows the selected model to be inspected before it is applied. Buffer subtraction is stored as part of the processed experiment state and does not modify the original raw data files.

## Tandem Experiment Concatenation

Tandem experiments are titrations that continue after one or more syringe reloads while retaining the contents of the reaction cell. The individual recorded segments must be merged before they can be analyzed as one continuous titration.

The tandem experiment merger combines selected datasets into one merged experiment, preserving the injection sequence and recalculating concentration progression across segment boundaries.

### Standard Concatenation

Standard concatenation treats the syringe reload as a continuation of the titration without explicitly modelling mixing between the syringe dead volume and the active cell volume. This corresponds to the conventional concatenation approach when reload-related mixing is assumed to be negligible.

### Back-Mixing Mode

Back-mixing mode accounts for exchange between displaced solution in the syringe stem or overflow volume and the active cell content between syringe loads.

The merger allows the following back-mixing settings to be specified:

* The relevant dead volume.
* Whether displaced titrated solution was removed between segments.
* The fraction of the remaining dead-volume solution that mixes back into the active cell.

These settings affect the starting cell and titrant concentrations for later segments. The merged experiment stores the calculated starting concentrations for each segment, so subsequent processing, fitting and project saving preserve the tandem mass balance.

## Fitting Algorithms and Error Estimation
Model fitting in FT-ITC Analysis is based on nonlinear optimization of model parameters against integrated heats. Injection uncertainties (see [Injection Error Estimation](https://github.com/FrederikTheisen/FT-ITC-Analysis/wiki/Using-the-Software#injection-error-estimation)) can be used for weighting, so injections with larger uncertainty contribute less strongly to the objective function.

Error estimates may be reported for fitted parameters depending on model and analysis mode (single vs multi vs global) and the selected estimation method.

## Parameter Uncertainties
The uncertainty reported for each fitted model parameter is a **statistical uncertainty**, estimated by repeatedly refitting the dataset after adding realistic measurement noise. FT-ITC Analysis provides two resampling-based approaches:

* **Residual bootstrapping (default):** Fit residuals from the optimal solution are treated as an empirical description of measurement noise. Synthetic datasets are generated by resampling/adding this noise and refitting to obtain a distribution for each parameter.
* **Leave-one-out refitting:** The fit is repeated multiple times while removing one data point at a time. Data points are injections for single-experiment fits, or entire datasets for global analyses.

For each parameter (e.g., *N*, $\Delta H$, $K_d$), FT-ITC Analysis collects the distribution of fitted values across refits. The reported parameter “error” is derived from this distribution (typically as a standard deviation).

Reported parameter values are **not** averages. They are the single best-fit values that minimize the loss function; only the uncertainties are derived from the resampling + refitting procedure.

### Derived Quantities
Derived parameters such as $\Delta G$ and $T\Delta S$ are also reported with uncertainties. These are computed from the refitted parameter distributions in the same way as the fitted parameters (i.e., by evaluating the derived quantity for each refit and taking the spread of that distribution).

### Concentration Uncertainty Propagation
If concentration uncertainties are provided for cell and syringe solutions, FT-ITC Analysis can propagate these into parameter uncertainties by allowing refits to include concentration perturbations within the entered uncertainty bounds.

### Displaying and Exporting Uncertainty

FT-ITC Analysis can present available uncertainty information as standard deviations, 95% confidence intervals, or both. The general uncertainty display preference controls how formatted values are shown in the interface where interval information is available.

The Analysis Result exporter provides a separate export choice for uncertainty formatting. Changing the display or export format does not change the fitted solution or the underlying uncertainty calculation; it only changes how the available uncertainty information is presented.

## Saved File Format
FT-ITC Analysis uses `.ftitc` files as project documents. A saved file contains:
* Imported experiment data and associated metadata.
* Processing state (baseline definition, integration regions).
* Analysis results (single/multi/global fits where applicable).
* Experiment attributes used for sorting and derived analyses.

The `.ftitc` format is designed to make projects portable and reproducible within FT-ITC Analysis. Raw data files are not modified by the program.