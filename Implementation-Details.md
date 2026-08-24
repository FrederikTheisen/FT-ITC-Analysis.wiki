# Implementation Details

This page describes the numerical methods and state transformations implemented by FT-ITC Analysis. It is technical documentation, not a public API, SDK, or compatibility contract. Code fragments are simplified pseudocode derived from the application source; they omit UI validation, cancellation, recovery, and platform-specific exception handling unless those details affect the calculation.

Verified against FT-ITC Analysis 1.4.3 at commit `7a19b583468b4b087e130e4b27c8140cd428339a` on 2026-08-24. The details below describe that verification point; implementation and persisted-format behavior can change in later commits.

The current implementation is organized around an `ExperimentData` object, a `DataProcessor`, model-specific analysis classes, `GlobalSolution`/`AnalysisResult` objects, and the native FTXTC persistence layer.

## Visible controls and compatibility state

The cross-platform Processing inspector currently exposes spline, polynomial, and segmented baselines, a time-offset integration editor, and a **Fit Peaks** action. The core processor also has compatibility state that is not a separate current user-facing choice. In particular, `IntegrationLengthMode` contains `Time`, `Factor`, and `Fit`: normal editing uses time offsets; factor-based processing remains supported for copied or persisted processor state; and `Fit` is a transient peak-fitting workflow that is normalized back to `Time` after fitting and is written as time in the current FTXTC state. Treat these enum values as implementation state rather than a public UI/API contract.

The current analysis picker exposes **One-Set-Of-Sites**, **Two-Sets-Of-Sites**, **Competitive Binding**, and **Dissociation**. The core enum, model factory, and persistence registry retain additional model identifiers (including sequential binding, proline isomerization, two competing sites, and syringe-concentration uncertainty) for internal, legacy, or compatibility paths; those are not current picker choices.

## Baseline Correction

For a thermogram data point with measured differential power `measuredPower` and interpolated baseline `baselinePower`, the corrected signal is:

```text
correctedPower = measuredPower - baselinePower
```

The `DataProcessor` subtracts the selected baseline and then integrates every injection over its current integration interval. Unless the processor option is changed, data points inside integration regions are excluded from baseline fitting. Processing can be locked; a locked processor does not re-interpolate or allow graphical integration/spline edits.

The current workspace exposes spline, polynomial, and segmented baselines. The core also retains an asymmetric least-squares interpolator for compatibility with older data or internal workflows; it is not one of the current cross-platform workspace choices.

### Spline baseline

The spline interpolator places representative control points in the initial-delay region and in the non-integrated region of each injection. The point count is controlled by the **Sparse**, **Balanced**, or **Dense** density setting:

* Sparse places one automatically generated point per injection scope.
* Balanced places one or two points depending on the fraction of the scope occupied by the integration region.
* Dense increases the count as more of the injection scope remains available for baseline estimation, with the implementation’s configured maximum.

Representative control-point values use one of three core handle modes:

* **Mean:** arithmetic mean of the available baseline samples.
* **Median:** median of the available baseline samples.
* **Min volatility:** volatility-weighted average of the available samples.

The current Preferences UI exposes Mean and Median. Min volatility remains a persisted/core compatibility option and is not a current cross-platform preference choice.

When **Linear** interpolation is selected, the baseline is the piecewise-linear interpolation of the control points. **Smooth** interpolation uses a cubic Hermite spline. Its slopes are estimated from a curvature-penalized guide spline and are replaced by the exact segment slope for control-point pairs explicitly marked as linear.

The smooth guide fit minimizes a weighted point error plus a second-difference curvature penalty. Locked or user-defined points receive a larger point weight than automatically generated points. When automatic points are regenerated, locked points are merged into the generated set rather than duplicated.

```text
fitMatrix = pointWeights + smoothPenalty * secondDifferencePenalty
target    = pointWeights * pointValues
smoothed  = solve(fitMatrix, target)
guide     = naturalCubicSpline(times, smoothed)
```

Spline control points can be moved or inserted. Moving or editing a point locks it so that later automatic regeneration preserves the user’s change. A converted polynomial or segmented baseline is represented as a spline with generated control points and then processed through the same spline workflow.

### Polynomial baseline

The polynomial interpolator fits one polynomial to the time/power samples outside the selected integration regions. The current default degree is 12 and the default residual z-limit is 2; both are persisted as processor settings.

The fit repeatedly evaluates residuals, rejects samples whose absolute residual z-score exceeds the limit, refits, and stops when the residual sum of squares no longer changes materially or cancellation is requested:

```text
points = samples outside integration regions
fit    = polynomialLeastSquares(points, degree)

repeat:
    residuals = observed - evaluate(fit)
    retain    = abs(residual - mean) / sd < zLimit
    fit       = polynomialLeastSquares(retained, degree)
until residual sum is stable
```

The final polynomial is evaluated at every thermogram time point, including the integrated regions. This is why changing integration boundaries can also change a polynomial baseline when integrated samples are excluded from the fit.

### Segmented baseline

The segmented interpolator fits local polynomials centered on their segment intervals. The degree is clamped to 0, 1, or 2.

One initial-delay segment is fitted before the first injection. One injection-scope segment is fitted after each injection’s integration end and up to the next injection’s integration start or the end of the thermogram. The segment fit uses available non-integrated samples and falls back to nearby/raw samples when a segment has no eligible samples.

Inside an integration region, the baseline is a linear blend between the segment before the injection and the segment associated with that injection:

```text
weight = clamp((time - integrationStart) /
               (integrationEnd - integrationStart), 0, 1)
baseline = (1 - weight) * leftSegment(time)
         + weight * rightSegment(time)
```

The exact segment bounds, centers, polynomial coefficients, and injection identifiers are part of the saved processor state.

## Peak Integration

For injection `i`, the processor integrates the baseline-corrected samples strictly inside the selected interval. The implementation uses a left-rectangle accumulation over successive sample intervals:

```text
area = 0
t    = integrationStart

for point in correctedPoints where start < time < end:
    area += point.power * (point.time - t)
    t = point.time
```

The raw integrated area is stored separately from the optional buffer-subtracted area. The injection also records its actual cell concentration, actual titrant concentration, concentration ratio, inclusion state, heat direction, and uncertainty.

### Integration length modes

The core processor supports three states, but they do not have equal UI or persistence status:

* **Time:** the normal editable end offset. The value is clamped between the integration start and the injection delay.
* **Factor:** estimates a peak end offset from injection shape descriptors and scales it by the requested factor. The estimator uses local peak amplitude, noise, a fitted/estimated decay timescale, and a global timescale to keep the result within configured bounds. This state is used by compatibility/copy workflows and can be restored from FTXTC processor state; the current Processing inspector does not provide a standalone mode selector.
* **Fit:** runs the processor’s iterative peak-end estimator. It is an internal workflow state, not a current persistent user choice; the UI’s **Fit Peaks** action performs the fit and returns the processor to time mode, while current FTXTC writing serializes this state as time.

Integration start times are also clamped so that they remain inside the preceding data scope and leave at least the minimum integration interval.

### Integrated-heat uncertainty

The injection error estimate is derived from baseline-corrected power samples surrounding the integration region and from the number of corrected samples inside it. For injection `i`, the surrounding window starts at the preceding injection's integration end, or at time zero for the first injection, and ends at `injection.Time + injection.Delay`. The start can move earlier to retain at least 10 seconds before the current integration start. Samples inside the current integration region are excluded, while the exclusion end is shortened when necessary to retain the final 10 seconds of the injection scope.

Let `p_j` be the `N_B` surrounding baseline-corrected power samples. The implementation obtains a robust preliminary scale from their median absolute deviation:

```text
m      = median(p_j)
MAD    = median(abs(p_j - m))
sigma0 = 1.4826 * MAD
cap    = 6 * sigma0

p_j,c^2 = min(p_j^2, cap^2)
sigma_P = sqrt(sum(p_j,c^2) / (N_B - 1))
```

If `sigma0` is zero, the code floors it at `1e-12` before applying the cap. Capping affects the RMS power-noise calculation only; it neither removes points from processing nor changes the integrated heat.

The lag-one correlation estimate uses adjacent surrounding samples. A pair contributes to the numerator only when its time separation is no greater than `2 * dt`, where `dt` is the experiment sampling interval:

```text
r1 = sum(p_j * p_j-1 for j = 2 ... N_B and timeGap_j <= 2 * dt)
     / sum(p_j^2 for j = 2 ... N_B)
```

The result is clamped to `[-0.999, 0.85]`. The variance factor for a sum of `n` samples with AR(1)-style correlation `r` is:

```text
V(n, r) = n + 2 * sum((n - k) * r^k, k = 1 ... n - 1)
```

If `n_int` is the number of samples strictly inside the integration region, `n_before` and `n_after` are the surrounding counts on either side of the excluded region, and `T_int` is the integration length, the two heat-error contributions are:

```text
sigma_q_int = sigma_P * dt * sqrt(V(n_int, r1))

sigma_q_bl = sigma_P * T_int / N_B
             * sqrt(V(n_before, r1) + V(n_after, r1))

sigma_q = sqrt(sigma_q_int^2 + sigma_q_bl^2)

injectedAmount = syringeConcentration * injectionVolume
sigma_DeltaH   = sigma_q / injectedAmount
```

`sigma_q_int` is the noise accumulated across the integration samples. `sigma_q_bl` is uncertainty in the estimated baseline level applied across the integration duration. They are treated as independent and combined in quadrature. Division by the injected amount converts the heat error to the molar-heat standard deviation displayed as a ±1 SD error bar.

When `r1` is zero, `V(n, 0) = n`, giving the ordinary square-root accumulation for independent samples. Positive lag-one correlation increases the variance factor. Longer regions generally increase both terms, while more surrounding baseline samples reduce the baseline-level contribution.

The estimator returns and stores zero when fewer than two surrounding baseline points or fewer than two integrated samples are available. Integrated-heat readers likewise have no thermogram from which to derive this estimate. A stored zero therefore means that a processing-derived error may be unavailable, not that physical uncertainty is zero.

When buffer subtraction is applied, `FloatWithError` subtraction combines the target and reference standard deviations as:

```text
sigma_subtracted = sqrt(sigma_target^2 + sigma_reference^2)
```

This assumes independent target and reference errors. The resulting errors are available to graphs, tables, and optional fit weighting. They do not include concentration uncertainty, model-parameter uncertainty, confidence bands, processing-choice uncertainty, calibration error, or other systematic effects.

The equations above document FT-ITC Analysis rather than a published standard. For ITC integration context, see [Keller et al., *Analytical Chemistry* 84 (2012), 5066–5073](https://doi.org/10.1021/ac3007522) and [Scheuermann and Brautigam, *Methods* 76 (2015), 87–98](https://doi.org/10.1016/j.ymeth.2014.11.024). For statistical background, see [Rousseeuw and Croux, *JASA* 88 (1993), 1273–1283](https://doi.org/10.1080/01621459.1993.10476408) on robust scale estimation and [Bartlett, *JRSS B* 8 (1946), 27–41](https://doi.org/10.2307/2983611) on autocorrelated time series.

## Buffer Subtraction

Buffer subtraction attaches a reference-experiment identifier and a subtraction method to the target experiment. The raw target peak area remains unchanged; the current corrected peak area is calculated by subtracting a reference heat when the reference model can be evaluated.

The reference experiment must be distinct from the target and cannot itself be configured as a buffer-subtracted reference. Only included and integrated reference injections are valid for fitted background models.

### Matched injection

Matched subtraction first tries the reference injection with the same one-based injection number. If it is unavailable, the implementation searches for the nearest valid previous and next reference injections. If both exist, their `FloatWithError` values are averaged; otherwise the available side is used.

### Linear background

The linear model fits valid reference heat values against one-based injection number:

```text
referenceHeat(n) = intercept + slope * n
```

The residual standard deviation is stored with the evaluated reference heat when enough points remain to estimate it.

### Exponential-decay background

The exponential model requires at least three valid reference points and fits:

```text
referenceHeat(n) = offset + amplitude * exp(-exp(logRate) * n)
```

If the nonlinear fit fails, the model becomes unavailable for the target while the rest of the application remains usable. The fitted model’s residual spread is included in the reference heat uncertainty.

## Models and Fitting

The current model-selection list contains four models:

* One-Set-Of-Sites.
* Two-Sets-Of-Sites.
* Competitive Binding.
* Dissociation.

Additional models remain represented by the core enum, model factory, and persistence registry for internal, legacy, or compatibility paths, but are not returned by the current model-picker list.

### Loss function

For each included injection, the model residual is the observed corrected peak area minus the model evaluation including the fitted offset:

```text
residual = injection.PeakArea - model.Evaluate(injection.ID, withOffset: true)
```

With error weighting enabled, the residual is divided by the injection peak-area error. If that error is unavailable or non-positive, the implementation uses the mean of the other positive finite errors; if none exist, it uses a small numerical fallback. The objective is the sum of squared residuals. Global fitting sums the member-model losses after applying the global parameter mapping.

Fitted affinities are optimized as log10 association constants for numerical stability. Solution objects report dissociation constants and derived thermodynamic quantities in the configured display units.

### Injection concentration bookkeeping

Each model evaluates injection states using the experiment’s cell volume, syringe concentration, cell concentration, injection volume, and the actual concentration state stored on the injection. For a normal segment, the pre-injection state is the previous injection’s post-state; for a tandem segment, it is the stored segment-initial state.

The source applies the common MicroCal-style dilution progression to normal injections. Tandem experiments replace the initial state at each segment boundary with the concentration state calculated by the merger.

### Differential heat calculation

Models calculate a heat-content function `Q(cellConcentration, titrantConcentration)` and convert the change in heat content into an injection heat. The shared implementation applies the injection-volume correction:

```text
Qi    = heatContent(actualCellConcentration,
                   actualTitrantConcentration)
Qprev = heatContent(preInjectionCellConcentration,
                    preInjectionTitrantConcentration)

dQ = Qi + (injectionVolume / cellVolume) * (Qi + Qprev) / 2 - Qprev
```

The model-specific equilibrium equations determine `heatContent`; the shared concentration and volume bookkeeping is used by the models that derive from the common model implementation.

### Model-specific equilibrium calculations

#### One set of sites

The one-set-of-sites model uses association constant `K = 10^logK`, stoichiometry `N`, binding enthalpy `H`, and an offset. In ordinary mode, `N` scales the cell-side binding-site concentration. In syringe-correction mode, the configured fixed site count scales the cell side and the fitted `N` parameter is applied to the titrant side.

For the ordinary binding equation, let `ncell` be the site concentration, `ntit` the titrant concentration, `X = ntit / ncell`, and `C = 1 / (K * ncell)`. The heat content uses:

```text
boundTerm = 1 + X + C - sqrt((1 + X + C)^2 - 4X)
Q = cellVolume * ncell * H * boundTerm / 2
```

The differential heat is calculated from this heat content before the optional offset term is added.

#### Two sets of sites

The two-sets-of-sites model calculates `K1`, `K2`, `Kd1`, `Kd2`, site stoichiometries `N1`, `N2`, and fitted enthalpies `H1`, `H2`. It forms the cubic mass-balance coefficients:

```text
p = Kd1 + Kd2 + (N1 + N2) * cellConcentration - titrant
q = (Kd2 * N1 + Kd1 * N2) * cellConcentration
    - (Kd1 + Kd2) * titrant + Kd1 * Kd2
r = -titrant * Kd1 * Kd2
```

The physically bounded free-titrant root of `x^3 + p x^2 + q x + r = 0` is found with the implementation’s bounded bisection path, then the fractional occupancies are:

```text
theta1 = K1 * x / (1 + K1 * x)
theta2 = K2 * x / (1 + K2 * x)
Q = cellVolume * cellConcentration *
    (N1 * theta1 * H1 + N2 * theta2 * H2)
```

Syringe-correction mode uses the configured fixed stoichiometries and applies the fitted syringe factor to the titrant concentration. The model can also lock or share duplicate parameters through its model options.

#### Competitive binding

The competitive model describes titrated ligand A competing with a pre-bound ligand B. The model options supply B’s concentration, affinity, and enthalpy. The current implementation computes dimensionless titrant/site ratios and solves the competitive mass-balance cubic for the physical free-protein fraction. The heat content is:

```text
Q = cellVolume * siteConcentration *
    (H_A * fractionBoundToA + H_B * fractionBoundToB)
```

The common differential-heat and offset calculations are then applied. Syringe-correction mode uses fixed site stoichiometry and applies the fitted correction factor to titrated ligand A.

#### Dissociation

The dissociation model represents self-association by dilution:

```text
2 M <-> D
Ka = [D] / [M]^2
C  = [M] + 2[D]
```

For total concentration `C`, the positive monomer root is:

```text
[M] = (-1 + sqrt(1 + 8 * Ka * C)) / (4 * Ka)
[D] = Ka * [M]^2
```

The injection heat is the fitted association enthalpy multiplied by the change in total dimer amount between the pre- and post-injection states, including dimer carried in by the syringe and displaced cell solution. The displayed affinity is converted to the corresponding dissociation constant.

### Thermodynamic quantities

The model solution reports fitted parameters such as stoichiometry, enthalpy, and affinity/dissociation constants, together with derived quantities such as Gibbs energy and entropy contributions. The affinity representation and display unit follow the application settings. Temperature-dependent solutions can expose standard enthalpy and heat-capacity terms.

For an association constant `K`, the common derived quantities are:

```text
Kd      = 1 / K
DeltaG  = -R * T * ln(K)
TDeltaS = DeltaG - DeltaH
```

#### Syringe concentration uncertainty model

The solver infrastructure includes a one-set-of-sites variant that treats syringe concentration uncertainty explicitly. This is separate from the ordinary one-set-of-sites model and is not currently exposed in the model-selection list. Concentration uncertainty can also be included as a perturbation during bootstrap or other resampling through model-clone options.

### Objective function and weighting

The solver minimizes residuals between observed injection enthalpies and model-predicted enthalpies. When **Weight by injection error** is selected, injection uncertainty contributes to the residual weighting so that measurements with larger estimated uncertainty have less influence.

The solver can use Nelder-Mead or Levenberg-Marquardt optimization, subject to the selected parameter-limit policy. A solution records the model, fitted parameters, loss, convergence information, constraints, weighting state, and uncertainty method.

## Multiple Experiments and Global Fitting

Multiple-experiment analysis constructs a global model containing the included experiments. Each member has its own experiment-specific data and solution. Supported parameter relationships can remain member-specific, use one common value, or follow a temperature-dependent relationship. **Locked** fixes an exposed value separately from those relationships.

Global model clones preserve the model options and experiment inputs needed for each repeated fit. Temperature-dependent relationships are represented in the global parameter state when the selected model exposes them.

An `AnalysisResult` captures a validity snapshot of the fit inputs. The snapshot includes data identity, concentrations and uncertainties, processing state, attributes, buffer subtraction, model options, and related fit inputs. Later changes can therefore mark a result as invalid for the current data without deleting the historical result.

### Temperature-dependent fitting

When enabled, the global solution can represent temperature-dependent enthalpy and related thermodynamic terms. The result view exposes temperature analysis only when the contributing experiments span more than the configured minimum temperature range.

## Parameter Uncertainty Estimation

Uncertainty estimation repeats model fitting on synthetic or reduced data. The best-fit value remains the original solution value; the repeated fits provide the reported spread and interval information.

### Residual bootstrapping

For each included injection, the implementation calculates the fitted enthalpy and residual. It shuffles the residual/error pairs and adds a sampled residual back to the fitted heat to build a synthetic injection set. The synthetic data retain the injection concentration state and inclusion information, then are refit using a cloned model.

If concentration uncertainty is included, cell and syringe concentration factors are perturbed independently using the entered fractional uncertainties. Actual cell and titrant concentrations on the clone are scaled consistently with those factors.

### Leave-one-out refitting

For a single experiment, leave-one-out refitting excludes one included injection at a time and refits the remaining injections. For a global analysis, it excludes one complete experiment at a time. Excluded original injections remain excluded in the clone.

### Reported uncertainty

`FloatWithError` stores a central value, standard deviation, and optional asymmetric lower and upper 95% bounds. For a fitted parameter distribution, the central value is the original best-fit value. The standard deviation is calculated around that best-fit value, while the interval is derived from the empirical distribution. Derived quantities are evaluated across the resampled parameter values rather than calculated only from the central values.

The UI can show standard deviation, 95% confidence interval, or both. The Analysis Result Exporter has its own uncertainty-format selection; formatting does not alter the stored fit or resampling result.

## Advanced Analysis

Advanced analyses operate on compatible one-set-of-sites `AnalysisResult` objects. The result setup determines whether each view is available:

* Temperature dependence requires a sufficient temperature span.
* Salt/electrostatics dependence requires sufficient ionic-strength variation and salt metadata on every contributing experiment.
* Protonation analysis requires buffer metadata on every contributing experiment and at least two buffer identities.

Each advanced analysis uses the fitted member solutions and resamples their uncertain values when estimating output uncertainty.

### Structuring: Spolar-Record method

The structuring analysis uses fitted temperature dependence of enthalpy and entropy. It derives heat-capacity change from the enthalpy slope and selects an evaluation temperature according to the configured isoentropic, mean-temperature, or reference-temperature mode.

The folded-state mode selects the polar/non-polar surface ratio used by the method. The calculation samples fitted dependencies and empirical method coefficients to estimate hydration entropy, conformational entropy, and the residue-count-like `R` output.

### Ionic strength and salt dependence

Ionic strength is taken from an explicit experiment attribute when present. Otherwise the application calculates contributions from salt attributes and, when the preference is enabled, buffer ionization contributions. Buffer pKa and charged-species populations are temperature-aware.

The electrostatics analysis fits affinity/dissociation-constant values against ionic strength. The current numerical implementation fits a linear relationship in `sqrt(ionicStrength)` for the available point estimate; the result type can also carry a curvature term for compatible persisted results. Uncertain member affinities are sampled and the dependence is refit repeatedly.

The result view exposes three salt display/fit modes:

* Affinity vs Salt.
* Debye-Hückel.
* Counter Ion Release.

Counter-ion release uses positive ion activity values and fits `log(affinity)` against `log(ion activity)`. At least three usable points are required for the linear release fit.

### Protonation enthalpy

For each contributing experiment, the application obtains the buffer protonation enthalpy at the experiment temperature and pairs it with the fitted total binding enthalpy. It fits:

```text
observedBindingEnthalpy = intrinsicBindingEnthalpy
                         + protonationChange * bufferProtonationEnthalpy
```

Repeated samples of fitted binding enthalpies provide uncertainty for the intrinsic binding enthalpy and protonation-change slope.

## Tandem Experiment Merging

Tandem experiments contain consecutive titration segments performed on the same cell contents after syringe reloads. The merger appends the recorded data and injection sequence in time order and records the first-injection index and starting active concentrations for every segment.

### Standard concatenation

Standard concatenation preserves the segment sequence and continues the ordinary concentration progression without applying a dead-volume back-mixing correction.

### Back-mixing bookkeeping

Back-mixing tracks active-cell and dead/overflow compartments. Let `Vcell` be the cell volume, `Vdead` the current dead volume, `nM` the macromolecule amount, and `nL` the titrant amount. For an injection of volume `v`, the implementation first mixes the injected titrant with the active cell, then displaces the fraction `v / (Vcell + v)` into the dead compartment:

```text
fractionRemaining = Vcell / (Vcell + v)
fractionDisplaced  = v / (Vcell + v)

activeAfter = mixedBefore * fractionRemaining
deadAfter   = deadBefore + mixedBefore * fractionDisplaced
```

Each injection receives the resulting active-cell and active-titrant concentrations and their ratio.

Between segments, optional overflow removal removes an equivalent fraction of material from the dead compartment. A selected mixing fraction then transfers part of the remaining dead volume into the active cell and updates both compartments. The settings are:

* Whether displaced solution was removed.
* The relevant dead volume.
* The fraction of remaining dead solution that mixes back into the cell.

The calculated segment-start concentrations are stored on the merged experiment and are used by subsequent model evaluation and fitting.

## Native FTXTC Persistence

`.ftxtc` is the current native project format. It is a ZIP package containing a manifest, normalized JSON metadata, typed FTXB binary matrices, and checksums. The format is versioned independently of the legacy `.ftitc` text format.

The manifest declares the format, schema version, writer version, root document, media types, uncompressed lengths, and SHA-256 hashes. Before restoring a document, the reader validates safe unique paths, package limits, declarations, lengths, hashes, the root schema, and object references.

The project graph stores experiments, normalized solutions, and results once and references them by stable identifiers. Experiment metadata includes source format, concentrations and uncertainties, instruments, typed attributes, injections, tandem segments, processor settings, raw thermogram data, saved baseline, raw peak areas, and optional attached solutions. Corrected thermogram points and current buffer-subtracted peak areas are reconstructed after all references are available; loading does not rerun interpolation or peak integration.

Solutions store stable model identifiers, model options, constraints, fitted parameters, locks, convergence, reported uncertainty values, and error-estimation state. Bootstrap data are stored as explicit replicate indices plus typed matrices for parameters, locks, injection state, and inclusion flags. Evaluated curves and confidence arrays are regenerated from the versioned model and saved bootstrap state.

Results store global-solution identity, member-solution references, model and constraints, global parameters, convergence, a historical fit-input validity snapshot, and completed advanced-analysis outputs. A missing optional advanced-analysis subtype means that analysis has not completed.

Normal reads restore the saved state without rerunning calculations. Root-level corruption is fatal. Recovery mode may omit damaged optional components, returns a detached dirty document, and requires **Save As…** to write a new valid project.

See the repository’s [FTXTC format specification](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/FTXTC_FORMAT.md) for package-layout, schema, JSON, and FTXB details.
