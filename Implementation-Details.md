This page describes selected implementation details for the current FT-ITC Analysis feature set. Code excerpts are simplified for readability and may omit validation, interface handling and exception management. The source code remains the authoritative reference for exact behavior.

# Baseline Processing

FT-ITC Analysis provides spline, polynomial and segmented baseline processing methods. All baseline methods operate on thermogram points outside the active integration regions, so changes to integration boundaries may also change the fitted baseline.

## Spline Baseline

The spline baseline is defined by automatically generated or manually edited handle points in baseline regions. It is intended for cases where local manual correction is required. Point density and interpolation behavior can be adjusted, and points can be locked after satisfactory processing.

## Polynomial Baseline

The polynomial baseline fits one continuous polynomial function across available baseline points. This method provides a compact smooth representation of drift but may be unsuitable when local drift behavior differs substantially across the experiment.

## Segmented Baseline

The segmented baseline fits local baseline behavior around injections rather than enforcing one global function across the full thermogram. Local linear or quadratic segments are evaluated in baseline regions and blended across integrated injection windows. This permits baseline drift to vary along the experiment while maintaining a continuous baseline under the integrated peaks.

Polynomial and segmented baselines can be converted into spline baselines when the automatically obtained result requires manual point-level editing.

# Peak Integration
In depth explanation of the code and math related to determining the peak integrals.
## The Integration Math
Each injection is associated with an integrated peak. Peak integration is performed using rectangular integration by summing the product of the time step and the baseline-adjusted differential power. The [source code](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/85ee4b50a5525bbf0dc9ca3ae7ce4bcad0272b45/AppClasses/DataClasses/InjectionData.cs#L321) is summarised here.

```c#
    public void Integrate()
    {
        var data = Experiment.BaseLineCorrectedDataPoints.Where(dp => dp.Time > IntegrationStartTime && dp.Time < IntegrationEndTime);
        var area = 0.0;
        var t = IntegrationStartTime;

        foreach (var dp in data)
        {
            var dt = dp.Time - t;
            area += dp.Power * dt;

            t = dp.Time;
        }

        var sd = EstimateError2();
        var peakarea = new FloatWithError(area, sd);

        // Set the peak area and perform buffer subtraction if relevant
        SetPeakArea(peakarea);
    }

    public void SetPeakArea(FloatWithError area)
    {
        RawPeakArea = area;
        UpdateCorrectedPeakArea();

        // Set heat direction based on the area and error
        HeatDirection =
            PeakArea > 3 * PeakArea.SD ? PeakHeatDirection.Endothermal :
            PeakArea < -3 * PeakArea.SD ? PeakHeatDirection.Exothermal :
            PeakHeatDirection.Unknown;

        IsIntegrated = true;
    }
```

## Peak Integration Errors
When performing the peak integration, an estimated error is also provided.
The associated errors are calculated using the [following code](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/85ee4b50a5525bbf0dc9ca3ae7ce4bcad0272b45/AppClasses/DataClasses/InjectionData.cs#L420). The `Statistics` methods can be found [here](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/9c08d9a8932650274f18ab676e380bb059c9ec20/AppClasses/Math/Statistics.cs).

```C#
    private double EstimateError2()
    {
        // Collect the baseline points (excluding integrated points)
        var bl = Experiment.BaseLineCorrectedDataPoints.Where(dp =>
            dp.Time >= baseline_start_time
            && dp.Time <= baseline_end_time
            && !(dp.Time > baseline_exclude_start_time && dp.Time < baseline_exclude_end_time)).ToList();

        var med = Statistics.Median(bl.Select(dp => dp.Power).ToList());
        var mad = Statistics.Median(bl.Select(dp => Math.Abs(dp.Power - med)).ToList());
        var cap = 10 * mad;

        // Calculate the RMSD
        double ss = 0;
        int n1 = 0;
        int n2 = 0;
        foreach (var dp in bl)
        {
            var p = dp.Power;

            if (Math.Abs(p) > cap) p = cap;

            ss += p * p;

            if (dp.Time <= baseline_exclude_start_time) n1++;
            else n2++;
        }

        var sigma_p = Math.Sqrt(ss / (bl.Count - 1));

        var dt = Experiment.TimeStep; // Average time between data points
        var r1 = Statistics.EstimateAutoCorrelation(bl, 2 * dt);

        var sumVarInt = Statistics.Ar1SumVarFactor(n_samples_integration, r1);
        var sigma_q = sigma_p * dt * Math.Sqrt(sumVarInt);

        var sumVar = Statistics.Ar1SumVarFactor(n1, r1) + Statistics.Ar1SumVarFactor(n2, r1);
        var sigma_q_bl = (sigma_p * Math.Sqrt(sumVar) / bl.Count) * IntegrationLength;

        return Math.Sqrt(sigma_q * sigma_q + sigma_q_bl * sigma_q_bl);
    }
```
## Buffer Subtraction
Buffer subtraction takes the integrated peak areas and subtracts integrated peak areas obtained from the reference experiment. Ideally, the injections are subtracted piecewise, however in cases where the reference experiment contains artefacts, the code attempts to provide an average of surrounding reference injections or simply a neighbouring injection. The [source code](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/85ee4b50a5525bbf0dc9ca3ae7ce4bcad0272b45/AppClasses/DataClasses/InjectionData.cs#L359) is summarised below:
```C#
    public void UpdateCorrectedPeakArea()
    {
        var area = RawPeakArea;

        var reference = Experiment.ReferenceExperiment;
        if (reference != null && TryGetReferencePeakArea(reference, out var refHeat))
        {
            var newHeat = area.Value - refHeat.Value;
            var newSd = Math.Sqrt(area.SD * area.SD + refHeat.SD * refHeat.SD);
            area = new FloatWithError(newHeat, newSd);
        }

        PeakArea = area;
    }

    bool TryGetReferencePeakArea(ExperimentData reference, out FloatWithError area)
    {
        area = default;

        // Prefer same injection if valid
        var idx = Math.Clamp(ID, 0, reference.InjectionCount - 1);
        var same = reference.Injections[idx];
        if (same.Include)
        {
            area = same.RawPeakArea;
            return true;
        }

        // Look for alternatives
        InjectionData prev = reference.Injections[idx - 1];
        InjectionData next = reference.Injections[idx + 1];

        // Prefer average over previous over next
        if (prev != null && next != null) { area = Math.Average(prev.RawPeakArea, next.RawPeakArea); return true; }
        else if (prev != null) { area = prev.RawPeakArea; return true; }
        else if (next != null) { area = next.RawPeakArea; return true; }

        return false;
    }
```

# Models
The analysis models are implemented using an inherited structure with a `Model` class that handles the loss function and various other tasks.

```C#
    public double LossFunction(double[] parameters, bool errorweighted)
    {
        ApplyParameters(parameters);

        double loss = 0;

        foreach (var inj in Data.Injections.Where(i => i.Include))
        {
            var res = Residual(inj);

            if (errorweighted) res /= Math.Max(inj.SD, 1);

            loss += res * res;
        }

        return loss;
    }

    public double Residual(InjectionData inj) => inj.PeakArea - Evaluate(inj.ID, withoffset: true);
```

In addition to the loss function, a GetDeltaHeat function is defined which takes a model specific GetHeatContent function and determines the current and previous system state. This method also implements the delta heat displaced volume correction as described by MicroCal.

```C#
    protected double DeltaHeatFromHeatContent(int injectionIndex, Func<double, double, double> heatContent)
    {
        var inj = Data.Injections[injectionIndex];

        var Qi = heatContent(inj.ActualCellConcentration, inj.ActualTitrantConcentration);

        // Get the previous state of the system (before the current injection)
        var (cmPrev, clPrev) = GetReferencePreStateConcentrations(injectionIndex);
        var Qprev = heatContent(cmPrev, clPrev);

        // Common “dQi correction”
        return Qi + (inj.Volume / Data.CellVolume) * ((Qi + Qprev) / 2.0) - Qprev;
    }
```

The code for the model specific GetHeatContent method is given below.

### Syringe Correction Mode
ITC fitting models contain two related but distinct ideas that are often conflated in practice: true binding stoichiometry and apparent stoichiometry arising from concentration error. In the traditional MicroCal-style interpretation, the fitted stoichiometry parameter 
N is associated primarily with the reagent in the cell and therefore absorbs cell-side concentration errors. Under that interpretation, fitted affinity and enthalpy remain sensitive to error in the syringe concentration.

FT-ITC Analysis also supports an alternative parameterization, referred to as *syringe correction mode*, in which the fitted correction factor is applied to the syringe-side titrant concentration instead. This does not alter the integrated heats or the dilution bookkeeping itself; it changes which concentration term is allowed to absorb the apparent stoichiometric mismatch during fitting. The distinction is useful because concentration uncertainty in the cell and concentration uncertainty in the syringe do not propagate through the fit in the same way.

The implementation of the option follows this pattern:

```C#
    bool UseSyringeCorrectionMode => ModelOptions[UseSyringeActiveFraction];

    double GetHeatContent(double cellConc, double titrantConc, double n, double H, double K)
    {
        var factor_cell = UseSyringeCorrectionMode ? ModelOptions[FixedStoichiometry] : n;
        var factor_syringe = UseSyringeCorrectionMode ? n : 1;

        var cell_site_concentration = factor_cell * cellConc;
        var effective_titrant_concentration = factor_syringe * titrantConc;
        ...

        return Q;
    }
```

## One-Set-Of-Sites

```C#
    public override double Evaluate(int injectionindex, bool withoffset = true)
    {
        double logK = Parameters[Affinity1];
        double K = Math.Pow(10.0, logK);

        var dQ = GetDeltaHeat(
                injectionindex,
                Parameters[Nvalue1],
                Parameters[Enthalpy1],
                K);

        if (withoffset) return dQ + Parameters[Offset]* Data.Injections[injectionindex].InjectionMass;
        else return dQ;
    }

    double GetDeltaHeat(int i, double n, double H, double K)
    {
        return DeltaHeatFromHeatContent(i, (cm, cl) => GetHeatContent(cm, cl, n, H, K));
    }

    double GetHeatContent(double cellConc, double titrantConc, double n, double H, double K)
    {
        double nc = UseSyringeCorrectionMode ? ModelOptions[FixedStoichiometry] : n;
        double ns = UseSyringeCorrectionMode ? n : 1;

        var ncell = nc * cellConc;
        var ntit = ns * titrantConc;
        var first = (ncell * H * Data.CellVolume) / 2.0;
        var XnM = ntit / ncell;
        var nKM = 1.0 / (K * ncell);
        var square = (1.0 + XnM + nKM);
        var root = (square * square) - 4.0 * XnM;

        return first * (1 + XnM + nKM - Math.Sqrt(root));
    }
```

## Two-Sets-Of-Sites

```C#
    double K1;
    double K2;
    double Kd1;
    double Kd2;
    double N1;
    double N2;

    double GetDeltaHeat(int i)
    {
        K1 = Math.Pow(10, Parameters[Affinity1]);
        K2 = Math.Pow(10, Parameters[Affinity2]);
        Kd1 = 1 / K1;
        Kd2 = 1 / K2;
        N1 = GetSiteStoichiometry1();
        N2 = GetSiteStoichiometry2();

        return DeltaHeatFromHeatContent(i, (cm, cl) => GetHeatContent(cm, cl));
    }

    double GetHeatContent(double cellConc, double titrantConc)
    {
        var titrant = titrantConc * GetSyringeFactor();

        var p = Kd1 + Kd2 + (N1 + N2) * cellConc - titrant;
        var q = (Kd2 * N1 + Kd1 * N2) * cellConc - (Kd1 + Kd2) * titrant + Kd1 * Kd2;
        var r = -titrant * Kd1 * Kd2;

        var x = FindFreeTitrant(p, q, r, titrant * 0.05);

        var theta1 = (K1 * x) / (K1 * x + 1);
        var theta2 = (K2 * x) / (K2 * x + 1);

        return cellConc * Data.CellVolume *
                (N1 * theta1 * Parameters[Enthalpy1] +
                N2 * theta2 * Parameters[Enthalpy2]);
    }

    double FindFreeTitrant(double p, double q, double r, double guess)
    {
        bool b = MathNet.Numerics.RootFinding.RobustNewtonRaphson.TryFindRoot(
            (x) => x * x * x + x * x * p + x * q + r,
            (x) => 3 * x * x + 2 * x * p + q,
            lowerBound: 0, upperBound: 1e-3,
            accuracy: 1e-32, maxIterations: 500, subdivision: 20,
            out double root);

        return root;
    }
```

## Competitive Binding

```C#
    public override double Evaluate(int injectionindex, bool withoffset = true)
    {
        // Extract the fitted parameters for the titrated ligand (A)
        double n = Parameters[Nvalue1];                   // number of binding sites per macromolecule
        double dH_A = Parameters[Enthalpy1];              // binding enthalpy of ligand A (J/mol)
        double K_A = Math.Pow(10, Parameters[Affinity1]); // association constant of ligand A (1/M)

        // Compute the reaction heat for this injection using the exact competitive binding model
        double dQ = GetDeltaHeatCompetitive(injectionindex, n, dH_A, K_A);

        // Add the baseline/dilution offset term if requested
        if (withoffset)
        {
            dQ += Parameters[Offset].Value * Data.Injections[injectionindex].InjectionMass;
        }

        return dQ;
    }

    double GetDeltaHeatCompetitive(int i, double n, double H_A, double K_A)
    {
        return DeltaHeatFromHeatContent(i, (cm, cl) => GetHeatContentCompetitive(cm, cl, n, H_A, K_A));
    }

    double GetHeatContentCompetitive(double cellConc, double titrantConc, double nOrFactor, double H_A, double K_A)
    {
        var stoich = UseSyringeCorrectionMode ? ModelOptions[FixedStoichiometry] : nOrFactor;
        var titrant = UseSyringeCorrectionMode ? nOrFactor * titrantConc : titrantConc;

        // Retrieve parameters for the pre‑bound ligand (B)
        double K_B = Math.Pow(10, ModelOptions[PreboundLigandAffinity]);    // association constant of ligand B
        double dH_B = ModelOptions[PreboundLigandEnthalpy];                 // binding enthalpy of ligand B (J/mol)
        double B_0 = ModelOptions[PreboundLigandConc];                      // initial concentration of ligand B (M)

        // Compute the stoichiometric ratios rA and rB.  For a multivalent protein with n
        // identical and independent binding sites, [P]_0 in the theory of Sigurskjold is
        // replaced by n·[P]_0. Consequently, rA = [A]_0 / (n·[P]_0) and rB = [B]_0 /(n·[P]_0).
        // The ratio rB remains constant during the titration because both [B]_0 and [P]_0
        // are diluted by the same factor upon each injection.
        
        // stoich·[P] is the concentration of binding sites in the cell at this injection
        double nP = stoich * cellConc;
        double rA = titrant / nP;

        // rB is based on initial concentrations in the cell: [B]_0,initial and [P]_0,initial (Data.CellConcentration)
        // Both are diluted equally during titration so the ratio stays constant
        double nP_initial = stoich * Data.CellConcentration;
        double rB = B_0 / nP_initial;

        // Compute the dimensionless parameters cA = K_A·stoich·[P]_0 and cB = K_B·stoich·[P]_0
        double cA = K_A * nP;
        double cB = K_B * nP;

        // Coefficients of the cubic equation xP^3 + a xP^2 + b xP + c = 0
        double a = (1.0 / cA) + (1.0 / cB) + rA + rB - 1.0;
        double b = (rA - 1.0) / cB + (rB - 1.0) / cA + (1.0 / (cA * cB));
        double c = -1.0 / (cA * cB);

        // Compute the discriminant parameters for the trigonometric solution of the cubic
        double d = a * a - 3.0 * b;
        
        // Compute the argument of the arccosine in the solution. 
        double numerator = -2.0 * a * a * a + 9.0 * a * b - 27.0 * c;
        double denominator = 2.0 * Math.Sqrt(d * d * d);
        double argu = numerator / denominator;

        double u = Math.Acos(argu);

        // Only one root in (0,1) is physically meaningful. The trigonometric solution
        // provides the real root corresponding to the free protein fraction xP.
        double xP = (2 * Math.Sqrt(d) * Math.Cos(u / 3.0) - a) / 3.0;   //(2.0 * Q * Math.Cos(u / 3.0) - a) / 3.0;

        // Compute mole fractions of A‑bound and B‑bound protein
        double denomA = (1.0 / cA) + xP;
        double denomB = (1.0 / cB) + xP;
        double xPA = (denomA > 0.0) ? (rA * xP) / denomA : 0.0;
        double xPB = (denomB > 0.0) ? (rB * xP) / denomB : 0.0;

        // Compute the heat content. For stoich identical sites, multiply by stoich·[P]_0 and cell volume
        double heat = Data.CellVolume * stoich * cellConc * (H_A * xPA + dH_B * xPB);

        return heat;
    }
```

## Dissociation

```C#
    public override double Evaluate(int injectionindex, bool withoffset = true)
    {
        var dH = Parameters.Table[ParameterType.Enthalpy1].Value;               // J/mol dimer
        var Ka = Math.Pow(10, Parameters.Table[ParameterType.Affinity1].Value); // 1/M
        var off = Parameters.Table[ParameterType.Offset].Value;                 // J/mol injectant

        var q = GetDeltaHeat(injectionindex, dH, Ka);

        if (withoffset) q += off * Data.Injections[injectionindex].InjectionMass;

        return q;
    }

    double GetDeltaHeat(int i, double dH, double Ka)
    {
        var inj = Data.Injections[i];

        double C_syr = Data.SyringeConcentration;
        double C_before = (i == 0) ? 0.0 : Data.Injections[i - 1].ActualTitrantConcentration;
        double C_after = Data.Injections[i].ActualTitrantConcentration;

        double C_dimer_inj = DimerFromTotal(C_syr, Ka);
        double C_dimer_cell_pre = DimerFromTotal(C_before, Ka);
        double C_dimer_cell_post = DimerFromTotal(C_after, Ka);

        double n_dimer_total_pre = inj.Volume * C_dimer_inj + Data.CellVolume * C_dimer_cell_pre - inj.Volume * C_dimer_cell_pre;
        double n_dimer_total_post = Data.CellVolume * C_dimer_cell_post;

        double q = dH * (n_dimer_total_post - n_dimer_total_pre);

        return q;
    }

    /// <summary>
    /// Given total concentration C = [M] + 2[D] and Ka = [D]/[M]^2, return [D].
    /// Solve: C = x + 2 Ka x^2  with x = [M]
    /// </summary>
    static double DimerFromTotal(double C, double Ka)
    {
        // 2 Ka x^2 + x - C = 0
        var disc = 1.0 + 8.0 * Ka * C;
        var x = (-1.0 + Math.Sqrt(disc)) / (4.0 * Ka); // positive root

        return Ka * x * x;
    }
```

## Global Fitting
Global fitting is implemented by forming individual model parameter sets and parsing them using a global parameter object that contains information on which constraints are applied. The parsing process will lock and/or set the individual model parameter based on global constraints. The global parameter set provides an interface for the optimiser to set individual model parameters during the minimisation. 

```C#
    public void UpdateFromArray(double[] parameterarray)
    {
        int index = 0;

        foreach (var parameter in GlobalTable)
        {
            if (parameter.Value.IsFitted)
            {
                parameter.Value.Update(parameterarray[index]);
                index++;
            }
        }

        foreach (var mdl_params in IndividualModelParameterList)
        {
            int take = mdl_params.FittingParameterCount;

            mdl_params.UpdateFromArray(parameterarray.Skip(index).Take(take).ToArray());

            index += take;
        }

        SetIndividualFromGlobal();
    }

    public void SetIndividualFromGlobal()
    {
        foreach (var paramset in IndividualModelParameterList)
        {
            foreach (var par in paramset.Table) //Update and lock parameters based on global parameters
            {
                switch (par.Key)
                {
                    case ParameterType.Nvalue1:
                    case ParameterType.Nvalue2:
                        if (GetConstraintForParameter(par.Key) == VariableConstraint.SameForAll) par.Value.SetGlobal(GlobalTable[par.Key].Value);
                    case ParameterType.Enthalpy1:
                    case ParameterType.Enthalpy2:
                        if (GetConstraintForParameter(par.Key) == VariableConstraint.TemperatureDependent)
                        {
                            var refT = ReferenceTemperature;
                            var mdlT = paramset.ExperimentTemperature;
                            var dT = mdlT - refT;
                            var dH = par.Key switch
                            {
                                ParameterType.Enthalpy1 => GlobalTable[ParameterType.Enthalpy1].Value + dT * GlobalTable[ParameterType.HeatCapacity1].Value,
                                ParameterType.Enthalpy2 => GlobalTable[ParameterType.Enthalpy2].Value + dT * GlobalTable[ParameterType.HeatCapacity2].Value,
                            };
                            par.Value.SetGlobal(dH);
                        }
                        else if (GetConstraintForParameter(par.Key) == VariableConstraint.SameForAll) par.Value.SetGlobal(GlobalTable[par.Key].Value);
                        else if (GlobalTable.ContainsKey(par.Key) && !double.IsNaN(GlobalTable[par.Key].Value)) par.Value.Update(GlobalTable[par.Key].Value, GlobalTable[par.Key].IsLocked);
                    case ParameterType.Affinity1:
                    case ParameterType.Affinity2:
                        if (GetConstraintForParameter(par.Key) == VariableConstraint.TemperatureDependent)
                        {
                            var _par = par.Key switch
                            {
                                ParameterType.Affinity1 => ParameterType.Gibbs1,
                                ParameterType.Affinity2 => ParameterType.Gibbs2
                            };

                            // Convert Gibbs free energy to a base‑10 logarithm of the association constant.
                            double K_linear = Math.Exp(-GlobalTable[_par].Value / (Energy.R * paramset.ExperimentTemperature));
                            double log10K = Math.Log10(K_linear);
                            par.Value.SetGlobal(log10K);
                        }
                    case ParameterType.IsomerizationEquilibriumConstant:
                        if (GetConstraintForParameter(par.Key) == VariableConstraint.SameForAll) par.Value.SetGlobal(GlobalTable[par.Key].Value);

                }
            }
        }
    }
```

# Advanced Analysis
## Structuring (Spolar-Record method)
## Ionic Strength Dependence
## Protonation Enthalpy

# Tandem Experiment Merging
A possible ITC workflow involves performing tandem experiments in which the syringe is reloaded and the experiment is restarted using the mixed cell content. This workflow produces standard ITC data files that cannot be meaningfully analysed without merging the data. MicroCal provides a tool that will perform the merging by simply stitching the raw data traces together and continue the injection dilution bookkeeping with the following titrations. This workflow assumes that mixing between the dead volume of the syringe stem and the reaction cell is limited and does not affect concentrations materially. FT-ITC Analysis implements both the MicroCal merging protocol and a back-mixing accounting approach in which there is mixing between the reaction cell and the dead volume.

```c#
    static (ExperimentData result, List<SegmentInfo> segments) ConcatCore(List<ExperimentData> experiments)
    {
        var first = experiments[0];

        // Create experiment data from first experiment. Date is set to now.
        var merged = new ExperimentData();
        var datapoints = new List<DataPoint>();
        var injections = new List<InjectionData>();
        var segments = new List<SegmentInfo>();

        float nextStartTime = 0f;
        int injId = 0;

        foreach (var exp in experiments)
        {
            var segFirstTime = exp.DataPoints.First().Time;
            var segLastTime = exp.DataPoints.Last().Time;
            var shift = nextStartTime - segFirstTime;

            foreach (var dp in exp.BaseLineCorrectedDataPoints)
            {
                datapoints.Add(dp.Shifted(shift));
            }

            int segStart = injections.Count;

            foreach (var inj in exp.Injections)
            {
                injections.Add(CopyInjectionWithNewIdAndShift(merged, inj, injId, shift));
                injId++;
            }

            segments.Add(new SegmentInfo(exp.FileName, segStart, injections.Count - segStart));

            nextStartTime = (segLastTime + shift) + 1f;
        }

        merged.DataPoints = datapoints;
        merged.Injections = injections;

        return (merged, segments);
    }

    static void ProcessInjections_BackMixingOverflowModel(ExperimentData experiment, List<SegmentInfo> segments, BackMixingSettings settings)
    {
        // Clamp settings
        double Vdead = settings.DeadVolume;
        double mixFrac = Math.Clamp(settings.MixingFraction, 0.0, 1.0);
        double Vcell = experiment.CellVolume;
        double Cs = experiment.SyringeConcentration;
        double M0 = experiment.CellConcentration; // initial macromolecule concentration in active cell

        // State variables (amounts in mol)
        double nM_active = M0 * Vcell;
        double nL_active = 0.0;

        double nM_dead = M0 * Vdead;
        double nL_dead = 0.0;

        for (int s = 0; s < segments.Count; s++)
        {
            var seg = segments[s];
            var V_inj_total = 0.0;

            experiment.AddSegment(new TandemExperimentSegment(seg.InjectionNumStart, nM_active / Vcell, nL_active / Vcell));

            // Segment injections
            for (int i = seg.InjectionNumStart; i < seg.InjectionNumStart + seg.InjectionCount; i++)
            {
                var inj = experiment.Injections[i];
                var v_inj = inj.Volume;
                V_inj_total += v_inj;

                // Instant overflow recursion:
                // 1) mix injected volume with active contents
                // 2) displace v of the well-mixed (V0+v) back to keep active at V0
                var Vtot = Vcell + v_inj;
                var nM_mix = nM_active;
                var nL_mix = nL_active + (Cs * v_inj);

                var fracRemain = Vcell / Vtot;
                var fracDisp = v_inj / Vtot;

                // Update active
                nM_active = nM_mix * fracRemain;
                nL_active = nL_mix * fracRemain;

                // Update dead (accumulates displaced liquid)
                nM_dead += nM_mix * fracDisp;
                nL_dead += nL_mix * fracDisp;
                Vdead += v_inj;

                // Derived concentrations for this injection
                inj.ActualCellConcentration = nM_active / Vcell;
                inj.ActualTitrantConcentration = nL_active / Vcell;
                inj.Ratio = inj.ActualTitrantConcentration / inj.ActualCellConcentration;
            }

            // Between segments: removal + back-mixing (skip after last segment)
            if (s < segments.Count - 1)
            {
                if (settings.DidRemoveOverflow) ApplyOverflowRemoval(ref Vdead, ref nM_dead, ref nL_dead, V_inj_total);

                if (mixFrac > 0) ApplyBackMixing(Vcell, mixFrac, ref nM_active, ref nL_active, Vdead, ref nM_dead, ref nL_dead);
            }
        }
    }

    static void ApplyOverflowRemoval(ref double Vdead, ref double nM_dead, ref double nL_dead, double removeV)
    {
        var v = Math.Min(removeV, Vdead);
        var frac = v / Vdead;

        // Assume dead/overflow compartment is well mixed; remove proportionate masses
        nM_dead *= (1.0 - frac);
        nL_dead *= (1.0 - frac);
        Vdead -= v;
    }
```

## MicroCal Protocol
The MicroCal protocol assumes no mixing and effectively just appends data and injections and redos the dilution math.

```c#
    public static ExperimentData ConcatTandem(List<ExperimentData> experiments, string fileName = null)
    {
        var (merged, segments) = ConcatCore(experiments);

        // Compute injection concentrations/ratios via back-mixing model
        ProcessInjections_BackMixingOverflowModel(merged, segments, BackMixingSettings.MicroCalDefault());

        // Keep the usual post-read processing (baseline, peak direction, etc.)
        RawDataReader.ProcessExperiment(merged);

        return merged;
    }
```

## Back-mixing Protocol
The back-mixing protocol exposes an additional options such as dead volume and a mixing fraction. A default back-mixing faction of 20% is currently used.

```c#
    public static ExperimentData ConcatTandemWithBackMixing(List<ExperimentData> experiments, BackMixingSettings settings)
    {
        var (merged, segments) = ConcatCore(experiments);

        // Compute injection concentrations/ratios via back-mixing model
        ProcessInjections_BackMixingOverflowModel(merged, segments, settings);

        // Keep the usual post-read processing (baseline, peak direction, etc.)
        RawDataReader.ProcessExperiment(merged);

        return merged;
    }

    static void ApplyBackMixing(double V0, double mixFrac, ref double nM_active, ref double nL_active, double Vdead, ref double nM_dead, ref double nL_dead)
    {
        var Vmix = mixFrac * Vdead;

        // Current dead concentrations
        var CdeadM = nM_dead / Vdead;
        var CdeadL = nL_dead / Vdead;

        // Compute mixed concentration in combined volume (V0 + Vmix)
        var Vcomb = V0 + Vmix;

        var CnewM = (nM_active + CdeadM * Vmix) / Vcomb;
        var CnewL = (nL_active + CdeadL * Vmix) / Vcomb;

        // Set new active amounts (active volume stays V0)
        nM_active = CnewM * V0;
        nL_active = CnewL * V0;

        // Update dead amounts to conserve total mass:
        nM_dead = CdeadM * (Vdead - Vmix) + (CnewM * Vmix);
        nL_dead = CdeadL * (Vdead - Vmix) + (CnewL * Vmix);
    }
```