# Initialize an array of arbitrary dimension with zeros

Create a zero-filled array with the given dimensions.

## Usage

``` r
zeros(...)
```

## Arguments

- ...:

  Length of every dimension separated by commas.

## Details

Note that even a one-dimensional variable (e.g. `zeros(n)`) is
technically handled as a matrix with one row.

## Examples

``` r

A1d_row = zeros(10)

A2d = zeros(10, 3)

A3d = zeros(10, 3, 2)
```
