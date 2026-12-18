# Take the partial derivative of a function using `Deriv::Deriv()`

Compute the partial derivative of a function with respect to one
variable.

## Usage

``` r
partial(f, var, envir = parent.frame())
```

## Arguments

- f:

  A valid `R` function with an implicit return.

- var:

  The variable with respect to which the derivative of `f` is taken.
  `var` can either be the variable or a string of the variable name.

- envir:

  The environment where `.use_interm_terms` is defined (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html), i.e. the
  caller environment).

## Value

An `R` function

## Details

This is a wrapper function for
[`Deriv::Deriv()`](https://rdrr.io/pkg/Deriv/man/Deriv.html) that
globally controls the use of intermediate terms (`cache.exp`).

## Examples

``` r

f = function(x, y) x^2 + y^3
partial(f, x)
#> function (x, y) 
#> 2 * x
#> <environment: 0x55c99bfff310>

g = function(x) if (a > 0) x^2 else x^3
partial(g, "x")
#> function (x) 
#> if (a > 0) 2 * x else 3 * x^2
#> <environment: 0x55c99bfff310>
```
