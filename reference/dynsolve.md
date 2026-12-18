# Solve for the transition path of an Rmod model

Computes the transition path of a model after specifying a shock.

## Usage

``` r
dynsolve(
  starttime = 1L,
  maxiter = 20L,
  maxstep = 9L,
  tol = 1e-08,
  finalss = TRUE,
  logs = FALSE,
  verbose = "medium",
  envir = parent.frame()
)
```

## Arguments

- starttime:

  Start period when the transition should start (default = `1L`). This
  is the period when a new information set is revealed to the agents.

- maxiter:

  Maximum number of iterations (default = `20L`).

- maxstep:

  Number of maximal backsteps (always halving) per iteration (default =
  `9L`).

- tol:

  Tolerance level which the error (measured as `max(abs())` of the
  output of the residual function) has to fall below to achieve
  convergence (default = `1e-8`).

- finalss:

  Compute final steady state first (default = `TRUE`). If `TRUE` the
  arguments `maxstep`, `logs` and `verbose` are passed on to the call of
  [`ss()`](https://rmodpkg.github.io/Rmoddocs/reference/ss.md).

- logs:

  Logical indicating whether at each iteration full information should
  be stored in an `Rmodlog` environment, which is generated in the
  caller environment (default = `FALSE`).

- verbose:

  Possible choices: `"full"`, `"medium"`, `"short"`, `"error_only"`
  (default = `"medium"`).

- envir:

  Environment where `Rmodctrl`, `Rmodfunc` and model variables and
  user-functions are defined (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html), i.e. the
  caller environment).

## Value

Logical indicating whether there was a proper convergence to the final
steady state.

## Details

Errors, such as a near-singular Jacobian, non-finite values, or maximum
iterations reached, are thrown and can be caught by the user. A warning
is thrown (unless `verbose = "error_only"`) if there is a significant
deviation of the endogenous variables between their last and
second-to-last period ("no proper convergence to final steady state").
This can occur if `tend` was set too low.
