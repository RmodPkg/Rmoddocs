# Compile an Rmod model file to executable R code

This is the key function of the
[Rmod](https://rmodpkg.github.io/Rmoddocs/reference/Rmod-package.md)
package which reads an abstract model description from an Rmod model
file, creates an Rmod object, and converts this into executable R (or
C++) code.

## Usage

``` r
compileRmod(
  filename,
  run = TRUE,
  write = FALSE,
  writepath = "",
  standalone = FALSE,
  annotate,
  deriv_type,
  deriv_type_calib,
  calib_blocks,
  calib_elim_explicit,
  use_cache,
  cpp = FALSE,
  noinstall = FALSE,
  block_masked = TRUE,
  envir = parent.frame(),
  verbose = TRUE
)
```

## Arguments

- filename:

  Name and location of an Rmod file. If the file name is passed without
  directory, first the working directory and then the examples directory
  of the installed Rmod package are used as fall-backs.

- run:

  Directly run generated R code? `TRUE`, `FALSE`, or `"no_load"` to only
  return the Rmod object without loading it. (default = `TRUE`)

- write:

  Convert compiled Rmod object to R-scripts. (default = `FALSE`) If
  `TRUE` then `run = FALSE` is automatically set.

- writepath:

  Path to where the R-scripts should be generated (if `write == TRUE`).
  If empty or missing, creates a sub-directory with the Rmod name where
  the Rmod file is located. (default = `""`)

- standalone:

  Produces code that does not require the `Rmod` package for running a
  model. This is only relevant if `write == TRUE`. If `cpp == FALSE`
  this will create an additional R-script (`solver.R`). If `cpp == TRUE`
  this implies that no precompiled libraries or headers are used.
  (default = `FALSE`)

- annotate:

  Adds model-specific comments to generated code. (default = `TRUE`)

- deriv_type:

  Which differentiation tool to use: `"Deriv"` or `"AD"`. (default =
  `"Deriv"`)

- deriv_type_calib:

  Which differentiation tool to use for calibration: `"Deriv"` or
  `"AD"`. (default = `"AD"`)

- calib_blocks:

  Use partition of calibration system in sequential subsystems. (default
  = `TRUE`)

- calib_elim_explicit:

  Eliminate explicit solutions from calibration system (if possible) to
  allow for better partitioning. However, having more partitions
  typically implies more complicated algebraic terms being involved.
  (default = `FALSE`)

- use_cache:

  Cache the individual derivatives of model Jacobians computed by
  `"Deriv"`. (default = `TRUE`)

- cpp:

  Generate C++ code (if in combination with `write == TRUE` creates an
  R/C++ package). (default = `FALSE`)

- noinstall:

  If `cpp == TRUE` and `write == TRUE`, `noinstall == TRUE` will
  generate the R/C++-package but without installation. If `cpp == FALSE`
  and `write == TRUE`, `noinstall == TRUE` will prevent the recommended
  automatic restart of the R session. (default = `FALSE`)

- block_masked:

  Aborts compilation if a model object's name is already masked by a
  loaded object, such as a base function. (default = `TRUE`)

- envir:

  Environment to which model variables and user functions are assigned
  if model is loaded or run. (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html), i.e. the
  calling environment)

- verbose:

  Report compilation steps? If `FALSE` there will only be error
  messages. (default = `TRUE`)

## Value

An Rmod object (invisibly). If the model is loaded or run, model
variables and user functions are assigned to `envir`.

## Details

The `deriv_type` options allow for a trade-off between computation at
compile-time versus run-time. `"Deriv"` uses symbolic differentiation
with algebraic simplifications and intermediate terms and is a pure
R-implementation. This typically implies the longest compile-time but
the fastest run-time. `"AD"` (automatic differentiation) does not
compute any derivatives at compile-time, which results in the shortest
compile-time but the longest run-time. Automatic differentiation is
implemented via dual numbers. Running a model in `R` makes use of the
`dual` package. Running a model in C++ uses the dual number
implementation from `Eigen`.

The options `annotate`, `calib_blocks`, `deriv_type`,
`deriv_type_calib`, `use_cache`, and `block_masked` can also be set in
an Rmod file in the `option` section. Explicitly using these options as
a function argument in `compileRmod()` will have precedence.

If `cpp == TRUE`, the compiler output of the on-the-fly C++ compilation
is hidden by default (compiler messages are still shown if the
compilation fails). To always show the full compiler output, including
warnings, set the environment variable `RMOD_RCPP_SHOWOUTPUT` to any
non-empty value, e.g. via `Sys.setenv(RMOD_RCPP_SHOWOUTPUT = "TRUE")`.

## See also

[Rmod](https://rmodpkg.github.io/Rmoddocs/reference/Rmod-package.md) for
how to write an Rmod model file.

## Examples

``` r
if (FALSE) { # \dontrun{

compileRmod("~/models/mymodel.Rmod")
compileRmod("mymodel.Rmod")
} # }
```
