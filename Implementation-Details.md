This section contains the code used to perform the specific task. The code shown will be simplified for readability and to remove exception handling. The page is currently up to date with FT-ITC Analysis version 1.7.

# Peak Integration
In depth explanation of the code and math related to determining the peak integrals.
## The Integration Math
Each injection is associated with an integrated peak. Peak integration is performed using rectangular integration by summing the product of the time step and the baseline-adjusted differential power.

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

## Peak Integration Errors
When performing the peak integration, an estimated error is also provided.
The associated errors are calculated using the following code. The `Statistics` methods can be found [here](https://github.com/FrederikTheisen/FT-ITC-Analysis/blob/9c08d9a8932650274f18ab676e380bb059c9ec20/AppClasses/Math/Statistics.cs).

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
## Buffer Subtraction

# Models
The analysis models are implemented using an inherited structure with a `Model` class that handles the loss function and various other tasks.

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

In addition to the loss function, a GetDeltaHeat function is defined which takes a model specific GetHeatContent function and determines the current and previous system state. This method also implements the delta heat displaced volume correction as described by MicroCal.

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

The code for the model specific GetHeatContent method is given below.

### Syringe Correction Mode
ITC fitting models contain two related but distinct ideas that are often conflated in practice: true binding stoichiometry and apparent stoichiometry arising from concentration error. In the traditional MicroCal-style interpretation, the fitted stoichiometry parameter 
N is associated primarily with the reagent in the cell and therefore absorbs cell-side concentration errors. Under that interpretation, fitted affinity and enthalpy remain sensitive to error in the syringe concentration.

FT-ITC Analysis also supports an alternative parameterization, referred to as *syringe correction mode*, in which the fitted correction factor is applied to the syringe-side titrant concentration instead. This does not alter the integrated heats or the dilution bookkeeping itself; it changes which concentration term is allowed to absorb the apparent stoichiometric mismatch during fitting. The distinction is useful because concentration uncertainty in the cell and concentration uncertainty in the syringe do not propagate through the fit in the same way.

The implementation of the option follows this pattern:

    double GetHeatContent(double cellConc, double titrantConc, double n, double H, double K)
    {
        var factor_cell = UseSyringeCorrectionMode ? ModelOptions[FixedStoichiometry] : n;
        var factor_syringe = UseSyringeCorrectionMode ? n : 1;

        var cell_site_concentration = factor_cell * cellConc;
        var effective_titrant_concentration = factor_syringe * titrantConc;
        ...

        return dQ;
    }

## One-Set-Of-Sites
## Two-Sets-Of-Sites
## Competitive Binding
## Dissociation
## Global Fitting

# Advanced Analysis
## Structuring (Spolar-Record method)
## Ionic Strength Dependence
## Protonation Enthalpy

# Experiment Merging
## MicroCal Protocol
## Back-mixing Protocol