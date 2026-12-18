# The Generalized Beta Distribution

Density and cumulative probability functions for the generalized Beta
distribution. Similar to
[`stats::pbeta()`](https://rdrr.io/r/stats/Beta.html) and
[`stats::dbeta()`](https://rdrr.io/r/stats/Beta.html) but with arbitrary
bounds instead of fixed `[0, 1]`.

## Usage

``` r
dgenbeta(x, shape1, shape2, min = 0, max = 1)
pgenbeta(q, shape1, shape2, min = 0, max = 1)
```

## Arguments

- x, q:

  Vector of quantiles.

- shape1:

  First shape parameter.

- shape2:

  Second shape parameter.

- min:

  Lower bound. (default = `0`)

- max:

  Upper bound. (default = `1`)

## Value

`dgenbeta` returns the density, `pgenbeta` returns the cumulative
probability.
