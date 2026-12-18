# Convert multiple Dynare mod files to Rmod files

Convert all Dynare `.mod` files in a directory to `.Rmod` files. Wraps
[`importmod()`](https://rmodpkg.github.io/Rmoddocs/reference/importmod.md)
to process every `.mod` file in the directory.

## Usage

``` r
mod2Rmod(
  indir,
  outdir,
  overwrite = FALSE,
  recursive = FALSE,
  annotate = FALSE,
  macros = c("expand", "Rmod"),
  verbose = TRUE
)
```

## Arguments

- indir:

  Directory containing `.mod` files to be converted.

- outdir:

  Directory where converted `.Rmod` files will be saved. If missing or
  `NULL`, uses the same directory as `indir`.

- overwrite:

  Overwrites an already existing `.Rmod` file. (default = `FALSE`)

- recursive:

  If `TRUE` also looks at sub-directories for `.mod` files. Uses the
  same sub-directory structure for outputs as well. (default = `FALSE`)

- annotate:

  If `TRUE` adds a comment with additional information parsed from the
  `.mod` file above each model equation and an empty line below.
  (default = `FALSE`)

- macros:

  How to treat Dynare macro directives (`@#define`, `@#for`, `@#if`,
  `@#include`, `@{...}`). `"expand"` evaluates all macros during import,
  i.e. the resulting `.Rmod` file is free of loops (default). `"Rmod"`
  (experimental) additionally tries to keep loops over complete model
  equations as Rmod `@FOR` loops. Loops that cannot be translated safely
  (e.g. sums spanning several lines, or loops whose equations are not
  symmetric across iterations) are expanded.

- verbose:

  If `FALSE` only reports errors but no successes. (default = `TRUE`)

## Value

Invisibly returns a list of successfully converted file paths.

## Examples

``` r
# Convert all mod files in current directory to Rmod files
if (FALSE) { # \dontrun{
mod2Rmod("path/to/mod/files", "path/to/output")
} # }
```
