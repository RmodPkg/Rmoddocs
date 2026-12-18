# Solve for the extended path of an Rmod model

Computes the extended path of a model (Fair and Taylor, 1983). The
extended path involves solving a series of transition paths (`dynsolve`)
where new information is revealed to the model agents only one period at
a time.

## Usage

``` r
extendpath(
  shocklist,
  maxiter = 20L,
  maxstep = 9L,
  tol = 1e-08,
  verbose = "medium",
  envir = parent.frame()
)
```

## Arguments

- shocklist:

  A shock list as created by one of the `shock_xxx` functions.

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

A list with element `num_check_fails`, the number of simulations that
did not properly converge to the final steady state (invisibly).

## Details

The extended path is a way to use the perfect foresight solution
algorithm to solve a stochastic model. The solution is an approximation
to the true rational expectation solution as model agents do not form
expectations about future random shocks. They expect the expected value
of a shock with probability 1 and are surprised every period. In case of
risk-averse agents this implies a violation of Jensen's inequality. On
the other hand, this method avoids other approximation techniques such
as linearization around a steady state or discretization of the state
space.

`extendpath` calls `dynsolve` multiple times under the hood. Errors,
such as a near-singular Jacobian, non-finite values, or maximum
iterations reached, are thrown and can be caught by the user. A warning
is thrown (unless `verbose = "error_only"`) if there is a significant
deviation of the endogenous variables between their last and
second-to-last period ("no proper convergence to final steady state").
This can occur if `tend` was set too low.

`extendpath` can also be used to simulate unanticipated deterministic
shocks.

## Examples

``` r
if (FALSE) { # \dontrun{

# compile and calibrate model
compileRmod("mymodel.Rmod", run = FALSE)
calib()

# define shock for variable "TFP"
myshock = shock_stoch(var = "TFP", rho = 0.9, sd = 0.07, periods = 50)

# compute extended path
extendpath(myshock)

} # }
```
