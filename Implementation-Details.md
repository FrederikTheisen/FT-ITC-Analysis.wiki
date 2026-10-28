# Implementation Details

This page describes the numerical methods and state transformations implemented by FT-ITC Analysis. It is technical documentation, not a public API, SDK, or compatibility contract. Code fragments are simplified pseudocode derived from the application source; they omit UI validation, cancellation, recovery, and platform-specific exception handling unless those details affect the calculation.

Reviewed against the application source and manual at [commit `a73fa054`](https://github.com/FrederikTheisen/FT-ITC-Analysis/commit/a73fa0540b89bef35c8994e4650781068b36c8b2) on 28 October 2026. This describes that source revision; installed release packages may differ. The [manual source](https://github.com/FrederikTheisen/FT-ITC-Analysis/tree/a73fa0540b89bef35c8994e4650781068b36c8b2/Documentation/UserManual) supplies workflow instructions and scientific assumptions.

The current implementation is organized around an `ExperimentData` object, a `DataProcessor`, model-specific analysis classes, `GlobalSolution`/`AnalysisResult` objects, and the native FTXTC persistence layer.

## Visible controls and compatibility state

The cross-platform Processing inspector exposes spline, polynomial, and segmented baselines, time-offset integration controls, and **Fit Peaks**. The core `IntegrationLengthMode` contains `Time`, `Factor`, and `Fit`. Time records manual boundaries, Factor supports compatibility/copy state, and Fit records endpoints obtained through Fit Peaks. All three have persisted identifiers; they are not three separate choices in the current inspector.

The current analysis picker exposes **One-Set-Of-Sites**, **Two-Sets-Of-Sites**, **Sequential Binding Sites** (2–4 steps), **Competitive Binding**, and **Dissociation**. The **Offset** model supplies the constant dilution-heat Null comparison; Null describes the no-binding role. Enum membership alone does not establish that a model appears in the picker.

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

Each power sample represents the trailing-period average ending at its timestamp. The processor integrates the baseline-corrected trace using right endpoints, including partial sample periods at the selected boundaries:

```text
for consecutive corrected samples (previous, current):
    intervalStart = max(integrationStart, previous.time)
    intervalEnd   = min(integrationEnd, current.time)
    if intervalEnd > intervalStart:
        duration = intervalEnd - intervalStart
        area += current.power * duration
```

The integration is limited to the recorded trace; it does not extrapolate beyond the data. The raw integrated area is stored separately from the optional buffer-subtracted area. Integration does not change concentrations, injection inclusion, or model parameters.

Source: [InjectionData.Integrate](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/a73fa0540b89bef35c8994e4650781068b36c8b2/AnalysisITC.Core/DataClasses/InjectionData.cs).

### Integration length modes

The core processor records three states. The inspector exposes time-offset controls and the Fit Peaks action:

* **Time:** the normal editable end offset. The value is clamped between the integration start and the injection delay.
* **Factor:** estimates a peak end offset from injection shape descriptors and scales it by the requested factor. The estimator uses local peak amplitude, noise, a fitted/estimated decay timescale, and a global timescale to keep the result within configured bounds. This state is used by compatibility/copy workflows and can be restored from FTXTC processor state; the current Processing inspector does not provide a standalone mode selector.
* **Fit:** records successful all-injection Fit Peaks processing and is saved as `fit`. The workflow estimates endpoints on baseline-corrected peaks, refines the baseline when applicable, and reintegrates with the final regions. Failed or unstable fitting restores the previous state. Moving an end boundary, using Length, or copying a region marks boundaries as manual; copying Fit Peaks processing to another experiment reruns peak fitting there.

Integration start times are also clamped so that they remain inside the preceding data scope and leave at least the minimum integration interval.

### Integrated-heat uncertainty

The injection error estimate is derived from surrounding baseline-corrected power samples and the actual sample-period durations contributing to integration. For injection `i`, the surrounding window starts at the preceding injection's integration end, or at time zero for the first injection, and ends at `injection.Time + injection.Delay`. The start can move earlier to retain at least 10 seconds before the current integration start. Samples inside the current integration region are excluded, while the exclusion end is shortened when necessary to retain the final 10 seconds of the injection scope.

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

The lag-one correlation estimate uses adjacent surrounding samples. A pair contributes to both sums only when its time separation is no greater than `2 * dt`, where `dt` is the experiment sampling interval:

```text
eligiblePairs = adjacent surrounding samples with timeGap <= 2 * dt
r1 = sum(p_j * p_j-1 over eligiblePairs)
     / sum(p_j^2 over the same eligiblePairs)
```

The result is clamped to `[-0.999, 0.85]`. The variance factor for a sum of `n` samples with AR(1)-style correlation `r` is:

```text
V(n, r) = n + 2 * sum((n - k) * r^k, k = 1 ... n - 1)
```

Let `w_j` be each contributing sample-period duration in seconds, `n_before` and `n_after` the surrounding counts on either side of the excluded region, and `T_int` the selected integration duration. The two heat-error contributions are:

```text
sigma_q_int = sigma_P * sqrt(sum(w_j * w_k * r1^abs(j-k) over j,k))

sigma_q_bl = sigma_P * T_int / N_B
             * sqrt(V(n_before, r1) + V(n_after, r1))

sigma_q = sqrt(sigma_q_int^2 + sigma_q_bl^2)

injectedAmount = syringeConcentration * injectionVolume
sigma_DeltaH   = sigma_q / injectedAmount
```

`sigma_q_int` is the noise accumulated with the same durations used for the heat integral, including fractional boundary periods. Its correlation follows sample-order separation. `sigma_q_bl` is uncertainty in the estimated baseline level applied across the selected integration duration. They are treated as independent and combined in quadrature. Division by the injected amount converts the heat error to the molar-heat standard deviation displayed as a ±1 SD error bar.

For equal contributing durations `dt`, the integration variance factor reduces to `dt^2 * V(n, r1)`. When `r1` is zero, it becomes the sum of squared durations. Positive lag-one correlation increases the variance factor. More surrounding baseline samples reduce the baseline-level contribution under this model.

The estimator stores zero if there is no contributing integration interval or fewer than two surrounding baseline points. Integrated-heat imports have no thermogram from which to derive this estimate. No additional error is invented when the stored error is zero; a finite positive SD is required before an injection can enter a weighted fit.

When buffer subtraction is applied, `FloatWithError` subtraction combines the target and reference standard deviations as:

```text
sigma_subtracted = sqrt(sigma_target^2 + sigma_reference^2)
```

This assumes independent target and reference errors. The resulting errors are available to graphs, tables, and optional fit weighting. They do not include concentration uncertainty, model-parameter uncertainty, confidence bands, processing-choice uncertainty, calibration error, or other systematic effects.

The equations above document FT-ITC Analysis rather than a published standard. For ITC integration context, see [Keller et al., *Analytical Chemistry* 84 (2012), 5066–5073](https://doi.org/10.1021/ac3007522) and [Scheuermann and Brautigam, *Methods* 76 (2015), 87–98](https://doi.org/10.1016/j.ymeth.2014.11.024). For statistical background, see [Rousseeuw and Croux, *JASA* 88 (1993), 1273–1283](https://doi.org/10.1080/01621459.1993.10476408) on robust scale estimation and [Bartlett, *JRSS B* 8 (1946), 27–41](https://doi.org/10.2307/2983611) on autocorrelated time series.

## Buffer Subtraction

Buffer subtraction attaches a reference-experiment identifier and a subtraction method to the target experiment. The raw target peak area remains unchanged; the current corrected peak area is calculated by subtracting a reference heat when the reference model can be evaluated.

The reference must be distinct from the target and cannot itself have buffer subtraction. Buffer subtraction is unavailable for tandem experiments. Only included, integrated reference injections enter the reference models. Save Selected can retain reference-heat snapshots so a selected experiment can reopen without its live reference.

### Matched injection

Matched subtraction first tries the reference injection with the same one-based injection number. If it is unavailable, the implementation searches for the nearest valid previous and next reference injections. If both exist, their `FloatWithError` values are averaged; otherwise the available side is used.

### Linear background

The linear model fits valid reference heat values against one-based injection number:

```text
referenceHeat(n) = intercept + slope * n
```

The evaluated reference heat carries the SD of the fitted mean at that injection, calculated from residual scatter and the fit Jacobian. It does not carry the scatter of an individual reference observation.

### Exponential-decay background

The exponential model requires at least three valid reference points and fits:

```text
referenceHeat(n) = offset + amplitude * exp(-exp(logRate) * n)
```

If the nonlinear fit fails, the model becomes unavailable for the target while the rest of the application remains usable. As for Linear, reference uncertainty is the SD of the fitted mean from residual scatter and the fit Jacobian. The current calculation caps this SD at the residual SD for extrapolation or degenerate fits. With no residual degrees of freedom, the assigned reference SD is zero. Both fitted methods share correction uncertainty across target injections; the per-injection SDs do not represent that covariance.

## Models and Fitting

The current model-selection list contains five models:

* One-Set-Of-Sites.
* Two-Sets-Of-Sites.
* Sequential Binding Sites, with 2–4 ordered steps.
* Competitive Binding.
* Dissociation.

Offset is fitted separately as the constant dilution-heat Null model. Its heat is the fitted molar offset multiplied by injected amount. It is not an additional binding process or the general definition of a Null model.

### Loss function

For each included injection, the model residual is the observed corrected peak area minus the model evaluation including the fitted offset:

```text
residual = injection.PeakArea - model.Evaluate(injection.ID, withOffset: true)
```

The unweighted objective is the sum of squared heat residuals. With error weighting enabled, each residual is divided by its processing-derived peak-area SD before squaring. Every included injection must have a finite positive SD; this is checked before fitting. Global fitting sums member objectives after applying the global parameter mapping. The displayed RMSD is always `sqrt(sum(residual^2) / includedCount)`, without weighting; global RMSD pools the included injections across members.

Fitted affinities are optimized as log10 association constants for numerical stability. Solution objects report dissociation constants and derived thermodynamic quantities in the configured display units.

### Injection concentration bookkeeping

Injection bookkeeping selects both concentration progression and displaced-heat treatment. It is separate from background-heat models and between-reload mixing. The current default is **Discrete displacement**. Changing a preference supplies a default for new data; it does not switch existing experiments. An explicit method change in Experiment Details recalculates ordinary-experiment concentrations and invalidates its fits without reintegrating measured heat.

For one injection, let `v` be injection volume, `V` cell volume, `Cs` syringe concentration, `M` cell-side macromolecule concentration, and `X` total ligand concentration. Let `u` be cumulative injected volume divided by `V`.

| Method | Concentration progression |
| --- | --- |
| MicroCal | For an initially ligand-free cell: `M = M0 * (1-u/2)/(1+u/2)` and `X = Cs * u * (1-u/2)`. These are approximations. |
| Ideal continuous mixing | Per injection, `a = exp(-v/V)`, `Mend = a*Mstart`, and `Xend = a*Xstart + (1-a)*Cs`. |
| Discrete displacement | Per injection, `a = 1-v/V`, `Mend = a*Mstart`, and `Xend = a*Xstart + (1-a)*Cs`. Every injection is smaller than `V`; retained fractions multiply across shots. |

Delivered volumes still enter bookkeeping when their injections are excluded from fitting. Tandem segment starts come from the merger. Older projects retain their saved concentrations and heat method; missing provenance is not silently replaced with the current preference.

### Differential heat calculation

Let `Qstart`, `Qmid`, and `Qend` be equilibrium cell heat contents in joules before, halfway through, and after an injection. Before the molar offset is added, ordinary binding models use:

```text
MicroCal:
    q = Qend - Qstart + (v/V) * (Qstart + Qend)/2

Ideal continuous mixing:
    q = Qend - Qstart + (v/V) * (Qstart + 4*Qmid + Qend)/6

Discrete displacement:
    q = Qend - (1-v/V)*Qstart
```

Ideal continuous mixing uses one Simpson panel along the exponential concentration trajectory. It is a finite-injection approximation with no adaptive refinement, not a kinetic or imperfect-mixing model. Dissociation additionally accounts for incoming syringe heat content. The selected method can change fitted values even when measured peak areas are identical.

Sources: [InjectionDisplacementCalculator](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/a73fa0540b89bef35c8994e4650781068b36c8b2/AnalysisITC.Core/InjectionDisplacementCalculator.cs), [InjectionHeatCalculator](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/a73fa0540b89bef35c8994e4650781068b36c8b2/AnalysisITC.Core/Analysis2/InjectionHeatCalculator.cs), and [manual calculation and references](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/06-fitting-models.md#concentrations-and-injection-heat).

### Model-specific equilibrium calculations

#### One set of sites

The one-set-of-sites model uses association constant `K = 10^logK`, stoichiometry `N`, binding enthalpy `H`, and an offset. In ordinary mode, `N` scales the cell-side binding-site concentration. In syringe-correction mode, the configured fixed site count scales the cell side and the fitted correction factor `alpha` scales the titrant side. Internally that factor occupies the N-value parameter coordinate.

For the ordinary binding equation, let `ncell` be the site concentration, `ntit` the titrant concentration, `X = ntit / ncell`, and `C = 1 / (K * ncell)`. The heat content uses:

```text
boundTerm = 1 + X + C - sqrt((1 + X + C)^2 - 4X)
Q = cellVolume * ncell * H * boundTerm / 2
```

The differential heat is calculated from this heat content before the optional offset term is added.

#### Two sets of sites

The two-sets-of-sites model calculates `K1`, `K2`, `Kd1`, `Kd2`, site stoichiometries `N1`, `N2`, and fitted enthalpies `H1`, `H2`. Its ligand mass balance can be expanded to the cubic with coefficients:

```text
p = Kd1 + Kd2 + (N1 + N2) * cellConcentration - titrant
q = (Kd2 * N1 + Kd1 * N2) * cellConcentration
    - (Kd1 + Kd2) * titrant + Kd1 * Kd2
r = -titrant * Kd1 * Kd2
```

The production calculation solves the unexpanded ligand mass balance by bisection on free titrant between zero and total titrant, checking its residual at the concentration scale. The expanded cubic is retained as a separate calculation path. Given free titrant `x`, the occupancies are:

```text
theta1 = K1 * x / (1 + K1 * x)
theta2 = K2 * x / (1 + K2 * x)
Q = cellVolume * cellConcentration *
    (N1 * theta1 * H1 + N2 * theta2 * H2)
```

Syringe-correction mode uses the configured fixed stoichiometries and applies the fitted syringe factor to the titrant concentration. The model can also lock or share duplicate parameters through its model options.

#### Sequential binding sites

The model has 2–4 ordered macroscopic binding steps, one association constant `Ki` and one molar step enthalpy `Hi` per step, and one molar injection-heat offset. It has no fitted N-value or syringe activity. With free ligand `x`, total macromolecule `M`, and total ligand `X`:

```text
beta0 = 1
betai = product(Kj, j = 1 ... i)
wi    = betai * x^i
Fi    = wi / sum(wj, j = 0 ... n)
X     = x + M * sum(i*Fi, i = 0 ... n)
Q     = V * M * sum(Fi * sum(Hj, j = 1 ... i), i = 1 ... n)
```

The ligand balance determines free ligand. Step enthalpies are accumulated within each occupied state. Steps have a physical order and are not interchangeable site labels. These are macroscopic step constants, not microscopic intrinsic site affinities; reverse titrations with macromolecule in the syringe are outside this model.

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

The model solution reports fitted parameters such as stoichiometry, enthalpy, and affinity/dissociation constants, together with derived quantities such as Gibbs energy and entropy contributions. Affinity is entered and reported as Kd; the optimizer uses log10 association constants internally. Display units follow the application settings. Temperature-dependent solutions can expose standard enthalpy and heat-capacity terms.

For an association constant `K`, the common derived quantities are:

```text
Kd      = 1 / K
DeltaG  = -R * T * ln(K)
minusTDeltaS = DeltaG - DeltaH
```

The gas constant is `R = 8.31446261815324 J mol^-1 K^-1`, represented at double precision, and `T` is absolute temperature. The last quantity is the reported **−TΔS** contribution. Derived-quantity uncertainty follows each calculation's propagation rules; it is not generally a fresh percentile calculation over jointly evaluated refits.

### Objective function and weighting

The solver minimizes squared residuals between observed and predicted injection heats. When **Weight by injection error** is selected, measurements with larger processing-derived SDs have less influence.

The solver can use Nelder-Mead or Levenberg-Marquardt optimization, subject to the selected parameter-limit policy. A solution records the model, fitted parameters, loss, convergence information, constraints, weighting state, and uncertainty method.

## Multiple Experiments and Global Fitting

Multiple-experiment analysis constructs a global model containing the included experiments. Each member has its own experiment-specific data and solution. Supported parameter relationships can remain member-specific, use one common value, or follow a temperature-dependent relationship. **Locked** fixes an exposed value separately from those relationships.

Global model clones preserve the model options and experiment inputs needed for each repeated fit. Temperature-dependent relationships are represented in the global parameter state when the selected model exposes them.

An `AnalysisResult` captures a validity snapshot of the fit inputs. The snapshot includes data identity, concentrations and uncertainties, processing state, attributes, buffer subtraction, model options, and related fit inputs. Later changes can therefore mark a result as invalid for the current data without deleting the historical result.

### Temperature-dependent fitting

Affinity constraints distinguish **Shared Kd**, **Shared ΔG**, and **Thermodynamically linked**. The linked form combines a shared reference Gibbs energy with the selected enthalpy relationship, including heat capacity when fitted, at a fixed fit reference temperature. With absolute temperatures `T` and `Tref`:

```text
H(T) = Href + Cp*(T-Tref)
G(T) = (T/Tref)*Gref + (1-T/Tref)*Href
       + Cp*((T-Tref) - T*ln(T/Tref))
Ka(T) = exp(-G(T)/(R*T))
```

For sequential binding, the selected constraint style applies to each active step separately; it does not equate different steps. The result view exposes temperature analysis only when the contributing experiments exceed the configured minimum temperature span. See [Multiple-experiment fitting](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/07-multiple-experiments.md) for constraint choices and uncertainty limits.

## Parameter Uncertainty Estimation

Uncertainty estimation repeats model fitting on synthetic or reduced data. The best-fit value remains the original solution value; the repeated fits provide the reported spread and interval information.

### Residual bootstrapping

Residual bootstrap samples with replacement from centered primary-fit residuals. For unweighted fits, it samples raw residuals. For weighted fits, it standardizes by each injection's SD, samples centered standardized residuals, and restores the target injection's SD. It scales centered residuals by `sqrt(n/(n-p))`, where `n` is included observations and `p` is free fitted coordinates; locked coordinates are excluded from `p`. Global fits use pooled counts, independent fits use local counts, and `n` must exceed `p`.

Optional concentration uncertainty applies independent positive lognormal multipliers to the entered cell and syringe concentrations. For fractional SD `c`, `logVariance = ln(1+c^2)` and `logMean = -logVariance/2`, preserving arithmetic mean 1 and SD `c`. Zero entered SD leaves that concentration fixed. These perturbations affect bootstrap clones, not the original-data fit. **Unlock parameters** releases eligible locked parameters only for residual-bootstrap refits; leave-one-out and profile likelihood preserve primary locks.

### Leave-one-out refitting

For a single experiment, leave-one-out excludes one included injection at a time. For a global fit it excludes one complete experiment at a time. Primary concentrations, uncertain options, and locks remain fixed. Its spread measures omission sensitivity under those inputs rather than the residual-bootstrap noise model.

### Profile likelihood

Each trial fixes one fitted coordinate and reoptimizes the remaining free coordinates. Current 95% intervals use an F-calibrated objective threshold. Weighted profiles treat processing-derived SDs as relative weights and estimate the overall residual scale. A bound reached before crossing the threshold is censoring, not a confidence endpoint. Profile likelihood produces no resampling ensemble or confidence band. Saved diagnostics identify interval endpoints, failed searches, and censored sides.

### Reported uncertainty

The parameter estimate remains the fit to the original data. For `B` retained bootstrap values `theta_b` and primary estimate `theta_hat`:

```text
SD = sqrt(sum((theta_b - theta_hat)^2) / B)
95% CI = [percentile2.5(theta_b), percentile97.5(theta_b)]
```

Neither calculation replaces the estimate with the bootstrap mean or median. Nonlinear conversions, including log10 Ka to Kd, transform uncertainty to the displayed scale. Multi-parameter derived quantities such as −TΔS use propagation rules and do not necessarily retain joint refit correlations. A profile interval's displayed SD equivalent is not a sample SD.

The UI can show SD, 95% CI, both, or **Automatic**. Automatic uses interval imbalance around the displayed estimate; it does not test whether a distribution is normal. Changing display format does not rerun uncertainty estimation. Frequent failed refits can make the retained distribution selective.

### Binding assessment and parameter correlation

Binding assessment compares the binding fit with the Offset Null fit using signed `DeltaAICc = AICc(Null) - AICc(binding)`. The selected rule reports **No binding detected** at values ≤0, **Inconclusive** strictly between 0 and 15, and **Binding detected** at values ≥15. These cutoffs have no calibrated false-positive guarantee. Independent collections assess members separately; global fits use the pooled comparison. Manual overrides are retained.

Uncertainty estimation is skipped for a fit effectively assessed as No binding detected. Fit validity, optimizer success, binding assessment, and uncertainty availability remain distinct.

Parameter correlation uses Pearson correlations of fitted coordinates across complete residual-bootstrap refits. It needs at least 30 complete refits and two varying parameters. Fisher intervals describe Monte Carlo precision of the correlation, not parameter confidence intervals. Affinity coordinates are log10 Ka, and correlations alone do not establish parameter identifiability.

See [Parameter uncertainty](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/06-fitting-models.md#parameter-uncertainty) and [Results and advanced analyses](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/08-results-advanced-analysis.md) for interpretation and display rules.

## Advanced Analysis

Advanced analyses operate on compatible one-set-of-sites `AnalysisResult` objects. The result setup determines whether each view is available:

* Temperature dependence requires a sufficient temperature span.
* Salt analysis requires Salt metadata on every member and at least three eligible, sufficiently spaced ionic-strength conditions with usable affinities.
* Protonation requires usable buffer ionization enthalpy for every member and at least two distinct enthalpy values; buffer identity alone is insufficient.

Each analysis uses the stored member fits and its recorded experimental conditions. Original-data fits remain the primary estimates; uncertainty calculations do not redefine them. Advanced-analysis outputs do not replace the base fit parameters.

### Structuring: Spolar-Record method

The structuring analysis uses fitted temperature dependence of enthalpy and entropy. The current desktop workflow evaluates the method at the isoentropic point, where model-estimated binding entropy is zero. Core and saved state can retain other temperature modes. Heat-capacity change comes from the fitted temperature relationship; thermodynamically linked fits use their complete Gibbs, enthalpy, and heat-capacity relationship.

The folded-state mode selects the polar/non-polar surface ratio used by the method. The calculation samples fitted dependencies and empirical method coefficients to estimate hydration entropy, conformational entropy, and the residue-count-like `R` output.

### Ionic strength and salt dependence

Ionic strength comes from an explicit experiment attribute when present, or from salt attributes and optionally temperature-aware buffer contributions. Saved ionic-strength results retain the buffer-inclusion policy used for their calculation.

The separate ionic-strength regression is:

```text
ln(Kd(I)) = ln(Kd0) + sensitivity * sqrt(I)
```

`Kd0` is an extrapolation to zero ionic strength. The current fit is linear in square-root ionic strength; saved compatible results may carry curvature. Graph modes are **Affinity vs Salt**, **Debye-Huckel**, and **Salt Dependence**.

Salt dependence instead uses one recorded salt identity and at least three distinct positive formula-unit concentrations:

```text
ln(Kd / 1 M) = intercept + slope * ln(c_salt / 1 M)
```

A positive slope means increasing salt weakens binding. For example, slope +2 predicts fourfold larger Kd when salt doubles. Repeated entries of one salt are summed and repeated experiments remain observations. Zero-salt observations are excluded from the logarithmic fit. Positive mixtures or changing salt identities disable this component. No concentration powers, valence scaling, activity correction, or inferred ions from buffer/pH adjustment are applied. The slope alone is not an ion count.

The reported regression uses the original fitted affinities; random sampling estimates uncertainty. Input edits invalidate affected completed salt components until recalculation, independently of primary-fit validity. Older counter-ion results retain primary fits and saved ionic-strength output, but their obsolete slope is omitted; recalculation supplies the concentration-based slope.

Source and assumptions: [Salt analysis](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/08-results-advanced-analysis.md#salt).

### Protonation enthalpy

Every member needs buffer ionization enthalpy at its experimental temperature, with at least two distinct enthalpy values across the result. Missing thermochemistry is unavailable rather than zero; members are not silently dropped. The regression is:

```text
observedBindingEnthalpy = bufferIndependentEnthalpy
                         + netProtonUptake * bufferIonizationEnthalpy
```

The slope, **Net proton uptake**, is positive for uptake by the binding system and negative for release, per binding event. It can be fractional. Buffer ionization is deprotonation; protonation enthalpy has the opposite sign. The intercept, **Buffer-independent enthalpy**, is evaluated at zero buffer ionization enthalpy at the experimental pH. It still contains binding-partner protonation contributions and is not fully intrinsic binding enthalpy.

The plotted interval envelope combines slope and intercept endpoint lines without their correlation; it is not a joint confidence or prediction band. Interpretation requires comparable pH, temperature, and other conditions. See [Protonation](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/08-results-advanced-analysis.md#protonation) for assumptions and references.

## Tandem Experiment Merging

Tandem experiments contain consecutive titration segments performed on the same cell contents after syringe reloads. The merger appends the recorded data and injection sequence in time order and records the first-injection index and starting active concentrations for every segment.

### Modes and injection bookkeeping

**Simple tandem** concatenates segments without a selected reload back-mixing correction. **Fixed back-mixing** uses configured mixing fractions; three- or four-source merges can assign separate fractions per reload. **Auto back-mixing** estimates fractions and supports up to five source experiments. Sources must contain thermograms, must not already be tandem experiments, and must have no buffer subtraction.

Within each segment, concentration progression follows the injection-bookkeeping method selected when the merged experiment is created. It is separate from the reload mixing calculation. The merged experiment is a snapshot; later source edits do not update it.

### Back-mixing bookkeeping

The model tracks active-cell and dead/overflow compartments. Displaced material accumulates in the dead compartment. At a reload, optional overflow removal discards the completed segment's delivered volume, capped at the available dead volume, with proportional removal of each species. A mixing fraction `f` then gives:

```text
Vmix = f * Vdead
Cnext = (Vcell*Ccell + Vmix*Cdead) / (Vcell + Vmix)
```

This is evaluated for macromolecule and syringe ligand separately. The active-cell volume stays fixed and the remaining material is retained in the dead compartment. Calculated segment-start concentrations are saved and used in subsequent fits; this does not add heat to the measured thermogram.

Automatic **One-site** minimizes the combined one-set-of-sites RMSD. **Model-free** fits an unweighted monotonic cubic across included injections among the six nearest on either side of each reload, needing at least three included injections on each side. Reloads are solved in order. A weak selected preference favors 5% where candidates are poorly distinguished; it is not measured mixing information. Fitted fractions remain model-based estimates, especially uncertain with noise or near saturation.

See [Experiment Merger](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/UserManual/pages/10-additional-tools.md#experiment-merger) for setup and assumptions.

## Native FTXTC Persistence

`.ftxtc` is the current native project format. It is a ZIP package containing a manifest, normalized JSON metadata, typed FTXB binary matrices, and checksums. The format is versioned independently of the legacy `.ftitc` text format.

The manifest declares the format, schema version, writer version, root document, media types, uncompressed lengths, and SHA-256 hashes. Before restoring a document, the reader validates safe unique paths, package limits, declarations, lengths, hashes, the root schema, and object references.

The project graph stores experiments, normalized solutions, results, and saved analysis-report documents, referencing linked objects by stable identifiers. Reports retain frozen scientific content separately from editable narrative. Experiment metadata includes source format, concentrations and uncertainties, instruments, typed attributes, injections, tandem segments, processor settings, raw thermogram data, saved baseline, raw peak areas, and optional attached solutions. Corrected thermogram points and current buffer-subtracted peak areas are reconstructed after all references are available; loading does not rerun interpolation or peak integration.

Solutions store stable model identifiers, model options, constraints, fitted parameters, locks, convergence, reported uncertainty values, and error-estimation state. Bootstrap data are stored as explicit replicate indices plus typed matrices for parameters, locks, injection state, and inclusion flags. Evaluated curves and confidence arrays are regenerated from the versioned model and saved bootstrap state.

Results store global-solution identity, member-solution references, model and constraints, global parameters, convergence, a historical fit-input validity snapshot, Null-comparison evidence, binding assessments, and completed advanced-analysis outputs. Saved fits retain injection-bookkeeping provenance; solutions can also retain profile-likelihood diagnostics. A missing optional advanced-analysis subtype means that analysis has not completed.

Normal reads restore scientific fit state without refitting or rerunning completed advanced analyses. Binding assessments are reevaluated from saved comparison evidence under the current rule while preserving manual overrides; this does not refit or mark the project dirty. Root-level corruption is fatal. Recovery mode may omit damaged optional components, returns a detached dirty document, and requires **Save As…** to write a new valid project.

See the repository’s [FTXTC format specification](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/Documentation/Schemas/FTXTC/FTXTC_FORMAT.md) for package-layout, schema, JSON, and FTXB details.

## Validation evidence

The [scientific evidence matrix](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/master/AnalysisITC.Tests/ScientificValidation/README.md) records covered models, external references, reproduction commands, and limits. Forward-model checks compare predicted integrated heats with independent external calculations. They test the equations and bookkeeping; parameter recovery, model discrimination, solver robustness, and raw-thermogram processing are separate forms of evidence.
