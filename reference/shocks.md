# Define shocks for Rmod models

In principle all shocks can be defined manually. However, Rmod comes
with some routines to support defining shocks. In particular,
`extendpath` and `stochsim` require shocks to be passed in form of a
shock list.

**Note**: Make sure that `tend` is sufficiently large compared to the
period of the last shock such that the phase-out horizon is long enough
to allow for convergence to the final steady state.

## Usage

``` r
shock_add(shocklist, var, values, log_shock = FALSE, starttime = 1)

shock_unknown(
  shocklist,
  var,
  values,
  log_shock = FALSE,
  starttime = 1,
  tend = if (exists("tend", envir = parent.frame())) get("tend", parent.frame()) else 300
)

shock_imp(
  shocklist,
  var,
  rho,
  sd,
  shock,
  log_shock = FALSE,
  starttime = 1,
  duration = 200
)

shock_stoch(
  shocklist,
  var,
  rho,
  sd,
  shock,
  log_shock = FALSE,
  starttime = 1,
  periods = 100
)

var_stoch(varlist, var, rho, sd, log_shock = FALSE, periods = 100)
```

## Arguments

- shocklist:

  A list of existing shocks the current shock should be appended to
  (default = [`list()`](https://rdrr.io/r/base/list.html), i.e. an empty
  list). Used in `shock_xxx` functions.

- var:

  A string naming the exogenous model variable.

- values:

  A vector of numbers that should be added to `var` starting in time
  `starttime`.

- log_shock:

  Interpret the AR(1) process as additive in logs. (default = `FALSE`)

- starttime:

  Period when the shock starts. (default = `1`) This is not necessarily
  the period when the exogenous variable changes but when information
  about a change is revealed to the agents.

- tend:

  End of the horizon for `shock_unknown` (default = `tend` if it exists,
  otherwise `300`).

- rho:

  The autoregressive coefficient in the AR(1) shock.

- sd:

  The standard deviation \\\sigma\\ of a random innovation in the AR(1)
  shock.

- shock:

  A deterministic shock value instead of a random draw. This can also be
  used to feed in your manually drawn innovations.

- duration:

  Duration of an impulse. As an impulse in an AR(1) process fades out
  only asymptotically, the shock is cut off after `duration` (default =
  `200`).

- periods:

  Number of periods with consecutive random shocks for `stochsim`.

- varlist:

  An unevaluated list of variable shock specifications the current shock
  should be appended to (default =
  [`list()`](https://rdrr.io/r/base/list.html), i.e. an empty list).
  Used in `var_stoch`.

## Details

The `shock_xxx` functions return a shock list. If a shock list is passed
in as an argument, `shock_xxx` will append the shock and return an
updated shock list. In contrast to `shock_xxx`, `var_stoch` will not
evaluate the shock but just store (potentially several) shock
specifications in a list to be passed to `stochsim`.

An additive shock following an AR(1) process to model variable \\X\\ is
defined as follows:

\$\$ X_t = \rho X\_{t-1} + (1-\rho)\overline{X}\_t + \epsilon_t\$\$

or equivalently

\$\$ X_t = \overline{X}\_t + \lambda_t \~~\text{with}\$\$

\$\$ \lambda_t = \rho \lambda\_{t-1} + \epsilon_t\$\$

where \\\overline{X}\\ is the before-shock state of \\X\\ and
\\\epsilon_t\\ is either a number (deterministic shock) or a random draw
from \\\mathcal{N}(0, \sigma^2)\\.

For an impulse \\\epsilon_t\\ is 0 for all but the first period of the
shock. If the argument `log_shock = TRUE` is used, the shock is added in
log-terms:

\$\$ X_t = e^{\ln(\overline{X}\_t) + \lambda_t}.\$\$

## Examples

``` r
# An additive deterministic shock of 0.1 starting in tt = 10 lasting for
#   20 periods to variable X
shocklist = shock_add(var = "X", values = rep(0.1, 20), starttime = 10)

# An unforeseeable additive shock to variable X (agents have naive 'same as today' expectations)
#   starting at 0.1 in tt = 1 and linearly increasing to 0.2 for 20 periods and staying there
shocklist = shock_unknown(var = "X",
                          values = seq(from = 0.1, to = 0.2, length.out = 20))

# A stochastic impulse (random-draw from a normal distribution with mean 0
#   and standard deviation sd) in an AR(1) process
shocklist = shock_imp(var = "Y", rho = 0.95, sd = 0.1)

# A deterministic impulse in an AR(1) process
shocklist = shock_imp(var = "Y", rho = 0.95, shock = 0.7)

# A series of stochastic impulses in an AR(1) process with an additional
#   (random) impulse every period for the next 150 periods
shocklist = shock_stoch(var = "Z", rho = 0.95, sd = 0.1, periods = 150)

# An unevaluated AR(1) shock specification for variables X and Y using logs to be
#   passed to stochsim()
varlist = var_stoch(var = "X", rho = 0.95, sd = 0.1, log_shock = TRUE)
varlist = var_stoch(varlist, var = "Y", rho = 0.97, sd = 0.2, log_shock = TRUE)
```
