# Initializes variables with up to three dimensions with ones

Initializes variables with up to three dimensions with ones

## Usage

``` r
ones(dim1, dim2 = NULL, dim3 = NULL, row = TRUE)
```

## Arguments

- dim1:

  Size of dimension 1.

- dim2:

  Size of dimension 2 (default = `NULL`).

- dim3:

  Size of dimension 3 (default = `NULL`).

- row:

  Boolean if row or column vector (default = `TRUE`).

## Details

Note that even a one-dimensional variable (e.g. `ones(n)`) is
technically handled as matrix with either one row or one column (see
`row` argument).

## Examples

``` r

A1d_row = ones(10)
A1d_col = ones(10, row = FALSE)

A2d = ones(10, 3)

A3d = ones(10, 3, 2)
```
