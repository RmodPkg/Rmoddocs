# Convert multiple Rmod files to Dynare mod files

Convert all `.Rmod` files in a directory to Dynare `.mod` files. Wraps
[`exportRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/exportRmod.md)
to process every `.Rmod` file in the directory.

## Usage

``` r
Rmod2mod(
  indir,
  outdir,
  overwrite = FALSE,
  recursive = FALSE,
  verbose = TRUE,
  envir = parent.frame()
)
```

## Arguments

- indir:

  Directory containing `.Rmod` files to be converted.

- outdir:

  Directory where converted `.mod` files will be saved. If missing or
  `NULL`, uses the same directory as `indir`.

- overwrite:

  Overwrites an already existing `.mod` file. (default = `FALSE`)

- recursive:

  If `TRUE` also looks at sub-directories for `.Rmod` files. Uses the
  same sub-directory structure for outputs as well. (default = `FALSE`)

- verbose:

  If `FALSE` only reports errors but no successes. (default = `TRUE`)

- envir:

  Environment where the `.Rmod` file is compiled before exporting.
  (default = [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html),
  i.e. the calling environment)

## Value

Invisibly returns a list of successfully converted file paths.

## Examples

``` r
# Convert all Rmod files in a directory to mod files
if (FALSE) { # \dontrun{
Rmod2mod("path/to/Rmod/files", "path/to/output")
} # }
```
