# Solve dynamic models in discrete time

The typical use case is solving dynamic economic models specified in a
plain-text Rmod file that defines model primitives such as first-order
conditions and resource constraints. From this model file, Rmod
generates efficient code in pure R or hybrid R and C++ via Rcpp to solve
dynamic transition paths. Optionally, it can bundle this code into an R
package for repeated use.

## Details

The following sections explain in more detail the grammar of Rmod files,
the block keywords, Rmod objects, and simple examples.

## What Types of Models Can I Express?

We can distinguish models along various dimensions. This makes it easier
to explain what can and cannot be expressed in Rmod.

### Dynamic Versus Static

We call a model “dynamic” if variables are related to each other over
different periods of time. In contrast, a model is called “static” if
time plays no role or all variables occurring in this model have the
same time index. Computing the steady state of a dynamic model becomes a
static problem.

**Rmod supports both types.**

### Discrete Time Versus Continuous Time

Dynamic models can be written in discrete time or continuous time. The
former means that variables are measured at fixed periodic time
intervals, like a year, a quarter, or a month. A discrete time model is
typically given as a set of difference equations. By contrast, a
continuous time model is typically characterized by a set of
differential equations.

**Rmod only supports discrete time models.**

### Backward-Looking Versus Forward-Looking

A model equation is backward-looking if it only depends on present-time
variables and previous-period variables (or pre-determined variables).
By contrast, a forward-looking equation depends only on present-time
variables and future variables. A model is backward-looking if there is
at least one backward-looking equation and no forward-looking one.

A backward-looking model can be solved by simply iterating forward from
the initial conditions. Its dynamics are stable if all eigenvalues of
the linearized system lie inside the unit circle (Blanchard-Kahn
condition for the case without forward-looking variables). Purely
forward-looking models are also possible in principle, but then no
variable is pinned down by history and the path is driven entirely by
the terminal condition and exogenous changes. Most economic models are
mixed: they contain both backward-looking (e.g. capital accumulation)
and forward-looking equations (e.g. Euler equations). For these, a
unique stable path requires that the number of eigenvalues outside the
unit circle equals the number of non-predetermined forward-looking
variables.

Because the terminal condition is given by the final steady state, a
model can only be solved if this steady state exists and can be
computed. Models with trends therefore have to be detrended first, so
that they converge to a balanced growth path, which is a steady state of
the transformed variables.

**Rmod handles all these types of models as long as there exists a
unique initial and a unique final steady state** and the Blanchard-Kahn
conditions hold for the dynamics.

### Finite Horizon Versus Infinite Horizon

A model has an infinite horizon if agents plan beyond the last simulated
period. This does not necessarily mean that agents are infinitely lived;
they could die and be replaced by new but similar agents. In a numerical
solution, the simulation is truncated at some final period and an
assumption about the behavior of the variables afterwards is needed. For
infinite horizon problems the natural terminal condition is that the
dynamic system has settled in its (new) steady state. By contrast, in
finite horizon problems the end of time is part of the model with an
explicitly given terminal condition.

**Rmod currently only handles infinite horizon problems**, so the steady
state is always used as the terminal condition.

### Deterministic Versus Stochastic

In a deterministic model, the path of all exogenous variables is known
(or believed to be known) to the agents. In a stochastic model, random
shocks make the future uncertain and agents form expectations over the
distribution of future outcomes. Several forms of randomness can be
distinguished. Aggregate shocks affect all agents at the same time, like
a change in productivity. Idiosyncratic shocks hit agents individually,
like unemployment or a change in individual income. Idiosyncratic shocks
can be handled if the heterogeneity they create does not carry over into
stocks, for instance because of an income pooling assumption (the
representative household insures its members). Otherwise, the
distribution of agents becomes a state variable of the model, which
cannot be expressed in Rmod.

Rmod solves the full non-linear model, but agents only have expectations
with respect to the first moment of a shock distribution and treat them
as if they come true with certainty. Uncertainty itself (higher moments)
therefore plays no role in agents’ decisions. Within this setup, both
anticipated and unanticipated shocks are possible, depending on when
agents learn about a shock. Nevertheless, stochastic simulations can be
approximated by repeatedly drawing and revealing new unanticipated
shocks period by period (extended path method).

Rmod has the same limitations as Dynare when using the perfect foresight
solver. **Rmod can approximate stochastic simulations** via the extended
path method.

## What Types of Variables Are There?

We have to distinguish three fundamental types of variables:

- Endogenous variables

- Exogenous variables

- Parameters

The first two types are time-dependent; parameters are not. All types
can be multidimensional and in this case are represented by arrays. The
size of each dimension is fixed. Each dimension is indexed by an index
variable. Time is always the last dimension and the name of the time
index is always `tt`.

### Endogenous Variables

An endogenous variable is a model output. Its values are determined by a
model equation. Both are declared together in the `model` block of an
Rmod model file. The last dimension of an endogenous variable is of size
`tend`, the length of the simulation time horizon.

### Exogenous Variables

An exogenous variable is a model input. Like an endogenous variable its
last dimension is of size `tend`. Shocks to the model are expressed as
changes in exogenous variables. Exogenous variables are declared in the
`calib` block.

### Parameters

A parameter is a model input. Like an exogenous variable it is declared
in the `calib` block. The key difference is that a parameter does not
vary in time.

## How to Write an Rmod Model File?

The basics of the Rmod grammar are:

- An Rmod file is a simple text file with the extension `.Rmod`. It is
  compiled to an Rmod model object (S3 class `Rmodobj`) and can directly
  be run with
  [`compileRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md).

- An Rmod file consists of blocks declared by Rmod keywords followed by
  a colon `:` and a line break. The order of blocks is not important. A
  block ends where the next block begins, with the `end` keyword or
  where the file ends. A block of a certain type can appear multiple
  times. The contained statements are treated as if written in a single
  block of that type.

- Every statement ends just like an R expression (line break or a
  semicolon). Statements can stretch over multiple lines like in regular
  R (e.g. dangling operator, line break within a bracket term).

- Comments are preceded by a `#` character like in R. Whitespaces and
  empty lines are ignored.

- Each assignment in a statement is done exclusively with the equal sign
  `=`. The `prerun` and `run` blocks also allow the more conventional
  left-assignment operator `<-` as they are simply evaluated in R.

- In the `model` and `calib` blocks each statement has to start with a
  variable or parameter declaration, i.e. the name followed by a colon
  `:`. Additional variable attributes can be placed between the name and
  the colon using the `|` separator.

- Endogenous variables are declared in the `model` block. The
  corresponding model equation follows after the variable declaration.
  Each endogenous variable is therefore connected to one model equation.

- Parameters and exogenous variables – which are just treated as
  time-varying parameters – are declared in the `calib` block.

- In the `calib` block the declaration can be implicit (i.e. can be
  omitted) if a direct assignment is used, e.g. `myparam = 0.25` is
  short for `myparam: myparam = 0.25`. Alternatively, the declaration
  can omit an initialization by just stating the parameter or exogenous
  variable name (promised declaration) followed by a line break or a
  semicolon.

- Valid variable/parameter/function names cannot have the same name as R
  base functions, Rmod or C++ keywords. They have to start with a letter
  and must only contain letters, numbers, and underscores (REGEX:
  `[A-Za-z][A-Za-z0-9_]*`). In addition, they must not end with a `0`.

- `tt` represents the time index, and `tend` represents the end of the
  time horizon. Note that `tt` is used as the time index instead of `t`
  as `t` is masked in R by the transpose function
  [`t()`](https://rdrr.io/r/base/t.html). Calibration values of
  endogenous and exogenous variables are automatically appended with a
  `0`.

- Other indices representing cross-sectional variation can only consist
  of lowercase letters (REGEX: `[a-z]+`). The time index always has to
  be the last dimension, e.g. `X[i, j, tt]`.

- Endogenous and exogenous variables are time-varying and represented by
  matrices of dimension 1 times `tend` in case of no cross-sectional
  variation or by an arbitrarily sized array in the case of higher
  dimensions, with the last dimension having length `tend`. Parameters
  are represented by single numbers or higher dimensional arrays missing
  the time dimension, e.g. `theta[i, j]`.

- An exogenous variable `X` has to be declared in the `calib` block
  using its calibration name including the trailing `0`, e.g. `X0 = 10`.

- In a model equation cross-sectional indices can be used directly,
  e.g. `X[1, 2, tt]`, or more generally with the index names as
  placeholders, e.g. `X[i, j, tt] ... | i = 1:2 | j = 2:3`.

- In contrast, time-dependent variables can only be used using the
  placeholder time index `tt`. That means - for example - that `X[tt]`,
  `X[i, tt+1]`, or `X[tt-4]` are valid, while `X[10]` cannot be used in
  a model equation. The exception to this rule is the use of the final
  steady state and the calibration values. That means `X[tend]` and `X0`
  can be used in model equations.

- Reduce functions (`sum_i()`, `prod_i()`, `mean_i()`, `count_i()`)
  aggregate over indices, e.g. `sum_i(X[i, j, tt], i)`. Their names are
  reserved.

- Numerical integrals of user-defined functions can be computed with
  `integrate(f, lower, upper, ...)`, integrating over the first argument
  of `f`. The name `integrate` is reserved.

## What Rmod Block Keywords Are Available?

A block starts with a keyword followed by a colon `:` and a line break.

``` rmod
keyword:
  some_code()
```

The following block keywords are available:

- `model` - contains model equations and endogenous variable
  declarations

- `calib` - contains exogenous variable declarations and calibration
  targets

- `startguess` (optional) - for providing initial guesses for the
  numerical solver for calibration

- `func` (optional) - contains user-defined functions

- `preproc` (optional) - defines aliases for more compact writing

- `dim` (optional) - defines the dimensions of variables

- `option` (optional) - changes options right in the Rmod file

- `run` (optional) - code that is executed after a model is compiled

- `prerun` (optional) - code that is executed before a model is compiled

See the vignette on the Rmod blocks in detail
([`vignette("blocks", package = "Rmod")`](https://rmodpkg.github.io/Rmoddocs/articles/blocks.md))
for more information.

## What Does a Simple Rmod Model File Look Like?

``` rmod
### This is a simple Ramsey model
model:
  Cons:      Cons[tt+1]/Cons[tt] = betta*(1 + alpha*K[tt+1]^(alpha-1) - delta)
  K|predet:  K[tt+1] = (1-delta)*K[tt] + K[tt]^alpha - Cons[tt]

calib:
  betta = 0.99
  alpha = 1.0/3.0
  delta = 0.025
```

The attribute `predet` indicates that variable `K` is predetermined.
That means `K[tt]` is already known in `tt`, while all non-predetermined
endogenous variables, such as `Cons[tt]`, are set in `tt`.
Alternatively, the model block could be written as
`K: K[tt] = (1-delta) * K[tt-1] + K[tt-1]^alpha - Cons[tt];` (and also
using `K[tt]` instead of `K[tt+1]` in the `Cons`-equation).

In the `calib` block all parameters are set. `Rmod` supports different
ways of specifying parameters. Directly (`delta = 0.025`), externally
(just `delta` and then e.g. specified in the `run` block) or indirectly
(`delta: 1 - Cons0/(K0^alpha) = 0.2` e.g. set `delta` such that the
investment to output ratio is `0.2`). During calibration
([`calib()`](https://rmodpkg.github.io/Rmoddocs/reference/calib.md))
this is then automatically added as an additional equation.

Starting guesses are initial values for variables that need to be found
in the
[`calib()`](https://rmodpkg.github.io/Rmoddocs/reference/calib.md)
routine. They are optional. If some (or all) variables are omitted, the
naive starting guess `0.5` is used as a fall-back. Not providing a
starting guess can be problematic for example if the variable in
question has the interpretation of a share or a rate.

## How to Run a Model Generated with Rmod?

There are two main options:

1.  Rmod can automatically generate a model-specific R-package (and if
    desired automatically install it) or

2.  Rmod generates data and routines for running the model that are
    directly loaded into memory after compilation
    (`compileRmod(..., run = TRUE)`)

In both cases, one can add a `run` block to an Rmod file. In case 1, the
code in the `run` block is copied to a generated `run.R` file. In case
2, this code is automatically run after compilation.

A `run` block consists of regular R-code. For the example above a simple
`run` block could look as follows:

``` rmod
run:

  # calibration
  calib()

  # some shock
  K[1]  = K0*0.95

  # transition path
  dynsolve(verbose = "full")
```

[`calib()`](https://rmodpkg.github.io/Rmoddocs/reference/calib.md) finds
the calibration values of the model. `Rmod` treats calibration
differently from computing a steady state. One can think of `K0` as the
value of `K` in period 0. After
[`calib()`](https://rmodpkg.github.io/Rmoddocs/reference/calib.md) finds
the calibration values, it fills all time-dependent variables with these
values. The model now rests in the initial steady state. Then one or
several shocks are entered, e.g. a destruction of 5% of the capital
stock `K[1] = K0*0.95`. Calling
[`dynsolve()`](https://rmodpkg.github.io/Rmoddocs/reference/dynsolve.md)
first computes the final steady state (`tt = tend`) and then solves for
the transition. Alternatively, one could compute a steady state manually
using `ss(tt = ...)`, which will compute the steady state using all
exogenous variables at time `tt` and write the corresponding steady
state values of the endogenous variables also for time index `tt`.

## What Is an Rmod Object?

An Rmod object is an S3 class of type `Rmodobj`. Under the hood, it
consists of nested lists storing all relevant model information
retrieved from an Rmod file. It is the output of `compileRmod(...)` if
explicitly assigned to a variable, e.g. `mymodel = compileRmod(...)`. An
Rmod object can be loaded (`loadRmodobj(...)`), run (`runRmodobj(...)`),
or written to disk as a script or R/C++ package (`writeRmodobj(...)`).
Loading an `Rmodobj` means that all model variables and functions are
initialized in the current calling environment. The default behavior of
`compileRmod(...)` is to also load the model once compiled. This can be
prevented using `compileRmod(..., run = "no_load")`.

    # automatically loads and runs rbc.Rmod
    compileRmod("rbc.Rmod")

    # automatically writes model files to R scripts in ~/Rmods/rbc
    compileRmod("~/Rmods/rbc.Rmod", write = TRUE)

    # automatically writes model files to an R/C++ package in ~/Rmods/rbc
    #   and installs the package
    compileRmod("~/Rmods/rbc.Rmod", write = TRUE, cpp = TRUE)

    # automatically writes model files to an R/C++ package in ~/Rmods/rbc
    #   without installing the package
    compileRmod("~/Rmods/rbc.Rmod", write = TRUE, cpp = TRUE, noinstall = TRUE)

    # automatically loads and runs rbc.Rmod and generates the Rmodobj mymodel
    mymodel = compileRmod("rbc.Rmod")

    # automatically loads rbc.Rmod and generates the Rmodobj mymodel
    mymodel = compileRmod("rbc.Rmod", run = FALSE)

    # generates the Rmodobj mymodel
    mymodel = compileRmod("rbc.Rmod", run = "no_load")

    # loads the Rmodobj mymodel into memory
    loadRmodobj(mymodel)

    # loads the Rmodobj mymodel into memory and runs it
    runRmodobj(mymodel)

    # writes an Rmodobj mymodel to ~/Rmods/mymodel
    writeRmodobj(mymodel, writepath = "~/Rmods")

    # writes an Rmodobj mymodel to the directory where the Rmod file
    #   that generated mymodel was located
    writeRmodobj(mymodel)

In addition, [`print()`](https://rdrr.io/r/base/print.html),
[`summary()`](https://rdrr.io/r/base/summary.html),
[`plot()`](https://rdrr.io/r/graphics/plot.default.html), and
[`as.list()`](https://rdrr.io/r/base/list.html) are specialized for
`Rmodobj`. [`print()`](https://rdrr.io/r/base/print.html) prints model
and calibration equations, endogenous and exogenous variables, as well
as parameters, user functions, and other information.
[`summary()`](https://rdrr.io/r/base/summary.html) provides a more
concise overview, reporting just the number of equations and variables
of different types. [`as.list()`](https://rdrr.io/r/base/list.html)
reveals the underlying nested list of an `Rmodobj`.
[`plot()`](https://rdrr.io/r/graphics/plot.default.html) plots a graph
of the calibration system.

## Where Is the Model Output?

The output of an Rmod model is written directly into a given
environment. This environment is then automatically populated with all
model variables and functions. By default, Rmod uses the caller
environment, so in case of interactive use most likely the global
environment. A custom environment can be used by passing the
`envir = ...` argument.

    myenv = new.env()
    compileRmod("rbc.Rmod", envir = myenv)

The following example shows when and where the model output is written:

    # A quick helper function to display variables from an environment
    info = function(env = parent.frame()) {
      if (is.list(env)) env = list2env(env, parent = emptyenv())
      vars = ls(env) |> setdiff("info")
      data.frame(
        Name = vars,
        Class = sapply(vars, function(x) class(get(x, envir = env))[1]),
        Type  = sapply(vars, function(x) typeof(get(x, envir = env))),
        Size  = sapply(vars, function(x) format(object.size(get(x, envir = env)), units = "auto")),
        stringsAsFactors = FALSE,
        row.names = NULL
      )
    }

    # --- step 1: compiling rbc.Rmod, without loading ---
    mymodel = compileRmod("rbc.Rmod", verbose = FALSE, run = "no_load", calib_blocks = FALSE)

    # only mymodel exists in the environment
    info()

    ##      Name   Class Type     Size
    ## 1 mymodel Rmodobj list 182.1 Kb

    # --- step 2: loading mymodel to memory ---
    loadRmodobj(mymodel)

    ##

    ## -- Loading generated model: rbc ------------------------------------------------

    ## v Rmod-object loaded to memory.

    # all model variables and functions have been initialized
    info()

    ##        Name    Class    Type     Size
    ## 1      Cons   matrix  double   2.6 Kb
    ## 2     Cons0  numeric  double 56 bytes
    ## 3         K   matrix  double   2.6 Kb
    ## 4        K0  numeric  double 56 bytes
    ## 5         L   matrix  double   2.6 Kb
    ## 6        L0  numeric  double 56 bytes
    ## 7  Rmodctrl     list    list  11.2 Kb
    ## 8  Rmoddata     list    list  12.1 Kb
    ## 9  Rmodfunc     list    list 241.9 Kb
    ## 10      TFP   matrix  double   2.6 Kb
    ## 11     TFP0  numeric  double 56 bytes
    ## 12        U function closure   5.8 Kb
    ## 13      U_C function closure   2.2 Kb
    ## 14      U_L function closure   1.1 Kb
    ## 15        Y function closure   2.1 Kb
    ## 16      Y_K function closure   2.5 Kb
    ## 17      Y_L function closure   2.2 Kb
    ## 18    alpha  numeric  double 56 bytes
    ## 19    betta  numeric  double 56 bytes
    ## 20    delta  numeric  double 56 bytes
    ## 21  mymodel  Rmodobj    list 182.1 Kb
    ## 22      psi  numeric  double 56 bytes
    ## 23     sigC  numeric  double 56 bytes
    ## 24     sigL  numeric  double 56 bytes
    ## 25     tend  integer integer 56 bytes

    # ... but they are still empty
    psi

    ## [1] 0

    K[, 1:5, drop = F]

    ##      [,1] [,2] [,3] [,4] [,5]
    ## [1,]    0    0    0    0    0

    # --- step 3: calibrating the model ---
    calib()

    ## Solving calibration blocks [1/1]

    ##
    ## Calibration successfully found!

    ## ===============================================================================
    ##
    ## Calibration values:
    ##    Cons0:  0.80000   TFP0:   0.49044   psi:  1.88293
    ##    K0:    14.85000   delta:  0.01347
    ##
    ## ===============================================================================
    ##
    ## ===============================================================================
    ##
    ## Model information:
    ##     No. endogenous variables:         3  =>  K, Cons, L
    ##     - of which predetermined:         1  =>  K
    ##     - of which non-predetermined:     2  =>  Cons, L
    ##         - of which with lags:         0
    ##         - of which forward-looking:   2  =>  Cons, L
    ##     No. equations:                    3
    ##     - after lag/lead expansion:       3
    ##     - of which static:                1
    ##     No. |eigenvalues|:                3  =>  [Inf, 1.0380, 0.9731]
    ##     No. |eigenvalues| > 1:            2
    ##     No. non-pred. forw.-look. vars:   2
    ##     => Blanchard-Kahn conditions fulfilled!
    ##
    ## ===============================================================================

    # variables are all set to their calibration values
    psi

    ## [1] 1.882934

    K[, 1:5, drop = F]

    ##       [,1]  [,2]  [,3]  [,4]  [,5]
    ## [1,] 14.85 14.85 14.85 14.85 14.85

    # --- step 4: simulating a shock ---
    K[1] = 0.95 * K0
    dynsolve()

    ## Starting root finder for f() [number of equations: 3, of which potentially slack: 0]:
    ## iter:   0  stepsize: -      error:  1.026956e-13
    ## findroot terminated because of: small.resid

    ## Steady state for tt = 300 successfully computed!

    ## Computing transition using Newton's method on stacked equation system:
    ## iter:   0  stepsize: -      error:  7.502925e-01
    ## iter:   1  stepsize: 2^0    error:  3.961212e-04
    ## iter:   2  stepsize: 2^0    error:  1.353340e-07
    ## iter:   3  stepsize: 2^0    error:  3.552714e-15

    ## Transition: Convergence!

    ## Elapsed time: 0.2707 secs.

    # variables now contain the updated values
    K[, 1:5, drop = F]

    ##         [,1]     [,2]     [,3]     [,4]     [,5]
    ## [1,] 14.1075 14.12742 14.14682 14.16569 14.18405

Note that steps 1 and 2 are usually combined by calling
`compileRmod("rbc.Rmod", run = FALSE)`. If the shocks are already
described in a `run` block in the Rmod file, one can combine steps 1
through 4 by calling `compileRmod("rbc.Rmod")`. Readers might have
noticed that three additional list objects were automatically created:
`Rmodfunc`, `Rmodctrl`, and `Rmoddata`.

`Rmodfunc` contains the automatically created residual and Jacobian
functions for
[`calib()`](https://rmodpkg.github.io/Rmoddocs/reference/calib.md),
[`ss()`](https://rmodpkg.github.io/Rmoddocs/reference/ss.md), and
[`dynsolve()`](https://rmodpkg.github.io/Rmoddocs/reference/dynsolve.md).
This list also has to live in the same environment as the other model
variables.

    info(Rmodfunc)

    ##          Name    Class    Type     Size
    ## 1 calib_func1 function closure  61.8 Kb
    ## 2    dyn_func function closure 105.5 Kb
    ## 3     ss_func function closure  74.2 Kb

    # inspect Rmodfunc$ss_func() more closely
    Rmodfunc$ss_func

    ## function(.ins, .compJac = TRUE, tt) {
    ##
    ##  K[tt]                     <<- .ins[1]
    ##  Cons[tt]                  <<- .ins[2]
    ##  L[tt]                     <<- .ins[3]
    ##
    ##  .resid                    = rep(NA, 3)
    ##
    ##  # ss_equation 1
    ##  .resid[1]                 = -(U_L(Cons[tt], L[tt])/U_C(Cons[tt], L[tt]) + Y_L(TFP[tt], K[tt], L[tt]))
    ##  # ss_equation 2
    ##  .resid[2]                 = 1 - betta * (1 + Y_K(TFP[tt], K[tt], L[tt]) - delta)
    ##  # ss_equation 3
    ##  .resid[3]                 = Cons[tt] + delta * K[tt] - Y(TFP[tt], K[tt], L[tt])
    ##
    ##  if (.compJac) {
    ##
    ##  .jac                      = matrix(0.0, 3, 3)
    ##
    ##
    ##  # derivative of ss_equation 1 w.r.t. K[tt]
    ##  .jac[1, 1]                = -(alpha * K[tt]^(alpha - 1) * (1 - alpha) * TFP[tt]/L[tt]^alpha)
    ##  # derivative of ss_equation 1 w.r.t. Cons[tt]
    ##  .jac[1, 2]                = (if (sigC == 1) -(1/Cons[tt]^2) else -(1/(Cons[tt]^(1 + 1/sigC) * sigC))) * U_L(Cons[tt], L[tt])/U_C(Cons[tt], L[tt])^2
    ##  # derivative of ss_equation 1 w.r.t. L[tt]
    ##  .jac[1, 3]                = alpha * K[tt]^alpha * (1 - alpha) * TFP[tt]/L[tt]^(1 + alpha) + L[tt]^(sigL - 1) * psi * sigL/U_C(Cons[tt], L[tt])
    ##  # derivative of ss_equation 2 w.r.t. K[tt]
    ##  .jac[2, 1]                = -(alpha * betta * K[tt]^(alpha - 2) * L[tt]^(1 - alpha) * (alpha - 1) * TFP[tt])
    ##  # derivative of ss_equation 2 w.r.t. L[tt]
    ##  .jac[2, 3]                = -(alpha * betta * K[tt]^(alpha - 1) * (1 - alpha) * TFP[tt]/L[tt]^alpha)
    ##  # derivative of ss_equation 3 w.r.t. K[tt]
    ##  .jac[3, 1]                = delta - alpha * K[tt]^(alpha - 1) * L[tt]^(1 - alpha) * TFP[tt]
    ##  # derivative of ss_equation 3 w.r.t. Cons[tt]
    ##  .jac[3, 2]                = 1
    ##  # derivative of ss_equation 3 w.r.t. L[tt]
    ##  .jac[3, 3]                = -(K[tt]^alpha * (1 - alpha) * TFP[tt]/L[tt]^alpha)
    ##
    ##  attr(.resid,"jac")        = .jac
    ##
    ##  }
    ##
    ##  return(.resid)
    ## }

`Rmodctrl` contains the bare minimum information for the algorithms.
Functions like
[`calib()`](https://rmodpkg.github.io/Rmoddocs/reference/calib.md),
[`ss()`](https://rmodpkg.github.io/Rmoddocs/reference/ss.md), or
[`dynsolve()`](https://rmodpkg.github.io/Rmoddocs/reference/dynsolve.md)
expect it in the same environment as the other model variables.

    info(Rmodctrl)

    ##            Name     Class      Type      Size
    ## 1    dyncollect      list      list    2.8 Kb
    ## 2      dynsolve      list      list    4.8 Kb
    ## 3 fillaftervars character character 312 bytes
    ## 4     funcnames character character 432 bytes
    ## 5         guess      list      list    1.2 Kb
    ## 6    is_dynamic   logical   logical  56 bytes
    ## 7          tend   integer   integer  56 bytes
    ## 8        use.ad   logical   logical  56 bytes
    ## 9      varnames character character 464 bytes

`Rmoddata` is a container for passing all model variables collectively.
This is needed to interact with the C++ routines when a model was
compiled with the `cpp = T` argument. One can use
[`packs()`](https://rmodpkg.github.io/Rmoddocs/reference/packs.md) to
collect all model variables into `Rmoddata` and
[`unpacks()`](https://rmodpkg.github.io/Rmoddocs/reference/unpacks.md)
for the reverse operation.

## How Do I Reset My Model?

Let us assume we now want to simulate a different shock with the current
model. We do not have to recompile the model to do that. There are two
ways to reset a model and start again from a blank sheet.

The first option is to just call
[`calib()`](https://rmodpkg.github.io/Rmoddocs/reference/calib.md)
again. This will recalibrate the model and fill all time series with the
calibration values again, as the default value of
[`calib()`](https://rmodpkg.github.io/Rmoddocs/reference/calib.md)’s
`fill_after` argument is `TRUE`. This approach resets all endogenous and
exogenous variables. However, changes to parameters persist.

**The cleanest option to reset a model is to reload it by calling
`loadRmodobj(my_model)`** given that we previously called
`my_model = compileRmod(...)`. This will reinitialize all loaded objects
from exogenous and endogenous variables to parameters and
user-functions.

## See also

Further topics about using Rmod:

- How to write Rmod blocks:
  [Rmod-blocks](https://rmodpkg.github.io/Rmoddocs/reference/Rmod-blocks.md)

- How to use the Rmod pre-processor:
  [Rmod-preprocessor](https://rmodpkg.github.io/Rmoddocs/reference/Rmod-preprocessor.md)

- How to compile a model:
  [compileRmod](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md)

## Author

Philip Schuster, <philschus.dev@gmail.com>

## Examples

``` r
if (FALSE) { # \dontrun{

compileRmod("~/models/mymodel.Rmod")
compileRmod("mymodel.Rmod")
} # }
```
