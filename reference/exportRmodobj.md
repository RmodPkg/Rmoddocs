# Export an Rmod object to a Dynare mod file

Export an Rmod object to the Dynare `.mod` file format.

## Usage

``` r
exportRmodobj(Rmodobj, outfile, outdir, overwrite = FALSE)
```

## Arguments

- Rmodobj:

  An Rmod object to be exported.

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

## Value

A string vector of the converted `.mod` file (invisibly).

## Details

The function converts a compiled Rmod object to a Dynare `.mod` file.
This means that Rmod pre-processing steps have already been applied at
the moment of translation. Pre-processing instructions are therefore not
translated to the Dynare `.mod` file, while they are when translating
the other way around from `.mod` to `.Rmod` using
[`importmod()`](https://rmodpkg.github.io/Rmoddocs/reference/importmod.md).

The function strips the file of existing user comments and formatting.

## Examples

``` r
# Convert an Rmod file to an Rmod object and then to a mod file
if (FALSE) { # \dontrun{
my_model = compileRmod("rbc_habit.Rmod", run = "no_load")
exportRmodobj(my_model, outfile = "path/to/output/rbc_habit.mod")
} # }
```
