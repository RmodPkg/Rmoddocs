# Applies the Rmod-preprocessor to an [Rmod](https://rmodpkg.github.io/Rmoddocs/reference/Rmod-package.md) model file

Applies the Rmod-preprocessor to an
[Rmod](https://rmodpkg.github.io/Rmoddocs/reference/Rmod-package.md)
model file

## Usage

``` r
preproc(filename, envir = parent.frame())
```

## Arguments

- filename:

  Name and location of an Rmod-file. If the file name is passed without
  directory, first the working directory and then the examples directory
  of the installed Rmod package are used as fall-backs.

- envir:

  Environment to which model variables and user functions are assigned
  if model is loaded or run. (default =
  [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html), i.e. the
  calling environment)

## Value

A list with the preprocessed `model` and `calib` blocks.

## See also

See
[Rmod-preprocessor](https://rmodpkg.github.io/Rmoddocs/reference/Rmod-preprocessor.md)
for more information on how to work with the preprocessor.
