# Package index

## Compiling a Model

Main user functions to read and compile an Rmod file

- [`compileRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md)
  : Compile an Rmod model file to executable R code

- [`macrofunc_parse()`](https://rmodpkg.github.io/Rmoddocs/reference/macrofunc_parse.md)
  : Parse and unwrap a macro function

- [`partial()`](https://rmodpkg.github.io/Rmoddocs/reference/partial.md)
  :

  Take the partial derivative of a function using
  [`Deriv::Deriv()`](https://rdrr.io/pkg/Deriv/man/Deriv.html)

- [`precompile()`](https://rmodpkg.github.io/Rmoddocs/reference/precompile.md)
  [`precompile_header()`](https://rmodpkg.github.io/Rmoddocs/reference/precompile.md)
  [`precompile_staticlib()`](https://rmodpkg.github.io/Rmoddocs/reference/precompile.md)
  : Precompile files for faster model compilation

- [`preprocRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/preprocRmod.md)
  : Apply the Rmod pre-processor to an Rmod model file

- [`loadRmodobj()`](https://rmodpkg.github.io/Rmoddocs/reference/Rmodobj.md)
  [`writeRmodobj()`](https://rmodpkg.github.io/Rmoddocs/reference/Rmodobj.md)
  [`runRmodobj()`](https://rmodpkg.github.io/Rmoddocs/reference/Rmodobj.md)
  : Use an Rmod object

## Running a Model

Functions to run a loaded model

- [`calib()`](https://rmodpkg.github.io/Rmoddocs/reference/calib.md) :
  Find the calibration of an Rmod model
- [`extendpath()`](https://rmodpkg.github.io/Rmoddocs/reference/extendpath.md)
  : Solve for the extended path of an Rmod model
- [`dynsolve()`](https://rmodpkg.github.io/Rmoddocs/reference/dynsolve.md)
  : Solve for the transition path of an Rmod model
- [`ss()`](https://rmodpkg.github.io/Rmoddocs/reference/ss.md) : Find
  the steady state of an Rmod model
- [`stochsim()`](https://rmodpkg.github.io/Rmoddocs/reference/stochsim.md)
  : Run a stochastic simulation of an Rmod model

## Defining Shocks

Functions to define a model shock

- [`hpfilter()`](https://rmodpkg.github.io/Rmoddocs/reference/hpfilter.md)
  : Compute the Hodrick-Prescott trend
- [`hpfilter0()`](https://rmodpkg.github.io/Rmoddocs/reference/hpfilter0.md)
  : Remove the Hodrick-Prescott trend
- [`shock_add()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
  [`shock_unknown()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
  [`shock_imp()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
  [`shock_stoch()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
  [`var_stoch()`](https://rmodpkg.github.io/Rmoddocs/reference/shocks.md)
  : Define shocks for Rmod models

## Import/Export

Functions to import from and export to Dynare

- [`importmod()`](https://rmodpkg.github.io/Rmoddocs/reference/importmod.md)
  : Import a Dynare mod file
- [`mod2Rmod()`](https://rmodpkg.github.io/Rmoddocs/reference/mod2Rmod.md)
  : Convert multiple Dynare mod files to Rmod files
- [`exportRmodobj()`](https://rmodpkg.github.io/Rmoddocs/reference/exportRmodobj.md)
  : Export an Rmod object to a Dynare mod file
- [`exportRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/exportRmod.md)
  : Convert an Rmod file to a Dynare mod file
- [`Rmod2mod()`](https://rmodpkg.github.io/Rmoddocs/reference/Rmod2mod.md)
  : Convert multiple Rmod files to Dynare mod files

## Support Functions and Environments

- [`clear_cache()`](https://rmodpkg.github.io/Rmoddocs/reference/clear_cache.md)
  : Clear the Rmod cache
- [`dgenbeta()`](https://rmodpkg.github.io/Rmoddocs/reference/genbeta.md)
  [`pgenbeta()`](https://rmodpkg.github.io/Rmoddocs/reference/genbeta.md)
  : The Generalized Beta Distribution
- [`packs()`](https://rmodpkg.github.io/Rmoddocs/reference/packs.md) :
  Pack individual variables into a list
- [`Rmod_allowed_funcs`](https://rmodpkg.github.io/Rmoddocs/reference/Rmod_allowed_funcs.md)
  : An environment that collects all whitelisted functions for Rmod
- [`thisfile()`](https://rmodpkg.github.io/Rmoddocs/reference/thisfile.md)
  : Get the current script name
- [`unpacks()`](https://rmodpkg.github.io/Rmoddocs/reference/unpacks.md)
  : Unpack a list into individual variables
- [`zeros()`](https://rmodpkg.github.io/Rmoddocs/reference/zeros.md) :
  Initialize an array of arbitrary dimension with zeros
