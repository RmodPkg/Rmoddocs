# Remove the Hodrick-Prescott trend

Applies the Hodrick-Prescott (HP) filter to a given time series.

## Usage

``` r
hpfilter0(y, lambda = 1600)
```

## Arguments

- y:

  A time series.

- lambda:

  Smoothing parameter (default = `1600`).

## Value

A time-series with the smoothed trend removed.

## Details

The procedure returns the smoothed values \\s\\ for the given series
\\y\\ that solve the following problem

\$\$
\min\_{\\s_t\\}\left\\(1/T)\sum\_{t=1}^T(y_t-s_t)^2+(\lambda/T)\sum\_{t=2}^{T-1}\left\[(s\_{t+1}-s_t)-(s_t-s\_{t-1})\right\]^2\right\\
\$\$

where \\\lambda\\ is the smoothing parameter and \\T\\ is the number of
observations.
