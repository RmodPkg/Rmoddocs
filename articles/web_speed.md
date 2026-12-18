# Performance Considerations

[📄 Download this article as
PDF](https://rmodpkg.github.io/Rmoddocs/pdfs/web_speed_pdf.pdf)

## Trade-Off Between Compile Time and Run Time

There are various ways to improve the run time of an Rmod model.
However, this typically comes at the cost of longer compile time.
Finding the right balance is therefore a matter of the task at hand.
During development of a new model, one typically opts for short compile
times. For a mature model that is in heavy use, for example one that is
run many times, one would usually accept high compilation times for the
benefit of faster run times. The following figures illustrate the
compile-time versus run-time trade-off for the default shocks for two
example models: `rbc.Rmod` (3 equations, 300 periods) and
`blanchard_arm_gov.Rmod` (35 equations, 2000 periods). They plot the
median measured times over 20 runs.

![Compile time versus run time for \`rbc.Rmod\`](img/rbc_trade_off.png)

Compile time versus run time for `rbc.Rmod`

![Compile time versus run time for
\`blanchard_arm_gov.Rmod\`](img/blanchard_trade_off.png)

Compile time versus run time for `blanchard_arm_gov.Rmod`

\

The best compile time is always achieved when compiling the model just
to R code and using automatic differentiation (so no compile time
symbolic derivatives), about 1.1 seconds for `rbc.Rmod` and 2.2 seconds
for `blanchard_arm_gov.Rmod`. However, this combination then takes the
longest to run a model: 3.0 and 64.4 seconds, respectively. The default
option is to compile to R code and use symbolic differentiation. In this
case, median compile times are 1.1 and 2.6 seconds, respectively, while
median run times are 0.26 and 5.97 seconds. On the other end of the
spectrum we have the combination where we compile to C++ and use
compile-time symbolic differentiation. Including the time needed to
compile the C++ code, compilation takes between 18 and 19 seconds
(irrespective of the model and whether symbolic or automatic
differentiation is used). Now run times are orders of magnitude faster:
slightly below 30 milliseconds (`rbc.Rmod`) and 0.26 seconds
(`blanchard_arm_gov.Rmod`). Note that using automatic differentiation
instead of symbolic differentiation has a much smaller penalty in the
C++ compared to the R implementation. Using pre-compiled code
significantly cuts compilation times while run times suffer only
mildly[^1].

## More Useful Tips

**Run
[`precompile()`](https://rmodpkg.github.io/Rmoddocs/reference/precompile.md)
first.** It is the easiest way to cut compile times for C++ models.

1.  Run
    [`precompile()`](https://rmodpkg.github.io/Rmoddocs/reference/precompile.md)
    to pre-compile the `RcppEigen` header file and compile a static C++
    library of the non-model-specific routines. After that Rmod will
    only compile the model-specific code to C++ and link against the
    previously created library. The pre-compilation of the `RcppEigen`
    header file saves the parsing results of the C++ compiler to disk,
    which can save time for large header files that are repeatedly
    compiled.
2.  Use `ccache`. The best way is to edit `.R/Makevars` (or
    `.R/Makevars.win` on Windows), define `CCACHE=ccache` and add it in
    front of all compilers, e.g. `CXX=$(CCACHE) g++`. Further, to have
    `ccache` work nicely with pre-compiled headers, one should run once:

&nbsp;

    ccache --set-config=sloppiness=pch_defines,time_macros

Use `ccache --set-config=sloppiness=include_file_ctime` to restore the
original setting. To show the current settings use `ccache -p` (stored
in `~/.ccache/ccache.conf`).[^2] 3. Compile in parallel. Again, edit
`.R/Makevars` and add `MAKE=make -j7`[^3], for example, to use 7
threads. A more robust alternative is to add `MAKEFLAGS = "-j7"` to
`.Renviron`. 4. Do not deactivate caching derivatives via the
`use_cache` argument in
[`compileRmod()`](https://rmodpkg.github.io/Rmoddocs/reference/compileRmod.md).
Caching significantly reduces compile times.

[^1]: Run times are slightly slower when using precompiled code as data
    access has to be routed through an additional pointer redirection
    (pimpl idiom).

[^2]: It might be a good idea to also add `include_file_ctime` as a
    sloppiness parameter. See
    [here](https://dirk.eddelbuettel.com/blog/2017/11/27/).

[^3]: This will spawn 7 compiler calls at the same time. Given that each
    call can easily use up to 1 GiB of RAM, having at least 8 GiB of RAM
    is advisable.
