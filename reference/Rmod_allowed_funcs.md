# An environment that collects all whitelisted functions for Rmod

This environment holds the names of all functions that are allowed in an
Rmod model block. User-defined functions (`func` block) are
automatically allowed. However, if a user wants to use an existing
external function, it has to be added to `Rmod_allowed_funcs` first.

## Details

To add an existing function, e.g. `f = function(x) x^3`, add the
following to the `prerun` block:

    e = Rmod::Rmod_allowed_funcs
    e[["f"]] = TRUE

`e` is just a temporary reference name and could be anything. If a
function has a different name in R and C++, the C++ name has to be
passed as `"cpp"` attribute. For example, the corresponding function to
R's `is.finite` is `std::isfinite` in C++. If this had not already been
added to Rmod, a user could use

    e = Rmod::Rmod_allowed_funcs
    e[["is.finite"]] = structure(TRUE, "cpp" = "std::isfinite")

If Rmod has to take the derivative of `f(x)` w.r.t. `x`, and `f` is not
a composite of R functions for which a derivative rule
([`Deriv::drule`](https://rdrr.io/pkg/Deriv/man/Deriv.html)) exists, one
should also provide the corresponding derivative rule.

    e = Deriv::drule
    e[["f"]] = alist(x = 3 * x^2)

Derivative rules registered in
[`Deriv::drule`](https://rdrr.io/pkg/Deriv/man/Deriv.html) are also
automatically used for automatic differentiation in R
(`deriv_type = "AD"` / `deriv_type_calib = "AD"` via the `dual`
package). Note that automatic differentiation in C++ still requires a
corresponding C++ overload.

If `f` lives in the namespace of an R package, say `mypak`, then first
attach the package's namespace using
[`library(mypak)`](https://rdrr.io/r/base/library.html). Trying to use
`e[["mypak::f"]] = ...` will not work.
