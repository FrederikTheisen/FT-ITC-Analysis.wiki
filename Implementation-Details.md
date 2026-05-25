This section describes the numerical methods implemented by FT-ITC Analysis. The code shown is simplified from the application source code for readability. Interface handling, validation, cancellation, persistence and exception handling are omitted unless they are required to understand the calculation.

# Baseline Correction

Peak integration is performed on baseline-corrected differential power values:

```C#
    correctedPower = measuredPower - baselinePower;
```

The program implements spline, polynomial and segmented baseline methods. By default, points inside integration regions are excluded from baseline fitting.

## Spline Baseline

The spline baseline is constructed from representative baseline points distributed through the non-integrated parts of the thermogram.

```C#
    public class SplineInterpolator : BaselineInterpolator
    {
        public int PointsPerInjection { get; set; }
        public SplineInterpolatorAlgorithm Algorithm { get; set; }
        public SplineHandleMode HandleMode { get; set; }

        public List<SplinePoint> SplinePoints { get; private set; }

        public override async Task Interpolate(CancellationToken token, bool replace = true)
        {
            var points = SplinePoints.Count == 0 || (replace && !IsLocked)
                ? GetInitialPoints(PointsPerInjection)
                : SplinePoints;

            UpdateAutomaticSplineSlopes(points);

            var spline = CreateSpline(points);

            Baseline = Data.DataPoints
                .Select(dp => spline.Evaluate(dp.Time))
                .ToList();

            SplinePoints = points;
        }
    }
```

Automatic spline points are placed in baseline regions before the first injection and after each injection peak.

```C#
    List<SplinePoint> GetInitialPoints(int pointsPerInjection)
    {
        var points = new List<SplinePoint>();

        points.AddRange(GetInitialDelayPoints());

        foreach (var injection in Data.Injections)
        {
            var start = injection.IntegrationEndTime;
            var end = injection.Time + injection.Delay - 5;

            var intervals = DivideInterval(start, end, pointsPerInjection);

            foreach (var interval in intervals)
            {
                var time = 0.5 * (interval.Start + interval.End);
                var power = GetRepresentativePower(interval.Start, interval.End);
                var slope = DataPoint.Slope(GetInterpolatedDataPoints(interval.Start, interval.End));

                points.Add(new SplinePoint(time, power, points.Count, slope));
            }
        }

        return points;
    }
```

The representative power value can be calculated from the mean, median or a volatility-weighted mean of the baseline points.

```C#
    double GetRepresentativePower(double start, double end)
    {
        var points = GetInterpolatedDataPoints(start, end);

        switch (HandleMode)
        {
            case SplineHandleMode.Median:
                return DataPoint.Median(points);

            case SplineHandleMode.MinVolatility:
                return DataPoint.VolatilityWeightedAverage(points);

            default:
                return DataPoint.Mean(points);
        }
    }
```

The selected spline algorithm determines how the baseline is interpolated between points.

```C#
    Spline CreateSpline(List<SplinePoint> points)
    {
        var x = points.OrderBy(p => p.Time).Select(p => p.Time);
        var y = points.OrderBy(p => p.Time).Select(p => (double)p.Power);

        switch (Algorithm)
        {
            case SplineInterpolatorAlgorithm.Linear:
                return new Spline(LinearSpline.Interpolate(x, y));

            case SplineInterpolatorAlgorithm.Rigid:
                return new Spline(CubicSpline.InterpolatePchip(x, y));

            default:
                return new Spline(
                    CubicSpline.InterpolateHermite(
                        x,
                        y,
                        points.OrderBy(p => p.Time).Select(p => p.Slope)));
        }
    }
```

For the smooth spline mode, automatic slopes are estimated from a curvature-penalized guide spline. Locked and user-defined points are assigned a greater fitting weight.

```C#
    Spline CreatePenalizedSmoothingSpline(List<SplinePoint> points)
    {
        var x = points.Select(p => p.Time).ToArray();
        var y = points.Select(p => (double)p.Power).ToArray();

        var matrix = DiagonalPointWeightMatrix(points);

        matrix += SmoothSplinePenalty * SecondDifferencePenaltyMatrix(points.Count);

        var target = PointWeightVector(points) * y;

        var smoothedValues = matrix.Solve(target);

        return new Spline(
            CubicSpline.InterpolateNaturalSorted(x, smoothedValues));
    }
```

## Polynomial Baseline

The polynomial baseline fits one polynomial function to all baseline points outside the integration regions. After each fit, strong residual outliers are removed and the polynomial is refitted.

```C#
    public class PolynomialLeastSquaresInterpolator : BaselineInterpolator
    {
        public int Degree { get; set; } = 12;
        public double ZLimit { get; set; } = 2;

        double[] fit;

        public override async Task Interpolate(CancellationToken token, bool replace = true)
        {
            var x = Data.DataPoints
                .Where(dp => !IsInsideIntegrationRegion(dp.Time))
                .Select(dp => (double)dp.Time)
                .ToArray();

            var y = Data.DataPoints
                .Where(dp => !IsInsideIntegrationRegion(dp.Time))
                .Select(dp => (double)dp.Power)
                .ToArray();

            fit = MathNet.Numerics.Fit.Polynomial(x, y, Degree);

            var previousResidualSum = double.PositiveInfinity;
            var residualSum = ResidualSumOfSquares(x, y, fit);

            while (Math.Abs(previousResidualSum - residualSum) > double.Epsilon)
            {
                var residuals = Residuals(x, y, fit);
                var mean = residuals.Average();
                var sd = Math.Sqrt(residualSum / (residuals.Length - 1));

                var retained = residuals
                    .Select((residual, i) => new { residual, i })
                    .Where(p => Math.Abs(p.residual - mean) / sd < ZLimit)
                    .Select(p => p.i)
                    .ToArray();

                x = retained.Select(i => x[i]).ToArray();
                y = retained.Select(i => y[i]).ToArray();

                previousResidualSum = residualSum;

                fit = MathNet.Numerics.Fit.Polynomial(x, y, Degree);
                residualSum = ResidualSumOfSquares(x, y, fit);
            }

            Baseline = Data.DataPoints
                .Select(dp => new Energy(
                    MathNet.Numerics.Polynomial.Evaluate(dp.Time, fit)))
                .ToList();
        }
    }
```

## Segmented Baseline

The segmented baseline fits local polynomial functions in the baseline regions surrounding each injection. It is intended for thermograms where the baseline drift changes locally and should not be represented by one global polynomial.

```C#
    public class SegmentedBaselineInterpolator : BaselineInterpolator
    {
        public int Degree { get; set; } = 1;

        public List<BaselineSegment> Segments { get; private set; }

        public override async Task Interpolate(CancellationToken token, bool replace = true)
        {
            Segments = CreateSegments();

            Baseline = Data.DataPoints
                .Select(dp => new Energy(EvaluateBaseline(dp.Time)))
                .ToList();
        }
    }
```

One segment is fitted before the first integrated peak, followed by one segment after each injection.

```C#
    List<BaselineSegment> CreateSegments()
    {
        var segments = new List<BaselineSegment>();

        var firstInjection = Data.Injections.First();

        segments.Add(FitSegment(
            Data.DataPoints.First().Time,
            firstInjection.IntegrationStartTime));

        for (int i = 0; i < Data.Injections.Count; i++)
        {
            var injection = Data.Injections[i];

            var start = injection.IntegrationEndTime;

            var end = i < Data.Injections.Count - 1
                ? Data.Injections[i + 1].IntegrationStartTime
                : Data.DataPoints.Last().Time;

            segments.Add(FitSegment(start, end));
        }

        return segments;
    }
```

Each segment is fitted after centering time within its interval.

```C#
    BaselineSegment FitSegment(double start, double end)
    {
        var points = GetInterpolatedDataPoints(start, end);

        var center = 0.5 * (start + end);

        var degree = Math.Min(Degree, points.Count - 1);

        var x = points
            .Select(dp => (double)dp.Time - center)
            .ToArray();

        var y = points
            .Select(dp => (double)dp.Power)
            .ToArray();

        var coefficients =
            MathNet.Numerics.Fit.Polynomial(x, y, degree);

        return new BaselineSegment(center, coefficients);
    }

    class BaselineSegment
    {
        public double CenterTime { get; }
        public double[] Coefficients { get; }

        public double Evaluate(double time)
        {
            var x = time - CenterTime;
            var value = 0.0;

            for (int i = 0; i < Coefficients.Length; i++)
                value += Coefficients[i] * Math.Pow(x, i);

            return value;
        }
    }
```

Inside each integrated peak, the fitted segment before the peak and the segment after the peak are linearly blended.

```C#
    double EvaluateBaseline(double time)
    {
        foreach (var injection in Data.Injections)
        {
            if (time >= injection.IntegrationStartTime &&
                time <= injection.IntegrationEndTime)
            {
                var left = SegmentBeforeInjection(injection);
                var right = SegmentAfterInjection(injection);

                var weight =
                    (time - injection.IntegrationStartTime) /
                    (injection.IntegrationEndTime - injection.IntegrationStartTime);

                return (1 - weight) * left.Evaluate(time)
                     + weight * right.Evaluate(time);
            }
        }

        return SegmentContaining(time).Evaluate(time);
    }
```

# Peak Integration

## The Integration Math

Each injection is associated with an integrated peak. Peak integration is performed by summing the baseline-corrected differential power over the selected integration interval.

```C#
    public void Integrate()
    {
        var data = Experiment.BaseLineCorrectedDataPoints
            .Where(dp =>
                dp.Time > IntegrationStartTime &&
                dp.Time < IntegrationEndTime);

        var area = 0.0;
        var previousTime = IntegrationStartTime;

        foreach (var dp in data)
        {
            var dt = dp.Time - previousTime;

            area += dp.Power * dt;

            previousTime = dp.Time;
        }

        var sd = EstimateError2();

        SetPeakArea(new FloatWithError(area, sd));
    }
```

The raw integrated heat is retained before optional buffer subtraction is applied.

```C#
    public void SetPeakArea(FloatWithError area)
    {
        RawPeakArea = area;

        UpdateCorrectedPeakArea();

        HeatDirection =
            PeakArea > 3 * PeakArea.SD ? PeakHeatDirection.Endothermal :
            PeakArea < -3 * PeakArea.SD ? PeakHeatDirection.Exothermal :
            PeakHeatDirection.Unknown;

        IsIntegrated = true;
    }
```

## Automatic Integration Length

Automatic integration-length estimation uses an observed peak-decay timescale. Each peak is analyzed individually, and its estimated decay time is regularized toward the typical decay time of the full experiment.

```C#
    public static float[] EstimateEndOffsets(ExperimentData experiment, float factor)
    {
        var descriptors = experiment.Injections
            .Select(injection => AnalyzeInjection(experiment, injection))
            .ToArray();

        var globalTau = EstimateGlobalTau(experiment, descriptors);

        var endOffsets = new float[experiment.Injections.Count];

        for (int i = 0; i < experiment.Injections.Count; i++)
        {
            endOffsets[i] = EstimateEndOffset(
                experiment.Injections[i],
                descriptors[i],
                globalTau,
                experiment.TimeStep,
                factor);
        }

        return endOffsets;
    }
```

The estimated integration end is calculated from the peak apex and a multiple of the decay time.

```C#
    static float EstimateEndOffset(
        InjectionData injection,
        PeakShapeDescriptor descriptor,
        double globalTau,
        double dt,
        float factor)
    {
        var tau = descriptor.LocalTau;

        tau = RegularizeTowardsGlobalTau(
            tau,
            globalTau,
            descriptor.SignalToNoise);

        var apexOffset = descriptor.ApexOffset;

        var endOffset =
            apexOffset + NominalReturnTauMultiples * factor * tau;

        if (descriptor.ReturnOffset.HasValue)
        {
            var observedReturn = Math.Min(
                descriptor.ReturnOffset.Value,
                apexOffset + MaxReturnClampTauMultiples * tau);

            endOffset = Math.Max(endOffset, observedReturn);
        }

        return (float)endOffset;
    }
```

## Peak Integration Errors

When performing peak integration, the uncertainty of the integrated heat is estimated from the baseline-corrected differential power surrounding the peak.

```C#
    private double EstimateError2()
    {
        var baseline = Experiment.BaseLineCorrectedDataPoints
            .Where(dp =>
                dp.Time >= baseline_start_time &&
                dp.Time <= baseline_end_time &&
                !(dp.Time > baseline_exclude_start_time &&
                  dp.Time < baseline_exclude_end_time))
            .ToList();

        var median = Statistics.Median(
            baseline.Select(dp => dp.Power).ToList());

        var mad = Statistics.Median(
            baseline.Select(dp => Math.Abs(dp.Power - median)).ToList());

        var sigma0 = 1.4826 * mad;
        var cap = 6 * sigma0;

        var sumSquares = 0.0;
        var pointsBefore = 0;
        var pointsAfter = 0;

        foreach (var dp in baseline)
        {
            var power = Math.Clamp(dp.Power, -cap, cap);

            sumSquares += power * power;

            if (dp.Time <= baseline_exclude_start_time)
                pointsBefore++;
            else
                pointsAfter++;
        }

        var sigmaPower =
            Math.Sqrt(sumSquares / (baseline.Count - 1));

        var dt = Experiment.TimeStep;

        var r = Statistics.EstimateAutoCorrelation(baseline, 2 * dt);

        var integrationVariance =
            Statistics.Ar1SumVarFactor(integrationPointCount, r);

        var sigmaIntegration =
            sigmaPower * dt * Math.Sqrt(integrationVariance);

        var baselineVariance =
            Statistics.Ar1SumVarFactor(pointsBefore, r) +
            Statistics.Ar1SumVarFactor(pointsAfter, r);

        var sigmaBaseline =
            sigmaPower *
            Math.Sqrt(baselineVariance) /
            baseline.Count *
            IntegrationLength;

        return Math.Sqrt(
            sigmaIntegration * sigmaIntegration +
            sigmaBaseline * sigmaBaseline);
    }
```

The autocorrelation variance correction is calculated as:

```C#
    public static double Ar1SumVarFactor(int n, double r)
    {
        var sum = 0.0;

        for (int k = 1; k < n; k++)
            sum += (n - k) * Math.Pow(r, k);

        return n + 2 * sum;
    }
```

# Buffer Subtraction

Buffer subtraction removes integrated heats estimated from a processed reference-buffer experiment.

```C#
    correctedHeat = rawHeat - referenceHeat;
```

The reference heat can be estimated by matching injections directly or by fitting a background function to the reference experiment.

```C#
    public void UpdateCorrectedPeakArea()
    {
        var area = RawPeakArea;

        var settings = Experiment.BufferSubtractionSettings;

        if (settings?.ReferenceExperiment != null)
        {
            var model = BufferSubtractionCalculator.BuildModel(
                settings.ReferenceExperiment,
                settings);

            if (model.TryEvaluate(ID + 1, out var referenceHeat))
                area -= referenceHeat;
        }

        PeakArea = area;
    }
```

## Matched Injection Subtraction

Matched subtraction first attempts to use the corresponding included and integrated injection from the buffer experiment. If the matching injection cannot be used, neighbouring valid injections are substituted.

```C#
    static bool TryGetMatchedReferenceHeat(
        ExperimentData reference,
        double injectionNumber,
        out FloatWithError heat)
    {
        var index = (int)Math.Round(injectionNumber) - 1;

        if (IsValidReferenceInjection(reference.Injections[index]))
        {
            heat = reference.Injections[index].RawPeakArea;
            return true;
        }

        var previous = FindPreviousValidInjection(reference, index);
        var next = FindNextValidInjection(reference, index);

        if (previous != null && next != null)
        {
            heat = FWEMath.Average(
                previous.RawPeakArea,
                next.RawPeakArea);

            return true;
        }

        if (previous != null)
        {
            heat = previous.RawPeakArea;
            return true;
        }

        if (next != null)
        {
            heat = next.RawPeakArea;
            return true;
        }

        return false;
    }
```

## Linear Buffer Subtraction

The linear method fits a linear background against injection number.

```C#
    static BufferSubtractionModel BuildLinearModel(ExperimentData reference)
    {
        var points = GetValidReferencePoints(reference).ToList();

        var x = points.Select(p => p.InjectionNumber).ToArray();
        var y = points.Select(p => p.Heat.Value).ToArray();

        var fit = MathNet.Numerics.Fit.Line(x, y);

        var intercept = fit.A;
        var slope = fit.B;

        var residualSd = EstimateResidualSd(
            points,
            i => intercept + slope * i,
            parameterCount: 2);

        return new BufferSubtractionModel(
            i => new FloatWithError(
                intercept + slope * i,
                residualSd));
    }
```

## Exponential-Decay Buffer Subtraction

The exponential-decay method fits a decaying background against injection number.

```C#
    static BufferSubtractionModel BuildExponentialDecayModel(
        ExperimentData reference)
    {
        var points = GetValidReferencePoints(reference).ToList();

        var x = points.Select(p => p.InjectionNumber).ToArray();
        var y = points.Select(p => p.Heat.Value).ToArray();

        var fit = MathNet.Numerics.Fit.Curve(
            x,
            y,
            (offset, amplitude, logRate, i) =>
                offset + amplitude * Math.Exp(-Math.Exp(logRate) * i),
            offsetGuess: y.Last(),
            amplitudeGuess: y.First() - y.Last(),
            logRateGuess: Math.Log(0.1));

        var offset = fit.P0;
        var amplitude = fit.P1;
        var logRate = fit.P2;

        var residualSd = EstimateResidualSd(
            points,
            i => offset + amplitude * Math.Exp(-Math.Exp(logRate) * i),
            parameterCount: 3);

        return new BufferSubtractionModel(
            i => new FloatWithError(
                offset + amplitude * Math.Exp(-Math.Exp(logRate) * i),
                residualSd));
    }
```

The uncertainty assigned to the fitted buffer heat is based on residual spread:

```C#
    static double EstimateResidualSd(
        List<BufferSubtractionReferencePoint> points,
        Func<double, double> evaluate,
        int parameterCount)
    {
        var sum = points.Sum(point =>
        {
            var residual =
                point.Heat.Value - evaluate(point.InjectionNumber);

            return residual * residual;
        });

        return Math.Sqrt(sum / (points.Count - parameterCount));
    }
```

# Models

All binding models evaluate an expected injection heat and compare this value with the integrated experimental heat.

## Loss Function

```C#
    public double LossFunction(double[] parameters, bool errorWeighted)
    {
        Parameters.UpdateFromArray(parameters);

        var loss = 0.0;

        foreach (var injection in Data.Injections.Where(inj => inj.Include))
        {
            var residual =
                injection.PeakArea - Evaluate(injection.ID, withoffset: true);

            if (errorWeighted)
                residual /= Math.Max(injection.SD, 1);

            loss += residual * residual;
        }

        return loss;
    }
```

## Differential Heat Calculation

Several models first calculate the heat content of the cell in a given binding state and then determine the heat associated with an injection from the change in heat content.

```C#
    protected double DeltaHeatFromHeatContent(
        int injectionIndex,
        Func<double, double, double> heatContent)
    {
        var injection = Data.Injections[injectionIndex];

        var Qafter = heatContent(
            injection.ActualCellConcentration,
            injection.ActualTitrantConcentration);

        var previous = GetReferencePreStateConcentrations(injectionIndex);

        var Qbefore = heatContent(
            previous.CellConcentration,
            previous.TitrantConcentration);

        return Qafter
            + (injection.Volume / Data.CellVolume)
            * ((Qafter + Qbefore) / 2.0)
            - Qbefore;
    }
```

The fitted offset is added in proportion to the amount injected:

```C#
    predictedHeat =
        differentialHeat +
        offset * injection.InjectionMass;
```

## Thermodynamic Quantities

For models reporting an association constant `K`, the corresponding thermodynamic quantities are:

```C#
    Kd = 1.0 / K;

    DeltaG = -Energy.R * TemperatureKelvin * Math.Log(K);

    TDeltaS = DeltaG - DeltaH;
```

## Syringe Correction Mode

The standard binding models treat the fitted `N` value as a factor applied to the cell-side binding-site concentration.

```C#
    double siteConcentration =
        N * cellConcentration;

    double titrantConcentrationEffective =
        titrantConcentration;
```

In syringe correction mode, the number of binding sites is fixed and the fitted parameter scales the syringe-side titrant concentration instead.

```C#
    double siteConcentration =
        fixedNumberOfSites * cellConcentration;

    double titrantConcentrationEffective =
        syringeCorrectionFactor * titrantConcentration;
```

The binding equations then operate on these effective concentrations.

## One-Set-Of-Sites

```C#
    public class OneSetOfSites : Model
    {
        public override double Evaluate(int injectionIndex, bool withoffset = true)
        {
            var n = Parameters[ParameterType.Nvalue1];
            var H = Parameters[ParameterType.Enthalpy1];
            var K = Math.Pow(10, Parameters[ParameterType.Affinity1]);

            var dQ = DeltaHeatFromHeatContent(
                injectionIndex,
                (cell, titrant) => GetHeatContent(cell, titrant, n, H, K));

            if (withoffset)
                dQ += Parameters[ParameterType.Offset] *
                      Data.Injections[injectionIndex].InjectionMass;

            return dQ;
        }

        double GetHeatContent(
            double cellConcentration,
            double titrantConcentration,
            double n,
            double H,
            double K)
        {
            var nc = UseSyringeCorrectionMode
                ? ModelOptions[AttributeKey.NumberOfSites1].DoubleValue
                : n;

            var ns = UseSyringeCorrectionMode ? n : 1;

            var sites = nc * cellConcentration;
            var titrant = ns * titrantConcentration;

            var X = titrant / sites;
            var C = 1.0 / (K * sites);

            var bound =
                1 + X + C -
                Math.Sqrt(Math.Pow(1 + X + C, 2) - 4 * X);

            return Data.CellVolume * sites * H * bound / 2.0;
        }
    }
```

## Two-Sets-Of-Sites

```C#
    public class TwoSetsOfSites : Model
    {
        double GetHeatContent(double cellConcentration, double titrantConcentration)
        {
            var K1 = Math.Pow(10, Parameters[ParameterType.Affinity1]);
            var K2 = Math.Pow(10, Parameters[ParameterType.Affinity2]);

            var Kd1 = 1.0 / K1;
            var Kd2 = 1.0 / K2;

            var N1 = GetSiteStoichiometry1();
            var N2 = GetSiteStoichiometry2();

            var titrant =
                titrantConcentration * GetSyringeFactor();

            var p =
                Kd1 + Kd2 +
                (N1 + N2) * cellConcentration -
                titrant;

            var q =
                (Kd2 * N1 + Kd1 * N2) * cellConcentration -
                (Kd1 + Kd2) * titrant +
                Kd1 * Kd2;

            var r =
                -titrant * Kd1 * Kd2;

            var freeTitrant = FindFreeTitrant(p, q, r);

            var theta1 =
                K1 * freeTitrant / (1 + K1 * freeTitrant);

            var theta2 =
                K2 * freeTitrant / (1 + K2 * freeTitrant);

            return cellConcentration * Data.CellVolume *
                (N1 * theta1 * Parameters[ParameterType.Enthalpy1] +
                 N2 * theta2 * Parameters[ParameterType.Enthalpy2]);
        }

        double FindFreeTitrant(double p, double q, double r)
        {
            return PositiveRoot(
                x => x * x * x + p * x * x + q * x + r);
        }
    }
```

## Competitive Binding

The competitive binding model describes titration of ligand `A` into a cell containing macromolecule pre-bound to ligand `B`.

```C#
    public class CompetitiveBinding : Model
    {
        double GetHeatContentCompetitive(
            double cellConcentration,
            double titrantConcentration,
            double n,
            double HA,
            double KA)
        {
            var stoichiometry = UseSyringeCorrectionMode
                ? ModelOptions[AttributeKey.NumberOfSites1].DoubleValue
                : n;

            var titrantA = UseSyringeCorrectionMode
                ? n * titrantConcentration
                : titrantConcentration;

            var KB =
                Math.Pow(10, ModelOptions[AttributeKey.PreboundLigandAffinity]);

            var HB =
                ModelOptions[AttributeKey.PreboundLigandEnthalpy];

            var ligandB =
                ModelOptions[AttributeKey.PreboundLigandConc];

            var siteConcentration =
                stoichiometry * cellConcentration;

            var initialSiteConcentration =
                stoichiometry * Data.CellConcentration;

            var rA = titrantA / siteConcentration;
            var rB = ligandB / initialSiteConcentration;

            var cA = KA * siteConcentration;
            var cB = KB * siteConcentration;

            var a =
                1.0 / cA + 1.0 / cB + rA + rB - 1.0;

            var b =
                (rA - 1.0) / cB +
                (rB - 1.0) / cA +
                1.0 / (cA * cB);

            var c =
                -1.0 / (cA * cB);

            var freeProteinFraction =
                PhysicalRootOfCubic(a, b, c);

            var boundA =
                rA * freeProteinFraction /
                (1.0 / cA + freeProteinFraction);

            var boundB =
                rB * freeProteinFraction /
                (1.0 / cB + freeProteinFraction);

            return Data.CellVolume * siteConcentration *
                (HA * boundA + HB * boundB);
        }
    }
```

The injection heat is obtained from the common differential heat calculation:

```C#
    var dQ = DeltaHeatFromHeatContent(
        injectionIndex,
        (cell, titrant) =>
            GetHeatContentCompetitive(cell, titrant, n, HA, KA));
```

## Dissociation

The dissociation model describes dilution-induced dissociation of a preformed homodimer:

```C#
    2 M <=> D
```

with:

```C#
    Ka = [D] / [M]^2;
```

For a total monomer-equivalent concentration:

```C#
    C = [M] + 2[D];
```

the dimer concentration is calculated as:

```C#
    static double DimerFromTotal(double totalConcentration, double Ka)
    {
        var discriminant =
            1.0 + 8.0 * Ka * totalConcentration;

        var monomer =
            (-1.0 + Math.Sqrt(discriminant)) /
            (4.0 * Ka);

        return Ka * monomer * monomer;
    }
```

The change in dimer amount following an injection determines the heat:

```C#
    double GetDeltaHeat(int injectionIndex, double H, double Ka)
    {
        var injection = Data.Injections[injectionIndex];

        var concentrationBefore = injectionIndex == 0
            ? 0.0
            : Data.Injections[injectionIndex - 1].ActualTitrantConcentration;

        var concentrationAfter =
            injection.ActualTitrantConcentration;

        var dimerInSyringe =
            DimerFromTotal(Data.SyringeConcentration, Ka);

        var dimerBefore =
            DimerFromTotal(concentrationBefore, Ka);

        var dimerAfter =
            DimerFromTotal(concentrationAfter, Ka);

        var amountBefore =
            injection.Volume * dimerInSyringe +
            Data.CellVolume * dimerBefore -
            injection.Volume * dimerBefore;

        var amountAfter =
            Data.CellVolume * dimerAfter;

        return H * (amountAfter - amountBefore);
    }
```

# Multiple Experiments and Global Fitting

Global fitting combines several experiment models and applies constraints before calculating their combined residuals.

```C#
    public class GlobalModel
    {
        public List<Model> Models { get; private set; }
        public GlobalModelParameters Parameters { get; set; }

        public double[] LossFunctionResiduals(double[] parameterArray, bool errorWeighted)
        {
            Parameters.UpdateFromArray(parameterArray);

            var residuals = new List<double>();

            foreach (var model in Models)
            {
                var parameters =
                    Parameters.GetParametersForModel(this, model);

                residuals.AddRange(
                    model.LossFunctionResiduals(
                        parameters.GetFittedParameterArray(),
                        errorWeighted));
            }

            return residuals.ToArray();
        }
    }
```

## Shared Parameters

Parameters constrained to be the same for all experiments are copied from the global parameter set into each individual model.

```C#
    if (GetConstraintForParameter(parameter.Key) ==
        VariableConstraint.SameForAll)
    {
        parameter.SetGlobal(
            GlobalTable[parameter.Key].Value);
    }
```

## Temperature-Dependent Enthalpy

For enthalpy constrained by a fitted heat-capacity change:

```C#
    DeltaH(T) =
        DeltaH(referenceTemperature) +
        (T - referenceTemperature) * DeltaCp;
```

The implementation assigns the corresponding enthalpy to each individual experiment model:

```C#
    if (GetConstraintForParameter(ParameterType.Enthalpy1) ==
        VariableConstraint.TemperatureDependent)
    {
        var dT =
            model.ExperimentTemperature - ReferenceTemperature;

        var enthalpy =
            GlobalTable[ParameterType.Enthalpy1].Value +
            dT * GlobalTable[ParameterType.HeatCapacity1].Value;

        model.Parameters[ParameterType.Enthalpy1].SetGlobal(enthalpy);
    }
```

## Temperature-Dependent Affinity

For an affinity constrained by Gibbs free energy:

```C#
    K(T) =
        Math.Exp(-DeltaG / (Energy.R * T));

    logK(T) =
        Math.Log10(K(T));
```

```C#
    if (GetConstraintForParameter(ParameterType.Affinity1) ==
        VariableConstraint.TemperatureDependent)
    {
        var K =
            Math.Exp(
                -GlobalTable[ParameterType.Gibbs1].Value /
                (Energy.R * model.ExperimentTemperature));

        model.Parameters[ParameterType.Affinity1]
            .SetGlobal(Math.Log10(K));
    }
```

# Parameter Uncertainty Estimation

Best-fit parameter values are taken from the optimal solution. Uncertainty is obtained by repeatedly refitting altered forms of the data.

## Residual Resampling

For residual-based uncertainty estimation, synthetic injection heats are generated from the fitted curve and reassigned measured residuals.

```C#
    List<InjectionData> GetBootstrappedResiduals(ExperimentData clone)
    {
        var residuals = new List<(double Value, double SD)>();

        foreach (var injection in Injections.Where(inj => inj.Include))
        {
            var fitted =
                Model.EvaluateEnthalpy(injection.ID, withoffset: true);

            residuals.Add((
                injection.Enthalpy - fitted,
                injection.SD));
        }

        residuals.Shuffle();

        var syntheticData = new List<InjectionData>();
        var residualIndex = 0;

        foreach (var injection in Injections)
        {
            var fitted =
                Model.EvaluateEnthalpy(injection.ID, withoffset: true);

            var residual = injection.Include
                ? residuals[residualIndex++]
                : (0.0, 0.0);

            var fittedArea =
                fitted * injection.InjectionMass;

            var residualArea =
                residual.Value * injection.InjectionMass;

            var residualSdArea =
                residual.SD * injection.InjectionMass;

            var syntheticInjection = injection.Copy();

            syntheticInjection.SetPeakArea(
                new FloatWithError(
                    fittedArea + residualArea,
                    residualSdArea));

            syntheticData.Add(syntheticInjection);
        }

        return syntheticData;
    }
```

The synthetic model is fitted repeatedly and successful fitted parameter sets are collected.

```C#
    protected override void BoostrapResiduals()
    {
        var solutions = new List<SolutionInterface>();

        for (int i = 0; i < BootstrapIterations; i++)
        {
            var syntheticModel =
                Model.GenerateSyntheticModel();

            var solver =
                new Solver { Model = syntheticModel };

            solver.Solve();

            if (solver.Model.Solution.IsValid)
                solutions.Add(solver.Model.Solution);
        }

        Solution.SetBootstrapSolutions(solutions);
    }
```

## Leave-One-Out Refitting

For a single experiment, leave-one-out uncertainty estimation fits the model repeatedly while discarding one included injection at a time.

```C#
    protected override void LeaveOneOut()
    {
        var solutions = new List<SolutionInterface>();

        foreach (var injection in Model.Data.Injections.Where(inj => inj.Include))
        {
            Model.ModelCloneOptions.DiscardedDataPoint = injection.ID;

            var reducedModel = Model.GenerateSyntheticModel();

            var solver = new Solver { Model = reducedModel };

            solver.Solve();

            if (solver.Model.Solution.IsValid)
                solutions.Add(solver.Model.Solution);
        }

        Solution.SetBootstrapSolutions(solutions);
    }
```

For global fitting, one complete experiment is omitted in each refit.

```C#
    protected override void LeaveOneOut()
    {
        var solutions = new List<GlobalSolution>();

        for (int i = 0; i < Model.Models.Count; i++)
        {
            var reducedModel = Model.LeaveOneOut(i);

            var solver = new GlobalSolver { Model = reducedModel };

            solver.Solve();

            if (solver.Solution.IsValid)
                solutions.Add(solver.Solution);
        }

        Solution.SetBootstrapSolutions(solutions);
    }
```

## Standard Deviation and Confidence Interval

When a parameter distribution is generated from repeated refits, the best-fit value is retained as the reported central value. The uncertainty is calculated from the fitted-parameter distribution.

```C#
    public FloatWithError(IEnumerable<double> distribution, double bestFitValue)
    {
        Value = bestFitValue;

        SD = Math.Sqrt(
            distribution.Sum(value => Math.Pow(value - Value, 2)) /
            (distribution.Count() - 1));

        DistributionConfidence95 = GetConfidenceInterval(distribution.ToList());
    }
```

The 95% confidence interval is obtained from the empirical 2.5% and 97.5% percentiles of the refitted values.

```C#
    static double[] GetConfidenceInterval(List<double> distribution)
    {
        distribution.Sort();

        var lowerIndex = (int)Math.Ceiling(0.025 * distribution.Count) - 1;
        var upperIndex =  (int)Math.Floor(0.975 * distribution.Count);

        return new[]
        {
            distribution[lowerIndex],
            distribution[upperIndex]
        };
    }
```

# Advanced Analysis

Advanced analyses operate on fitted results from compatible sets of experiments.

## Structuring: Spolar-Record Method

The structuring analysis uses the fitted temperature dependence of binding enthalpy and entropy.

```C#
    public class FTSRMethod : AdvancedAnalysis
    {
        static FloatWithError ApCoeff = new(-0.5908845, 0.12);
        static FloatWithError AnpCoeff = new(1.3721067, 0.06);

        static FloatWithError RatioID = new(0.919743, 0.030589);
        static FloatWithError RatioGlob = new(0.59, 0);

        static FloatWithError GlobalZeroEntropy = new(386, 2.2);
        static FloatWithError PerResidueEntropyLoss = new(-23.96662, 0);
        static FloatWithError RototranslationalEntropy = new(-110, 12);

        LinearFitWithError EnthalpyDependence;
        LinearFitWithError EntropyDependence;
    }
```

The heat-capacity change is obtained from the slope of the temperature dependence of enthalpy. The isoentropic temperature is obtained from the x-axis intercept of the fitted entropy dependence.

```C#
    FloatWithError HeatCapacityChange => EnthalpyDependence.Slope;

    FloatWithError IsoentropicTemperature => EntropyDependence.GetXAxisIntersect();
```

The folded-state assumption defines the polar-to-nonpolar surface ratio used in the calculation.

```C#
    double GetRatio(double foldedFraction)
    {
        return RatioID * (1 - foldedFraction) +
               RatioGlob * foldedFraction;
    }
```

The hydration and conformational entropy terms are then calculated as:

```C#
    SROutput Evaluate()
    {
        var temperature = EvaluationTemperatureKelvin();

        var cp = HeatCapacityChange.Sample();
        var ap = ApCoeff.Sample();
        var anp = AnpCoeff.Sample();
        var ratio = SelectedRatio.Sample();
        var zeroEntropyTemperature = GlobalZeroEntropy.Sample();

        var coefficient =
            anp / (anp + ratio * ap);

        var hydrationEntropy =
            cp * coefficient *
            Math.Log(temperature / zeroEntropyTemperature);

        var observedEntropy =
            EntropyDependence.Evaluate(temperature - 273.15).Sample();

        var conformationalEntropy =
            observedEntropy -
            hydrationEntropy -
            RototranslationalEntropy.Sample();

        var residueCount =
            conformationalEntropy /
            PerResidueEntropyLoss.Value;

        return new SROutput(
            hydrationEntropy,
            conformationalEntropy,
            residueCount);
    }
```

Uncertainty is obtained by repeated sampling of the fitted thermodynamic dependencies and empirical parameters.

```C#
    protected override void Calculate()
    {
        var hydrationValues = new List<double>();
        var conformationalValues = new List<double>();
        var residueCounts = new List<double>();

        for (int i = 0; i < CalculationIterations; i++)
        {
            var result = Evaluate();

            hydrationValues.Add(result.HydrationEntropy);
            conformationalValues.Add(result.ConformationalEntropy);
            residueCounts.Add(result.ResidueCount);
        }

        Result = new SROutput(
            new FloatWithError(hydrationValues),
            new FloatWithError(conformationalValues),
            new FloatWithError(residueCounts));
    }
```

## Ionic Strength Dependence

Ionic strength is taken directly from experiment metadata when explicitly provided. Otherwise, contributions from salts and optionally buffer ionization are calculated.

```C#
    public static double GetIonicStrength(ExperimentData data)
    {
        if (data.HasAttribute(AttributeKey.IonicStrength))
            return data.GetAttribute(AttributeKey.IonicStrength).Value;

        var ionicStrength = 0.0;

        foreach (var salt in data.GetAttributes(AttributeKey.Salt))
        {
            ionicStrength +=
                salt.Concentration *
                salt.Type.GetProperties().IonicStrength;
        }

        if (AppSettings.IncludeBufferInIonicStrengthCalc)
        {
            foreach (var buffer in data.GetAttributes(AttributeKey.Buffer))
            {
                ionicStrength +=
                    buffer.Type.GetProperties().GetBufferIonicStrength(
                        buffer.pH,
                        buffer.Concentration,
                        data.MeasuredTemperature);
            }
        }

        return ionicStrength;
    }
```

For a buffer, acid and base populations are calculated from pH and the corrected pKa.

```C#
    double GetBufferIonicStrength(double pH, double concentration, double temperature)
    {
        var pKa = TemperatureCorrectedPka(temperature);

        pKa = CorrectPkaForIonicStrengthIteratively(
            pKa,
            pH,
            concentration,
            temperature);

        var ratio = Math.Pow(10, pH - pKa);
        var acid = concentration / (1 + ratio);
        var conjugateBase = concentration - acid;

        var chargedSpecies =
            conjugateBase * Math.Pow(baseCharge, 2) +
            acid * Math.Pow(acidCharge, 2);

        var counterIons =
            conjugateBase * Math.Abs(baseCharge) +
            acid * Math.Abs(acidCharge);

        return 0.5 * (chargedSpecies + counterIons);
    }
```

The salt-dependence fit relates dissociation constant to the square root of ionic strength.

```C#
    public class IonicStrengthDependence
    {
        public double Kd0 { get; private set; }
        public double SaltSensitivity { get; private set; }

        public static IonicStrengthDependence FitIonicStrengthDependence(
            double[] ionicStrength,
            double[] kd)
        {
            var x = ionicStrength
                .Select(value => Math.Sqrt(value))
                .ToArray();

            var y = kd
                .Select(value => Math.Log(value))
                .ToArray();

            var fit = MathNet.Numerics.Fit.Polynomial(x, y, 1);

            var lnKd0 = fit[0];
            var sensitivity = fit[1];

            return new IonicStrengthDependence(
                Math.Exp(lnKd0),
                sensitivity);
        }

        public double Evaluate(double ionicStrength)
        {
            var lnKd =
                Math.Log(Kd0) +
                SaltSensitivity * Math.Sqrt(ionicStrength);

            return Math.Exp(lnKd);
        }
    }
```

Uncertainty is estimated by repeatedly sampling the fitted dissociation constants and repeating the regression.

```C#
    void CalculateIonicStrengthDependence()
    {
        var data = Solution.Solutions
            .Select(solution => (
                BufferAttribute.GetIonicStrength(solution.Data),
                solution.ReportParameters[ParameterType.Affinity1]))
            .ToList();

        var pointEstimate =
            IonicStrengthDependence.FitIonicStrengthDependence(
                data.Select(dp => dp.Item1).ToArray(),
                data.Select(dp => dp.Item2.Value).ToArray());

        var results = new List<IonicStrengthDependence>();

        for (int i = 0; i < CalculationIterations; i++)
        {
            results.Add(
                IonicStrengthDependence.FitIonicStrengthDependence(
                    data.Select(dp => dp.Item1).ToArray(),
                    data.Select(dp => dp.Item2.Sample()).ToArray()));
        }

        Kd0 = new FloatWithError(
            results.Select(result => result.Kd0),
            pointEstimate.Kd0);

        SaltSensitivity = new FloatWithError(
            results.Select(result => result.SaltSensitivity),
            pointEstimate.SaltSensitivity);
    }
```

## Counter-Ion Release

Counter-ion release analysis relates fitted dissociation constants to ion activity.

```C#
    void CalculateIonTransfer()
    {
        var points = Solution.Solutions
            .Select(solution => (
                x: Math.Log(SaltAttribute.GetIonActivity(solution.Data)),
                y: FWEMath.Log(solution.ReportParameters[ParameterType.Affinity1])))
            .ToList();

        var pointEstimate =
            MathNet.Numerics.Fit.Line(
                points.Select(point => point.x).ToArray(),
                points.Select(point => point.y.Value).ToArray());

        var slopes = new List<double>();

        for (int i = 0; i < CalculationIterations; i++)
        {
            var fit = MathNet.Numerics.Fit.Line(
                points.Select(point => point.x).ToArray(),
                points.Select(point => point.y.Sample()).ToArray());

            slopes.Add(fit.B);
        }

        CounterIonRelease = new FloatWithError(slopes, pointEstimate.B);
    }
```

## Protonation Enthalpy

Protonation analysis compares binding enthalpies measured in buffers with different protonation enthalpies.

```C#
    public class ProtonationAnalysis : AdvancedAnalysis
    {
        public Energy BindingEnthalpy { get; private set; }
        public FloatWithError ProtonationChange { get; private set; }

        FitResult Analyze(bool sample = false)
        {
            var x = Data.Solution.Solutions
                .Select(solution =>
                    BufferAttribute.GetProtonationEnthalpy(solution.Data).Value)
                .ToArray();

            var y = Data.Solution.Solutions
                .Select(solution => sample
                    ? solution.TotalEnthalpy.Sample()
                    : solution.TotalEnthalpy.Value)
                .ToArray();

            var fit = MathNet.Numerics.Fit.Curve(
                x,
                y,
                (bindingEnthalpy, protonationChange, bufferEnthalpy) =>
                    bindingEnthalpy +
                    protonationChange * bufferEnthalpy,
                y.Average(),
                0);

            return new FitResult(fit.P0, fit.P1);
        }
    }
```

Thus, the fitted model is:

```C#
    observedBindingEnthalpy =
        intrinsicBindingEnthalpy +
        protonationChange * bufferProtonationEnthalpy;
```

Repeated sampling of fitted binding enthalpies provides uncertainty estimates.

```C#
    protected override void Calculate()
    {
        var pointEstimate = Analyze();

        var results = new List<FitResult>();

        for (int i = 0; i < CalculationIterations; i++)
            results.Add(Analyze(sample: true));

        BindingEnthalpy =
            new Energy(new FloatWithError(
                results.Select(result => result.BindingEnthalpy),
                pointEstimate.BindingEnthalpy));

        ProtonationChange =
            new FloatWithError(
                results.Select(result => result.ProtonationChange),
                pointEstimate.ProtonationChange);
    }
```

# Tandem Experiment Merging

Tandem experiments contain consecutive titration segments performed on the same cell contents after syringe reloads. Merging combines the segments and recalculates concentration progression across segment boundaries.

```C#
    public class BackMixingSettings
    {
        public bool DidRemoveOverflow { get; set; }
        public double DeadVolume { get; set; }
        public double MixingFraction { get; set; }
    }
```

## Concatenating Segments

The recorded traces and injections are appended in time order, while preserving segment boundaries.

```C#
    static (ExperimentData merged, List<TandemInjectionSegment> segments)
        ConcatCore(List<ExperimentData> experiments)
    {
        var merged = NewExperimentFrom(experiments.First());

        var dataPoints = new List<DataPoint>();
        var injections = new List<InjectionData>();
        var segments = new List<TandemInjectionSegment>();

        var nextStartTime = 0.0f;
        var injectionID = 0;

        foreach (var experiment in experiments)
        {
            var shift = nextStartTime - experiment.DataPoints.First().Time;

            foreach (var point in experiment.BaseLineCorrectedDataPoints)
                dataPoints.Add(point.Shifted(shift));

            var segmentStart = injections.Count;

            foreach (var injection in experiment.Injections)
            {
                injections.Add(
                    injection.CopyWithNewID(merged, injectionID, shift));

                injectionID++;
            }

            segments.Add(
                new TandemInjectionSegment(
                    segmentStart,
                    injections.Count - segmentStart));

            nextStartTime =
                experiment.DataPoints.Last().Time + shift + 1;
        }

        merged.DataPoints = dataPoints;
        merged.Injections = injections;

        return (merged, segments);
    }
```

## Injection Concentration Bookkeeping

The active cell and the dead or overflow compartment are represented by their volumes and by the amount of macromolecule and titrant in each compartment.

```C#
    static void ProcessInjectionsWithBackMixing(
        ExperimentData experiment,
        IList<TandemInjectionSegment> segments,
        BackMixingSettings settings)
    {
        var Vcell = experiment.CellVolume;
        var Vdead = settings.DeadVolume;

        var Cs = experiment.SyringeConcentration.Value;
        var M0 = experiment.CellConcentration.Value;

        var nM_active = M0 * Vcell;
        var nL_active = 0.0;

        var nM_dead = M0 * Vdead;
        var nL_dead = 0.0;

        foreach (var segment in segments)
        {
            experiment.AddSegment(
                new TandemExperimentSegment(
                    segment.InjectionNumStart,
                    nM_active / Vcell,
                    nL_active / Vcell));

            var injectedVolume = 0.0;

            foreach (var injection in segment.Injections(experiment))
            {
                var v = injection.Volume;

                injectedVolume += v;

                var nM_mixed = nM_active;
                var nL_mixed = nL_active + Cs * v;

                var fractionRemaining = Vcell / (Vcell + v);
                var fractionDisplaced = v / (Vcell + v);

                nM_active = nM_mixed * fractionRemaining;
                nL_active =  nL_mixed * fractionRemaining;

                nM_dead += nM_mixed * fractionDisplaced;
                nL_dead += nL_mixed * fractionDisplaced;

                Vdead += v;

                injection.ActualCellConcentration = nM_active / Vcell;
                injection.ActualTitrantConcentration = nL_active / Vcell;

                injection.Ratio =
                    injection.ActualTitrantConcentration /
                    injection.ActualCellConcentration;
            }

            if (settings.DidRemoveOverflow)
            {
                ApplyOverflowRemoval(
                    ref Vdead,
                    ref nM_dead,
                    ref nL_dead,
                    injectedVolume);
            }

            ApplyBackMixing(
                Vcell,
                settings.MixingFraction,
                ref nM_active,
                ref nL_active,
                Vdead,
                ref nM_dead,
                ref nL_dead);
        }
    }
```

## Removal of Displaced Solution

If displaced solution is removed between syringe loads, an equivalent fraction of macromolecule and titrant is removed from the dead-volume compartment.

```C#
    static void ApplyOverflowRemoval(
        ref double Vdead,
        ref double nM_dead,
        ref double nL_dead,
        double removeVolume)
    {
        var volume = Math.Min(removeVolume, Vdead);

        var fraction = volume / Vdead;

        nM_dead *= 1.0 - fraction;
        nL_dead *= 1.0 - fraction;

        Vdead -= volume;
    }
```

## Back-Mixing Between Segments

A selected fraction of the remaining dead volume is mixed with the active cell between tandem segments.

```C#
    static void ApplyBackMixing(
        double Vcell,
        double mixingFraction,
        ref double nM_active,
        ref double nL_active,
        double Vdead,
        ref double nM_dead,
        ref double nL_dead)
    {
        var Vmix = mixingFraction * Vdead;

        var CM_dead = nM_dead / Vdead;
        var CL_dead = nL_dead / Vdead;

        var CM_new = (nM_active + CM_dead * Vmix) / (Vcell + Vmix);
        var CL_new = (nL_active + CL_dead * Vmix) / (Vcell + Vmix);

        nM_active = CM_new * Vcell;
        nL_active = CL_new * Vcell;

        nM_dead = CM_dead * (Vdead - Vmix) + CM_new * Vmix;
        nL_dead = CL_dead * (Vdead - Vmix) + CL_new * Vmix;
    }
```

The calculated cell and titrant concentrations at the beginning of each segment are stored with the merged experiment and are used in subsequent fitting.