# Compile and run Rmod model files directly in RStudio

In RStudio the Rmod package will create Addin entries that allow users
to compile and run an active Rmod file directly from the editor pane.

## Usage

``` r
# Addins -> Run Rmod: Runs the active Rmod model file
rs_addin0_run()

# Addins -> Run Rmod: Runs the active Rmod model file using C++
rs_addin1_runcpp()

# Addins -> Load Rmod: Load the active Rmod model file
rs_addin2_load()

# Addins -> Load Rmod: Load the active Rmod model file using C++
rs_addin3_loadcpp()

# Addins -> Compile Rmod to script: Compiles the active Rmod model file to R-scripts
rs_addin4_write()

# Addins -> Compile Rmod to C++ package: Creates an Rcpp package
#           from the active Rmod model file
rs_addin5_writecpp()

# Addins -> Pre-process Rmod: Pre-processes the active Rmod model file
rs_addin6_preproc()
```
