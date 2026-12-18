# Find the steady state of an Rmod model

Solves the system of non-linear equations characterizing the steady
state for a given residual-Jacobian function and starting guesses.

## Usage

``` r
ss(
  tt,
  f,
  x0vars,
  constraints,
  maxiter = 200L,
  maxstep = 9L,
  tol = 1e-08,
  logs = FALSE,
  verbose = "medium",
  envir = parent.frame()
)
```

## Arguments

- tt:

  Time period for which the steady state is computed. `tt = 1` is the
  initial steady state. `tt = tend` is the final steady state.

- f:

  The residual-Jacobian function of the steady state system (default =
  `Rmodfunc$ss_func` in `envir`).

- x0vars:

  A vector of either numerical starting guesses or the names of the
  corresponding calibration variables (default = `Rmodctrl$guess$x0ss`
  in `envir`).

- constraints:

  A data frame with optional occasionally binding constraints (default =
  `Rmodctrl$bounds$ss` if exists else `NULL`).

- maxiter:

  Maximum number of Newton step iterations (default = `200L`).

- maxstep:

  If a Newton step does not lead to an improvement the step is halved.
  `maxstep` is the maximum number of times a step is halved this way
  before proceeding to the next step (default = `9L`).

- tol:

  Tolerance level which the error (measured as `max(abs())` of the
  output of the residual function) has to fall below to achieve
  convergence (default = `1e-8`).

- logs:

  Logical indicating whether at each iteration full information should
  be stored in an `Rmodlog` environment, which is generated in the
  caller environment (default = `FALSE`).

- verbose:

  Possible choices: `"full"`, `"medium"`, `"short"` or `"error_only"`
  (default = `"medium"`).

- envir:

  Environment where `Rmodctrl`, `Rmodfunc` and model variables and
  user-functions are defined (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html), i.e. the
  caller environment).

## Details

The `constraints` data frame should contain the constraints as rows. The
columns are (in this order):

- `var`: string of the variable name,

- `slack.eq`: integer number of the corresponding slack equation,

- `min`: minimum value (double),

- `max`: maximum value (double).

`-Inf` and `Inf` are valid boundary values.

Errors, such as a near-singular Jacobian, non-finite values, or maximum
iterations reached, are thrown and can be caught by the user.
