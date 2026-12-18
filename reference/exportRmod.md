# Convert an Rmod file to a Dynare mod file

Convert a single `.Rmod` file to a Dynare `.mod` file. Wraps
[`exportRmodobj()`](https://rmodpkg.github.io/Rmoddocs/reference/exportRmodobj.md)
to process a single `.Rmod` file.

## Usage

``` r
exportRmod(
  infile,
  outfile,
  outdir,
  overwrite = FALSE,
  verbose = FALSE,
  envir = parent.frame()
)
```

## Arguments

- infile:

  Name and location of `.Rmod` file to be converted.

- outfile:

  Name and location of resulting `.mod` file written to disk. Uses the
  same name as original `.Rmod` file with `mod` file extension if
  missing. Skips writing to file if set to `NULL`.

- outdir:

  Uses the same name as original `.Rmod` file with `mod` file extension
  and writes to given `outdir` directory. If this argument is used, it
  invalidates whatever was passed via `outfile`. (default = missing)

- overwrite:

  Overwrites an already existing `.mod` file. (default = `FALSE`)

- verbose:

  If `FALSE` only reports errors but no successes. (default = `FALSE`)

- envir:

  Environment where the `.Rmod` file is compiled before exporting.
  (default = [`parent.frame()`](https://rdrr.io/r/base/sys.parent.html),
  i.e. the calling environment)

## Value

Invisibly returns the converted `.mod` file content as a string vector.

## Examples

``` r
# Convert an Rmod file to a mod file
if (FALSE) { # \dontrun{
exportRmod("rbc_habit.Rmod", outdir = "path/to/output")
exportRmod("rbc_habit.Rmod", outfile = "path/to/output/rbc_habit.mod")
} # }
```
