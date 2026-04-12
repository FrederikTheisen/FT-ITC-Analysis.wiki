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
After import, the raw file is parsed and stored in the current project/session. Moving or renaming the original raw file does not affect datasets that are already loaded. To make a project portable across computers, save it as a `.ftitc` file (see [Saved File Format](https://github.com/FrederikTheisen/FT-ITC-Analysis/wiki/Using-the-program#saved-file-format)).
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
FT-ITC Analysis supports two baseline interpolators:

* **Spline:** interpolates between baseline handle points
* **Polynomial:** fits a polynomial iteratively while rejecting outlier points such as peaks

**Spline baseline.** Handle points are placed automatically using averages of baseline regions around injections. The spline can be either smooth or linear. In handle mode, tangents can be adjusted. Additional handle points can be added by `right-clicking`, and existing points can be moved vertically to improve the baseline.

**Polynomial baseline.** This method offers less manual control but can perform well on low-noise thermograms. The polynomial degree can be adjusted from 0 to 20. Lower degrees give a less flexible baseline and may fail to capture drift, whereas higher degrees give more flexibility but increase the risk of overfitting.

By default, both baseline methods exclude points inside the integration regions. As a result, changing integration start or end positions also changes the baseline fit.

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

## Presenting Data
FT-ITC Analysis is designed to produce consistent, publication-oriented plots directly from raw data.

### The Final Figure
The publication figure layout follows the classical ITC presentation style:
* Thermogram (baseline-corrected power vs time).
* Integrated heats with model overlay (and optional residuals).

Figures are generated from the current processing state and analysis result. Changing baseline or integration settings updates integrated heats, which updates the fit and the final figure.

### Exporting Data
FT-ITC Analysis includes export functions for processed results. Depending on the export tool, you can typically export:
* Integrated heats and associated uncertainties.
* Fitted parameters from multi-experiment and global analyses (including confidence estimates where available).

Export of data is done in the under File > Export in the menu bar. Fitted parameters can be exported from the *analysis result* view by clicking the 'Copy results to clipboard' button in the lower right-hand corner.

# Additional Features

## Experiment Designer
The experiment designer supports planning ITC experiments from within FT-ITC Analysis. It is intended for quickly checking experimental feasibility and setting up reasonable titration conditions before collecting data.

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
Buffer subtraction is provided as a dedicated tool. The workflow is:
1. Select a reference buffer experiment.
2. Select one or more target experiments.
3. Apply subtraction to generate buffer-corrected datasets.

Buffer subtraction operates on loaded data within the project and does not modify raw data files.

## Tandem Experiment Concatenation
Tandem experiments can be collected by refilling the syringe during an ongoing sequence, producing multiple segments that should be treated as a single continuous titration. The tandem experiment merger combines these datasets into a single merged experiment.

The merger tool preserves injection bookkeeping and concentration tracking across segments, so the merged dataset behaves like a single experiment in processing and analysis.

### Back-Mixing Mode
During a syringe reload, assumptions about mixing between the syringe stem and the cell can affect the effective concentrations and therefore the resulting heats. The tandem merger supports a **back-mixing** model that accounts for partial mixing during reload, rather than assuming an idealized “no mixing” case. This can improve fidelity for tandem datasets where reload-related mixing is non-negligible.

# Technical Aspects

## Fitting Algorithms and Error Estimation
Model fitting in FT-ITC Analysis is based on nonlinear optimization of model parameters against integrated heats. Injection uncertainties (see [Injection Error Estimation](https://github.com/FrederikTheisen/FT-ITC-Analysis/wiki/Using-the-program#injection-error-estimation)) can be used for weighting, so injections with larger uncertainty contribute less strongly to the objective function.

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

## Saved File Format
FT-ITC Analysis uses `.ftitc` files as project documents. A saved file contains:
* Imported experiment data and associated metadata.
* Processing state (baseline definition, integration regions).
* Analysis results (single/multi/global fits where applicable).
* Experiment attributes used for sorting and derived analyses.

The `.ftitc` format is designed to make projects portable and reproducible within FT-ITC Analysis. Raw data files are not modified by the program.