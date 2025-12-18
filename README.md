# Bound-Smoother
This repository contains source code and example code for computing smoothed process causal bounds. 

In the event that one has estimated causal bounds in a discrete set of locations, it may be of interest to smooth these evaluations into a bound process.

If the bounds are evaluated in time points, the bound process will be a process in time. It could however also be a process along another covariate.

In any case, the smoothing obtains a unified and everywhere-evaluable functional object, which can be used to discern possible heterogeneity across the domain.

A strength of the smoothing procedure is also that it extends the local measurements of each subject into a cohort-process that spans the whole of the cohort span of domain values.

Added to this, under regularity conditions, the smoothing procedure is a way for subjects to share information when combining into the final smooth bound process.
