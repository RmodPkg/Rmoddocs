# Unpack a list into individual variables

Assign each element of a list to a variable of the same name in the
specified environment.

## Usage

``` r
unpacks(inputlist, writeList = "Rmoddata", envir = parent.frame())
```

## Arguments

- inputlist:

  A list object with named elements.

- writeList:

  Name of the list object itself that is also written to `envir`. Use
  `writeList = NULL` to skip writing.

- envir:

  Environment where to assign the variables (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html)).
