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