# Run a stochastic simulation of an Rmod model

Computes moments and correlations of an Rmod model for a given AR(1)
process for one or several exogenous variables.

## Usage

``` r
stochsim(
  varlist,
  runs,
  use_logs = FALSE,
  use_hpfilter = FALSE,
  hpfilter_lambda = 1600,
  nworkers = min(max(1, min(20, parallel::detectCores() - 1)), runs),
  maxiter = 20L,
  maxstep = 9L,
  tol = 1e-08,
  verbose = "medium",
  envir = parent.frame()
)
```

## Arguments

- varlist:

  A list of variable shock specifications as created by `var_stoch`.

- runs:

  Number of repeated simulations. Output is reported as average over all
  runs.

- use_logs:

  Variables are logged before computing statistics and detrending
  (default = `FALSE`).

- use_hpfilter:

  Detrend variables using an HP-filter before computing statistics
  (default = `FALSE`).

- hpfilter_lambda:

  Smoothing parameter of HP-filter (default = `1600`).

- nworkers:

  Number of workers to be used for simulating different runs in parallel
  (default = one less than detected number of cores on the current
  machine but at most 20). Each worker is a separate R process that
  holds its own copy of the model data, so memory use grows roughly
  linearly with nworkers. If the memory available to the session (for
  example in a container with a RAM limit) is exceeded, the operating
  system may terminate the R session without any error message, and
  unsaved work is lost. Choose `nworkers` conservatively, and note that
  [`parallel::detectCores()`](https://rdrr.io/r/parallel/detectCores.html)
  does not reflect memory limits.

- maxiter:

  Maximum number of iterations (default = `20L`).

- maxstep:

  Number of maximal backsteps (always halving) per iteration (default =
  `9L`).

- tol:

  Tolerance level which the error (measured as `max(abs())` of the
  output of the residual function) has to fall below to achieve
  convergence (default = `1e-8`).

- verbose:

  Possible choices: `"full"`, `"medium"`, `"short"`, `"error_only"`
  (default = `"medium"`).

- envir:

  Environment where `Rmodctrl`, `Rmodfunc` and model variables and
  user-functions are defined (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html), i.e. the
  caller environment).

## Value

A list of standard deviations, autocorrelations and cross-correlations
for all endogenous and exogenous variables (averaged over all runs).

## Details

Under the hood `stochsim` calls `extendpath` `runs` times with the same
shock specification, just with different random draws. The runs can be
computed in parallel. Shock specifications are created with `var_stoch`.
There can only be one specification per exogenous variable and start
time is always period 1.

Errors, such as a near-singular Jacobian, non-finite values, or maximum
iterations reached, are automatically caught. These runs are then
excluded from the averaged results and a warning is thrown (unless
`verbose = "error_only"`). A warning is thrown (unless
`verbose = "error_only"`) if there is a significant deviation of the
endogenous variables between their last and second-to-last period ("no
proper convergence to final steady state"). This can occur if `tend` was
set too low.

## Examples

``` r
if (FALSE) { # \dontrun{

# compile and calibrate model
compileRmod("mymodel.Rmod", run = FALSE)
calib()

# create list of variable shocks
myvar = var_stoch(var = "TFP", rho = 0.9, sd = 0.07, periods = 50)

# run a stochastic simulation with 100 runs
results = stochsim(myvar, runs = 100)

} # }
```
