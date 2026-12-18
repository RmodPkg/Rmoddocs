# Apply the Rmod pre-processor to an [Rmod](https://rmodpkg.github.io/Rmoddocs/reference/Rmod-package.md) model file

Run the pre-processor on a model file and return the resulting blocks,
without compiling.

## Usage

``` r
preprocRmod(filename, envir = parent.frame())
```

## Arguments

- filename:

  Name and location of an Rmod file. If the file name is passed without
  directory, first the working directory and then the examples directory
  of the installed Rmod package are used as fall-backs.

- envir:

  Environment to which model variables and user functions are assigned
  if model is loaded or run. (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html), i.e. the
  calling environment)

## Value

A list with the pre-processed `model`, `func`, and `calib` blocks.

## See also

See the corresponding vignette
[`vignette("preproc", package = "Rmod")`](https://rmodpkg.github.io/Rmoddocs/articles/preproc.md)
for more information on how to work with the pre-processor.
