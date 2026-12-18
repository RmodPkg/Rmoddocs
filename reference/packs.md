# Pack individual variables into a list

Assign individual variables to a list based on a character vector
containing the variable names.

## Usage

``` r
packs(namelist, envir = parent.frame())
```

## Arguments

- namelist:

  A character vector containing the variable names.

- envir:

  Environment where to look for the variables (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html)).
