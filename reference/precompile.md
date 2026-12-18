# Precompile files for faster model compilation

Precompile the `RcppEigen` header file and/or a static,
model-independent C++ library with solution algorithms.

## Usage

``` r
precompile(clear = FALSE)

precompile_header(clear = FALSE)

precompile_staticlib(clear = FALSE)
```

## Arguments

- clear:

  Remove the precompiled files again. (default = `FALSE`)

## Details

While running a model using C++ (`cpp = TRUE`) is significantly faster,
compilation of C++ code can be quite time-consuming. Precompiling
non-model-specific parts of the code can reduce the compilation time of
a model.

`precompile_header()` precompiles the `RcppEigen` header file and stores
it to the `Rmod` installation directory
(`Rmod/precomplib/RcppEigenInclude.h.(gch|pch)`). `Rmod` will
automatically use the precompiled header file if it exists. This
decreases compile times at the cost of additional disk space (up to 400
MB).

`precompile_staticlib()` will compile as many non-model-specific methods
as possible to a static C++ library that is stored in the `Rmod`
installation directory (`Rmod/precomplib/librmod.(lib|a)`). Once
created, it will be linked against whenever using `cpp = TRUE` and
`standalone = FALSE`, thereby reducing compile times. In this case, the
model-specific data interface is hidden using the 'pointer to
implementation' paradigm, which allows more methods to be compiled ahead
of declaring model specific functions. This comes with some additional
overhead cost at run-time.

`precompile()` is a wrapper function that runs both
`precompile_header()` and `precompile_staticlib()`.

Re-installing `Rmod` automatically removes precompiled files and
subsequently requires calling `precompile_xxx()` again.

See the corresponding 'Compile-time and run-time performance' article
for further tips to improve compile times (e.g. using `ccache`,
activating parallel compilation in `make`).
