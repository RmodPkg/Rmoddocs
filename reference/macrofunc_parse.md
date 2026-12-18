# Parse and unwrap a macro function

Show how the pre-processor unwraps a macro function.

## Usage

``` r
macrofunc_parse(string)
```

## Arguments

- string:

  Macro function expression as a string.

## Examples

``` r

macrofunc_parse("@CESf(Y, K, L, scale = TFP, sharename = alpha)")
#> [1] "Y = function(TFP, K, L) if (sigY == 1) TFP * K^alphaK * L^alphaL/(alphaK^alphaK * alphaL^alphaL) else TFP * (alphaK^(1/sigY) * K^((sigY - 1)/sigY) + alphaL^(1/sigY) * L^((sigY - 1)/sigY))^(sigY/(sigY - 1))"
#> [2] "Y_K = partial(Y, K)"                                                                                                                                                                                          
#> [3] "Y_L = partial(Y, L)"                                                                                                                                                                                          
#> attr(,"preproc")
#> [1] "Y@x@s = Y@x(TFP@s, K@s, L@s) | @s = 0, [tt-1], [tt], [tt+1] | @x = , _K, _L"
```
