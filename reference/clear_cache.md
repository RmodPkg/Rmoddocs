# Clear the Rmod cache

Delete the Rmod derivative cache directory or only outdated cache files
from previous Rmod versions.

## Usage

``` r
clear_cache(old_only = FALSE)
```

## Arguments

- old_only:

  Only remove outdated cache files from previous Rmod versions, keeping
  the cache file of the current version? (default = `FALSE`)

## Details

Computing the symbolic Jacobian of a model at compile time can be time
consuming. To improve compilation speed `Rmod` therefore by default
caches computed derivatives for later use in
`rappdirs::user_cache_dir(appname = "Rmod")`. Cache files are named
`cache_Deriv_<major>.<minor>.rds` according to the first two digits of
the `Rmod` version, so updating to a new minor or major version
automatically creates a fresh cache file. Caching can be deactivated by
passing the appropriate argument in
`compileRmod(..., use_cache = FALSE)` or globally by setting
`options(Rmod_no_cache = TRUE)`.

`Rmod` caches the result of
[`Deriv::Deriv`](https://rdrr.io/pkg/Deriv/man/Deriv.html) for the
triplet of an equation, the argument with respect to which the
derivative was taken and a hash of the alphabetically sorted user
functions. `Rmod` falls back to the cached result only if all three
elements are unchanged, which is determined using a joint MD5 hash using
the `digest` package. Caching is deactivated if `digest` is not
installed or a `deriv_type` other than `"Deriv"` is used.
