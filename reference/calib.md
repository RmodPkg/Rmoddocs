# Find the calibration of an Rmod model

Solves the system of non-linear equations characterizing the calibration
for a given residual-Jacobian function (or partitioned block functions
`Rmodfunc$calib_func1`, ...) and starting guesses.

## Usage

``` r
calib(
  f,
  x0,
  constraints,
  maxiter = 200L,
  maxstep = 9L,
  tol = 1e-08,
  logs = FALSE,
  fill_after = TRUE,
  print_vals = TRUE,
  print_info = TRUE,
  verbose = "short",
  envir = parent.frame()
)
```

## Arguments

- f:

  The residual-Jacobian function of the calibration system (default =
  `Rmodfunc$calib_func` in `envir`).

- x0:

  A vector of starting guesses (default = `Rmodctrl$guess$x0calib`).

- constraints:

  A data frame with optional occasionally binding constraints (default =
  `Rmodctrl$bounds$calib` if exists else `NULL`).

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

- fill_after:

  Logical indicating whether all time dependent variables and parameters
  should be set to the calibration values (default = `TRUE`).

- print_vals:

  Prints calibration values of variables (default = `TRUE`).

- print_info:

  Prints info about the model dynamics (default = `TRUE`).

- verbose:

  Possible choices: `"full"`, `"medium"`, `"short"` or `"error_only"`
  (default = `"short"`).

- envir:

  Environment where `Rmodctrl`, `Rmodfunc` and model variables and
  user-functions are defined (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html), i.e. the
  caller environment).

## Value

A list of the endogenous variables including which are non-predetermined
and which are forward-looking, as well as the eigenvalues of the system
(invisibly).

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
