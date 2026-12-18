# Unanticipated Shocks

[📄 Download this article as
PDF](https://rmodpkg.github.io/Rmoddocs/pdfs/web_unanticipated_pdf.pdf)

## Information Sets of Model Agents

Rmod is designed to solve perfect foresight models. The term “perfect
foresight” can be misleading, as agents do not necessarily have perfect
knowledge of what is about to happen in the future. Instead, agents have
expectations about the future that **they believe to come true with
certainty**. But they can be wrong, in the sense that they can be
surprised by unanticipated shocks. Importantly, one can distinguish
between the time a shock materializes and the time agents learn about
it. Rmod can deal with this distinction as follows. Let us for example
assume that a positive permanent 1% shock to total-factor productivity
(TFP) will hit the economy in period 50 and that agents learn about this
in period 20. The period when information is revealed to the agents is
controlled by the `starttime` parameter in
[`dynsolve()`](https://rmodpkg.github.io/Rmoddocs/reference/dynsolve.md).

``` r

# compile RBC model from package examples
compileRmod("rbc.Rmod", run = FALSE, verbose = FALSE, cpp = TRUE)

# calibrate model
calib(print_info = FALSE, print_vals = FALSE, verbose = "error_only")

# define a permanent 1% productivity shock in period 50
TFP[50:tend] = TFP0 * 1.01

# run simulation starting in period 20
dynsolve(starttime = 20, verbose = "error_only")

# define custom plot for repeated use
myplot = function(ylim = c(-1.2, 1.5)) { 
  plot(0:tend, (c(TFP0, TFP)/TFP0 - 1) * 100, type = "l", col = "#2CA198",
       xlab = "periods", ylab = "deviation from baseline in %",
       ylim = ylim)
  lines(0:tend, (c(L0, L)/L0 - 1) * 100, col = "#657B83")
  lines(0:tend, (c(K0, K)/K0 - 1) * 100, col = "#909900")
  legend("bottomright", legend = c("TFP", "labor", "capital"),
         col = c("#2CA198", "#657B83", "#909900"), lty = 1)
}

# plot deviation of labor worked from baseline
myplot()
```

![Plot of permanent
shock](web_unanticipated_files/figure-html/unnamed-chunk-3-1.png)

One can simply add another unanticipated shock. Let us assume that TFP
falls back to its original value in period 100 and this information is
revealed to the agents at the same time.

``` r

# define another shock (return to original value in period 100)
TFP[100:tend] = TFP0

# run simulation starting in period 100
dynsolve(starttime = 100, verbose = "error_only")

# plot deviation of labor worked from baseline
myplot()
```

![Plot of another permanent
shock](web_unanticipated_files/figure-html/unnamed-chunk-4-1.png)

[`dynsolve()`](https://rmodpkg.github.io/Rmoddocs/reference/dynsolve.md)
automatically changes values of the variables in place for the periods
`starttime:tend`. Every new unanticipated shock therefore has to be
simulated on top of the existing shocks by calling
`dynsolve(starttime = ...)` appropriately each time. This can become
slightly cumbersome if there are many unanticipated shocks that are
revealed to the agents over time. A more convenient and compact way is
to define a designated shock list (see [defining
shocks](https://rmodpkg.github.io/Rmoddocs/reference/index.html#defining-shocks))
and to use
[`extendpath()`](https://rmodpkg.github.io/Rmoddocs/reference/extendpath.md).
The following gives the same result as above:

``` r

# reset the simulation
calib(print_info = FALSE, print_vals = FALSE, verbose = "error_only")

myshocklist = shock_add(var = "TFP", values = TFP0 * c(rep(0, 29), rep(0.01, tend)), starttime = 20)
myshocklist = shock_add(myshocklist, var = "TFP", values = TFP0 * rep(-0.01, tend), starttime = 100)

extendpath(myshocklist, verbose = "error_only")

myplot()
```

![Plot of permanent shock using shock
list](web_unanticipated_files/figure-html/unnamed-chunk-5-1.png)

Note that the `values` vector is added at `starttime`. If we want to
introduce a shock in period 50 with `starttime = 20`, the vector passed
to the `values` argument has to have its first non-zero element at
position 30. Further, observe that the values vector in the example
above stretches over the maximum defined length of all variables `tend`.
Rmod will automatically cut away excessive elements.

## Introducing Stochastic Shocks

While
[`shock_add()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
is used to add a vector of values to an exogenous variable,
[`shock_imp()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
creates an impulse, i.e. a shock defined by an initial size and a decay
rate (`rho = ...` is the persistence rate). The initial size can be a
deterministic value (`shock = ...`) or a random draw from a (log) normal
distribution with mean 0 and standard deviation `sd = ...`.

``` r

# reset the simulation
calib(print_info = FALSE, print_vals = FALSE, verbose = "error_only")

set.seed(1234)

myshocklist = shock_imp(var = "TFP", rho = 0.9, shock = 0.01)
myshocklist = shock_imp(myshocklist, var = "TFP", rho = 0.8, sd = 0.01, starttime = 20)
myshocklist = shock_imp(myshocklist, var = "TFP", rho = 0.8, sd = 0.01, starttime = 40)

extendpath(myshocklist, verbose = "error_only")

myplot()
```

![Plot of temporary shock using shock
list](web_unanticipated_files/figure-html/unnamed-chunk-6-1.png)

This mechanism can be applied to the extreme where every period a random
shock occurs and the model agents are surprised by it. Rmod again
provides a convenient shock constructor for an AR(1) process with a per
period innovation drawn from a centered normal distribution (or
expressed in log terms).

``` r

# reset the simulation
calib(print_info = FALSE, print_vals = FALSE, verbose = "error_only")

set.seed(1234)

# AR(1) process
myshocklist = shock_stoch(var = "TFP", rho = 0.7, sd = 0.01,
                          starttime = 1, periods = 50)

# add a deterministic shock on top (revealed in period 1)
myshocklist = shock_add(myshocklist, var = "TFP",
                        values = c(seq(from = 0, to = 0.03, length.out = 50),
                                   rep(0.03, tend)))

extendpath(myshocklist, verbose = "error_only")

myplot(ylim = c(-5, 5))
```

![Plot of extended
path](web_unanticipated_files/figure-html/unnamed-chunk-7-1.png)

As the example shows, all the provided shock constructors
[`shock_add()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md),
[`shock_imp()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
and
[`shock_stoch()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
can be combined and stacked.

## Simulating a Stochastic Model

Simulating a stochastic model typically involves running it many times.
Rmod provides the
[`stochsim()`](https://rmodpkg.github.io/Rmoddocs/reference/stochsim.md)
function to do this. As `stochsim(runs = ...)` invokes
[`extendpath()`](https://rmodpkg.github.io/Rmoddocs/reference/extendpath.md)
under the hood the specified number of times, the information about the
stochastic nature of the shocks is passed in a more abstract form, as
random draws do not occur in advance but are generated within each run.
Rmod provides the
[`var_stoch()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
function to pass this information to
[`stochsim()`](https://rmodpkg.github.io/Rmoddocs/reference/stochsim.md).

``` r


# reset the simulation
calib(print_info = FALSE, print_vals = FALSE, verbose = "error_only")

set.seed(1234)

# AR(1) process (unevaluated)
myshockvars = var_stoch(var = "TFP", rho = 0.7, sd = 0.01,
                        periods = 50)

print({results = stochsim(myshockvars, runs = 50, verbose = "error_only")})
#> $sd
#>           K        Cons           L         TFP 
#> 0.149407201 0.004712118 0.010685803 0.013074187 
#> 
#> $autocor
#>         K      Cons         L       TFP 
#> 0.9291149 0.8884630 0.6253336 0.6281875 
#> 
#> $cor
#>                K      Cons          L         TFP
#> K     1.00000000 0.8750238 -0.1421070 -0.01587048
#> Cons  0.87502379 1.0000000  0.3321216  0.44960648
#> L    -0.14210700 0.3321216  1.0000000  0.99075342
#> TFP  -0.01587048 0.4496065  0.9907534  1.00000000
```

[`stochsim()`](https://rmodpkg.github.io/Rmoddocs/reference/stochsim.md)
does not store all the information from all runs but only summary
statistics which are averaged over the runs. These are the standard
deviation, the auto-correlation and the correlation matrix for all
variables. Again one can easily stack several random variables together.
The current restriction is that innovations for different variables are
all i.i.d.
