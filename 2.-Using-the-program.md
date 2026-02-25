# Getting Started Using FT-ITC Analysis
This page contains information on how FT-ITC Analysis works and how to get started using the program.

## Loading Data
FT-ITC is designed to work with raw ITC data and handle everything from the instrument to the production of publication quality figures. When opening the program, the user is prompted to either browse [ENTER] for files or load the last accessed data file [SPACE]. When data has been loaded it can be inspected in the 'Overview' tab of the main user interface area. Here you will be able to see information about the experiment such as the instrument used and its properties, the date and duration of the experiment, and cell and syringe concentrations.

Concentrations can be edited in the experiment details window along with temperature and other attributes. 

### Compatible File Formats
The program is capable of reading the following file types:
* Raw `.itc` files from MicroCal style calorimeters (incl Malvern Panalytical). 
* TA Instruments files if they are exported in the `.TA` format from TA NanoAnalyze.
* FT-ITC Analysis saved `.ftitc` files that can also be read.

Once files have been loaded, the data will behave essentially the same independent of the instrument model. The program does not and cannot change the data files. Once a file is loaded, the information is stored inside the program. Changing or moving the original data file will not affect the data that is loaded into the program.
Species concentration in the cell and dilution from injection volume is handled as described by MicroCal:

$$
[cell] = [cell]_0 \cdot \frac{1 - \Delta V/2V_0}{1 + \Delta V/2V_0}
$$
$$
[syringe] = [syringe]_0 \cdot \frac{\Delta V}{V_0} \cdot \frac{1 - \Delta V}{2V_0}
$$

where the initial concentrations correspond to the concentrations in cell and in the syringe.

### Duplicating Data
Data files can be duplicated in the program to compare different processing and analysis workflows.

### Removing Data
Data can be removed from the project by clicking the 'X' icon in the top right of the list view on the left hand side of the user interface. The program does not touch the raw data files. 

## Processing Data
The first step of analysing ITC data is the processing step. Processing consists of defining the baseline and the peak integration regions. Peaks are integrated using the quadratic approach of simply summing the product of step size and power output. In the processing view, the user can adjust the zoom using the control in the lower left corner or by dragging a zoom region around what they want to display. The user can zoom to specific injection by double clicking in the 'injection scope' (the period from injection start to the following injection).

### Selecting a Baseline Type
FT-ITC Analysis supports two different baseline interpolator types:

* **Spline:** Interpolate a line between a small number of defined points.
* **Polynomial:** Iteratively fit a polynomial function to the data, while discarding outlier datapoints.

The spline based baseline works by interpolating a line between handle points. The handles are placed automatically at the average of the injection regions. The spline interpolator can be smooth or linear. It is also possible to use a handle mode where the user can adjust the tangent at each point. The user can also place addition spline points where they want by right clicking and manually move the points up and down.

The polynomial base has limited adjustability but often performs well for low noise isotherms. The user can adjust the polynomial degree between 0 and 20th order. Lower order produces a less flexible baseline by may not match the actual baseline very well.

By default both algorithms disregard data within the integration regions. This means that the baseline will update when integration start and end times are changed.

### Setting the Integration Region
Setting a correct integration region is important for accuracy and to limit experimental noise. Using the entire injection scope for integration will often result in increased noise. FT-ITC Analysis allows user to adjust all integration region simultaneously using the 'integration start delay and region length' sliders. Two modes exist for this option:

* **Time based:** Adjust the length of all injection identically.
* **Factor based:** Adjusts the length based on the peak shape of individual injections.

It is also possible to adjust each injection individually by dragging the blue region markers. The user can zoom to a single injection and accurately adjust the integration end points. In this mode, pressing SPACE will copy the current integration length to the next injection and move the view, making quick and precise adjustment possible.

### Injection Error Estimation
The error bar drawn on each injection point represents the program’s estimate of the standard uncertainty of that injection’s integrated heat, $\sigma_{q,i}$. The value is computed as the combination of an integration-noise contribution and a baseline-level contribution:

$$
\sigma_{q,i} = \sqrt{\sigma_{q,i,int}^2 + \sigma_{q,i,bl}^2}
$$

Integration noise contribution:

$$
\sigma_{q,i,int} = \sigma_{p,i} \cdot \Delta t \cdot \sqrt{N_{int,eff}}
$$

Here, $\sigma_{p,i}$ is the baseline RMS noise level estimated from non-integrated points surrounding injection $i$, $∆t$ is the sampling interval, and $N_{int,eff}$ is an effective number of integrated samples. $N_{int,eff}$ is based on the actual number of integrated samples ($N_{int}$), but adjusted to compensate for autocorrelation in the baseline noise (neighboring samples are not fully independent).

Baseline level contribution:

$$
\sigma_{q,i,bl} = \sigma_{p,i} \cdot \frac {T_{int}} {\sqrt{N_{bl,eff}}}
$$

Here, $T_{int}$ is the integration length (seconds), and $N_{bl,eff}$ is an effective number of baseline samples used to estimate the baseline level. As above, $N_{bl,eff}$ is adjusted to compensate for autocorrelation in the baseline noise.

## Analyzing Data
Data model fitting is done on the **Analysis** tab. FT-ITC Analysis currently supports four different models:

* **One-set-of-sites:** A single binding process with one class of sites (typical parameters include stoichiometry, affinity, and binding enthalpy).
* **Two-sets-of-sites:** Two independent classes of binding sites fitted simultaneously (two affinities/enthalpies and associated stoichiometries).
* **Competitive:** A binding model including a competing species (useful for displacement or competition experiments).
* **Dissociation:** A model describing association/dissociation equilibria (useful when the titration signal depends on a coupled self-association or dissociation process).

All models are implemented as described by MicroCal in their documentation.

### Single Experiment Analysis
The default method of analysis is to analyse one experiment at a time. Select a model, set fitting options, and provide initial parameter guesses. You can also exclude injections (for example, the first injection or injections with obvious artifacts) before fitting.

### Multi Experiment Analysis
It is possible to analyse multiple loaded experiments at the same time by using **Multiple Experiments** mode. In this mode, all included datasets are analysed in parallel and a combined analysis result is added to the data list.

If the selected experiments were performed at different temperatures, the analysis result can consider this temperature variation to estimate temperature-dependent behaviour (including heat capacity change upon binding where applicable). Analysis results can also enable further derived analyses depending on the temperature and buffer/salt conditions attributed to the analysed experiments.

### Global Fitting
FT-ITC Analysis can perform global fits of multiple experiments simultaneously. Global fitting is useful for difficult interactions and for applying constraints across experiments (for example, shared parameters across replicates, concentrations, or conditions).

A global fit typically follows this workflow:
1. Load and process the relevant experiments.
2. Mark the experiments you want to include (Include/Exclude).
3. In the **Analysis** tab, enable global fitting and select the model.
4. Choose which parameters are shared and which are allowed to vary between experiments.
5. Run the fit.

Global fitting stores its output as a new result object in the data list. If you have experiments at multiple temperatures, global fitting can be used to estimate the heat capacity change upon binding, which is often useful for thermodynamic interpretation.

## Presenting Data
FT-ITC Analysis is designed to produce consistent, publication-oriented plots directly from processed and fitted datasets. Presentation options are available from the processing and analysis views, and from analysis result objects.

Typical presentation workflows include:
* Comparing processed thermograms across experiments (baseline and integration choices).
* Comparing isotherms and fitted models across conditions (temperature, salt, buffer, concentration).
* Displaying residuals to identify systematic deviations or outlier injections.
* Creating figures with consistent axes and styling to make comparisons compact and unambiguous.

### The Final Figure
The standard figure layout follows the classical ITC presentation style:
* A plot of the baseline-corrected thermogram (power vs time).
* A plot of integrated heats with the fitted model overlay (and optional residuals).

The figure is generated from the current processing state and analysis result. Changing baseline or integration settings updates the integrated heats, which in turn updates the fit and the final figure.

### Exporting Data
FT-ITC Analysis includes export functions for figures and processed results. Depending on the export tool, you can typically export:
* Figure graphics for manuscripts/presentations.
* Integrated heats and associated uncertainties.
* Fitted parameters from single, multi, or global analyses (including confidence estimates where available).

Export is performed from the relevant view (experiment or analysis result), using the application’s export controls.

# Additional Features

## Experiment Designer
The experiment designer supports planning ITC experiments from within FT-ITC Analysis. It is intended for quickly checking experimental feasibility and setting up reasonable titration conditions before collecting data.

Typical uses include:
* Estimating sensible concentration ranges for cell and syringe.
* Designing injection schemes (number of injections and injection volumes).
* Checking whether conditions are likely to produce interpretable binding isotherms for the chosen model.

## Experiment Attributes
Experiment attributes are metadata attached to each dataset. Attributes are used for sorting, grouping, derived analyses, and for applying constraints in multi/global fitting.

Attributes can be edited in the experiment details view and are stored in `.ftitc` project files.

### Buffer, Salt, Ionic Strength
Buffer and salt attributes can be assigned to experiments to support:
* Sorting and filtering by condition.
* Derived analyses that depend on ionic strength or buffer identity.
* Protonation-related corrections/interpretations where appropriate.

When buffer and salt information is available, ionic strength can be computed and used throughout the application (for example in condition-dependent plots).

### Competitor Concentration
Competitor concentration attributes are used by the **Competitive** model. This includes identifying the competitor species and providing its concentration under the relevant experimental setup (cell and/or syringe as appropriate). As with all concentrations in ITC, effective concentrations evolve during the titration due to dilution and displacement.

## Buffer Subtraction
Buffer subtraction is provided as a dedicated tool. The workflow is:
1. Select a reference buffer experiment.
2. Select one or more target experiments.
3. Apply subtraction to generate buffer-corrected datasets.

Buffer subtraction operates on loaded data within the project and does not modify raw data files.

## Tandem Experiment Concatenation
Tandem experiments can be collected by refilling the syringe during an ongoing sequence, producing multiple segments that should be treated as a single continuous titration. The tandem experiment merger is used to combine these datasets into a single merged experiment.

The merger tool is designed to preserve injection bookkeeping and concentration tracking across segments, so that the resulting dataset behaves like a single experiment in processing and analysis.

### Back-Mixing Mode
During a syringe reload, assumptions about mixing between the syringe stem and the cell can affect the effective concentrations and therefore the resulting heats. The tandem merger supports a **back-mixing** model that accounts for partial mixing during reload, rather than assuming an idealized “no mixing” case. This can improve fidelity for tandem datasets where reload-related mixing is non-negligible.

# Technical Aspects

## Fitting Algorithms and Error Estimation
Model fitting in FT-ITC Analysis is based on nonlinear optimisation of model parameters against the integrated heats. Injection uncertainties (see *Injection Error Estimation*) can be used for weighting, so injections with larger uncertainty contribute less strongly to the objective function.

Error estimates may be reported for fitted parameters depending on model and analysis mode (single vs multi vs global) and the selected estimation method.

## Parameter Uncertainties
The uncertainty reported for each fitted model parameter is a **statistical uncertainty**, estimated by repeatedly refitting the dataset after adding realistic measurement noise. FT-ITC Analysis provides two resampling-based approaches:

* **Residual bootstrapping (default):** The fit residuals from the optimal solution are treated as an empirical description of the measurement noise. Synthetic datasets are generated by resampling/adding this noise and refitting to obtain a distribution for each parameter.
* **Leave-one-out refitting:** The fit is repeated multiple times while removing one data point at a time. Data points are injections for single-experiment fits, or entire datasets for global analyses.

For each parameter (e.g., *N*, $\Delta H$, $K_d$), FT-ITC Analysis collects the distribution of fitted values across the refits. The reported parameter “error” is derived from this distribution (typically as a standard deviation).

The reported parameter values are **not** averages. They are the single best-fit values that minimize the loss function; only the uncertainties are derived from the resample + refitting procedure.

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

The `.ftitc` file is designed to make projects portable and reproducible within FT-ITC Analysis. Raw data files are not modified by the program.

