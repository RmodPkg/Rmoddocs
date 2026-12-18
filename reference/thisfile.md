# Get the current script name

Get the current script name as a string if run from the terminal using
`Rscript`.

## Usage

``` r
thisfile()
```

## Value

A string containing the current script name (or a zero-length character
vector, `character(0)`, if run interactively).

## Details

This allows running an `Rmod` file directly from the terminal instead of
interactively. For this to work, two steps are required.

Add the following code to the top of your `Rmod` file:

     #! /usr/bin/env Rscript
     Rmod::compileRmod(Rmod::thisfile()); quit("no")

Note the `quit` as otherwise `Rscript` would try to interpret the rest
of the `Rmod` file. Next, mark the corresponding `Rmod` file as
executable.

     > chmod +x mymodel.Rmod

Now the model file can be run from a terminal with bash support:

     > ./mymodel.Rmod
