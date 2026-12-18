# Use an Rmod object

When
[`compileRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md)
generates a model from an Rmod file it stores the information in an Rmod
object (that is invisibly returned from
[`compileRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md)).
The Rmod object is simply a nested named list. Instead of letting
[`compileRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md)
directly run or write a model, this process can be split into steps:
assign the Rmod object returned from
[`compileRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md)
to a variable, and then use either `loadRmodobj()`, `runRmodobj()` or
`writeRmodobj()` on that variable.

## Usage

``` r
loadRmodobj(
  Rmodobj,
  cpp = FALSE,
  standalone = FALSE,
  envir = parent.frame(),
  verbose = TRUE
)

writeRmodobj(
  Rmodobj,
  writepath = "",
  standalone = FALSE,
  cpp = FALSE,
  noinstall = FALSE,
  verbose = TRUE
)

runRmodobj(
  Rmodobj,
  cpp = FALSE,
  standalone = FALSE,
  envir = parent.frame(),
  verbose = TRUE
)
```

## Arguments

- Rmodobj:

  An Rmod object (named nested list) as created by
  [`compileRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md).

- cpp:

  Generate C++ code (if in combination with `write == TRUE` creates an
  R/C++ package). (default = `FALSE`)

- standalone:

  Produces code that does not require the `Rmod` package for running a
  model. This is only relevant if `write == TRUE`. If `cpp == FALSE`
  this will create an additional R-script (`solver.R`). If `cpp == TRUE`
  this implies that no precompiled libraries or headers are used.
  (default = `FALSE`)

- envir:

  Environment to which model variables and user functions are assigned
  if model is loaded or run. (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html), i.e. the
  calling environment)

- verbose:

  Report compilation steps? If `FALSE` there will only be error
  messages. (default = `TRUE`)

- writepath:

  Path to where the R-scripts should be generated (if `write == TRUE`).
  If empty or missing, creates a sub-directory with the Rmod name where
  the Rmod file is located. (default = `""`)

- noinstall:

  If `cpp == TRUE` and `write == TRUE`, `noinstall == TRUE` will
  generate the R/C++-package but without installation. If `cpp == FALSE`
  and `write == TRUE`, `noinstall == TRUE` will prevent the recommended
  automatic restart of the R session. (default = `FALSE`)

## Details

It is advisable to generate the Rmod object using
[`compileRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md)
with the `run = "no_load"` argument. Note that when using
`writeRmodobj()` the option `write` is implicitly set to `TRUE`.

## Examples

``` r
if (FALSE) { # \dontrun{

mymodel = compileRmod("mymodel.Rmod", run = "no_load")
runRmodobj(mymodel)
} # }
```
