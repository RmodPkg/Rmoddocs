# The Calibration System Partitioning Algorithm (CSPA)

[📄 Download this article as
PDF](https://rmodpkg.github.io/Rmoddocs/pdfs/web_calib_part_pdf.pdf)

## Introduction

Calibrating a model can be hard. This often comes as a surprise to
beginners. After all, the calibration system is a system at only one
point in time and therefore considerably smaller than the system
representing the dynamic evolution of a model. The key difference is
that we lack reasonable starting guesses for the unknowns of the
calibration system, while using calibration values - once retrieved - as
starting guesses for the unknowns of the dynamic system typically works
quite well. It is hard to provide general robust methods for solving for
calibration values in toolboxes for generic model solving. A typical
approach is to treat the calibration system as a single system of
non-linear equations and to use a ‘Newton’s method’-type algorithm to
try and solve the system in one shot. However, this normally requires
starting guesses that are very close to the solution to work.

This approach deviates significantly from how researchers usually tackle
calibration if they have to do it manually, where they might set
calibration targets and then sequentially work through the equation
system step by step, inserting a result into the next equation and so
on. The ‘calibration system partitioning algorithm’ is meant to mimic
researchers’ manual approach and generalize it such that it can be
automated and implemented in a generic model solving toolbox.

## How does the CSPA work?

The key idea is to partition the calibration system into subsystems that
can be solved sequentially. This reduces the sizes of the subsystems and
provides better starting guesses for the subsequent subsystems or
blocks. Though this might slightly increase run-time compared to solving
a whole system in one shot, it dramatically improves robustness. The
robustness of the algorithm greatly benefits from setting calibration
targets. This means that we partly invert the system by assuming that
the calibration value of the endogenous variable is fixed and instead we
look for the parameter value that replicates this instead of the other
way around.[^1] Using calibration targets will make the system more
sequential and the algorithm can partition it into more blocks, thereby
increasing robustness and decreasing reliance on good starting guesses.

The problem of partitioning the calibration system resembles that of
scheduling tasks: Which equations depend on the result from other
equations? Which equations can be solved independently (and therefore
potentially in parallel) conditional on other equations being solved
already? The CSPA is therefore grounded in graph theory. We group
endogenous variables and equations to form pairs. Each equation-variable
pair represents a node in a directed graph that represents which nodes
are requirements for other nodes. The key step is to find the strongly
connected components (SCC) of the graph.

### Strongly connected components (SCC)

A strongly connected component is the largest subset of nodes that are
strongly connected, that means each node in this subset can be reached
from any other node in the same subset. So the key property is mutual
reachability, which also guarantees that the partition into SCC is
unambiguous and unique. Each SCC contains the equation-variable pairs
that have to be solved together. Therefore each SCC represents a
calibration partition block. The worst case is when the whole graph
consists of just a single SCC, as depicted in Example 1.

![Example 1 graph
plot](web_calib_part_files/figure-html/unnamed-chunk-3-1.png)

There is no way of splitting the problem into sub-problems. All nodes
have to be computed simultaneously. In contrast, in a similar graph
where C does not depend on D and F does not depend on G, the graph
consists of three SCC. Example 2 shows this graph and highlights
different SCC with different colors.

![Example 2 graph
plot](web_calib_part_files/figure-html/unnamed-chunk-4-1.png)

The graph is partitioned into three blocks: {A, B, C}, {D, E, F}, {G}.
The order in which the blocks have to be solved in this simple example
is: {A, B, C} \\\rightarrow\\ {D, E, F} \\\rightarrow\\ {G}. One can
think of the three blocks as three nodes (“supernodes”) forming a new
graph (“condensation graph”). This graph is guaranteed to be acyclic.
Applying a topological sort on the condensation graph reveals the order
in which the blocks have to be solved. In contrast to the partition of
the original graph into SCC, the topological sort is not guaranteed to
be unique. There may exist different sorts. This gives rise to
potentially solving blocks in parallel as illustrated in Example 3.

![Example 3 graph
plot](web_calib_part_files/figure-html/unnamed-chunk-5-1.png)

The graph consists of 6 SCC or blocks. Now there exist 3! = 6 possible
topological sorts, as the order of {C}, {D}, {E} is arbitrary. This
reveals that these three SCCs could be computed in parallel. The graph
can therefore be split into three levels: level 1: {A, B}, level 2: {C},
{D}, {E}, and level 3: {F, G}. Each level depends on the previous level,
but within each level all SCC can be computed in any order or even in
parallel.

Having retrieved the SCC of the graph, the topological sort and the
level assignment, the remaining part of the algorithm is related to
splitting the calibration equation system accordingly and ensuring that
already computed variables are treated like known parameters in the
following blocks.

### The Assignment Problem

So far, we have taken the existence of the equation-variable pairs as
given. The relationship between variables (or unknowns) and equations is
best described using a binary \\n\\ times \\n\\ matrix \\J\\. Let the
columns represent the variables \\x_1, \dots, x_n\\ and the rows the
equations that we also name \\x_1, \dots, x_n\\. An element \\j\_{i,l} =
1\\ means that variable \\x_i\\ appears in the equation labeled \\x_l\\.
The matrix \\J\\ can be easily constructed, especially if a symbolic
Jacobian matrix of the equation system has already been computed and one
only sets every non-zero element to 1. However, we have to make sure
that a variable also appears in the corresponding equation, so that the
diagonal of \\J\\ contains only ones. We therefore have to reshuffle the
rows first such that this condition is fulfilled. This can be a
non-trivial problem also known as “Assignment Problem”. A robust way is
to use the Hungarian algorithm that solves this as a cost-minimization
problem. The resulting binary matrix can then be used to construct the
graph of the system.

## Implementations

We now present implementations of the described core elements of the
CSPA for the languages: R, Julia, Python, and MATLAB. On top of these
core elements, one has to dynamically generate the system of functions
for each partition of the original system that can be passed
sequentially to a root-finding algorithm. Note that the partitioning of
the calibration system has to be done only once when a model is compiled
and not every time a model is run. Existing implementations of the
SCC-finding algorithm and the Hungarian algorithm to solve the
Assignment Problem are available for all the mentioned languages.
SCC-finding is usually tackled using Kosaraju’s algorithm, which has
linear run-time (\\O(n)\\). The Hungarian algorithm has polynomial
run-time (\\O(n^2\log(n))\\) but still runs reasonably fast for
large-scale problems.[^2]

### R/Rmod

Rmod uses the `clue` package for the Hungarian assignment and `igraph`
to convert the binary matrix \\J\\ into topologically sorted SCCs:

``` r

library(igraph)  

# Create a simple example binary matrix
vars = c("Cons0", "K0", "delta", "psi")

J = matrix(c(0, 1, 1, 0,
             1, 1, 1, 0,
             1, 1, 0, 1,
             0, 1, 1, 0), 4, 4, byrow = TRUE)

colnames(J) = vars

# Hungarian assignment
A = J
A[which(J == 0)] = 1e6
assignment = order(clue::solve_LSAP(A))
A = t(as.matrix(J[assignment, ]))
colnames(A) = vars

if (any(diag(A) != 1)) stop("Hungarian assignment failed!")

diag(A) = 0

# Convert given binary matrix A into graph
g  = graph_from_adjacency_matrix(A)

# Optional plot
plot(g)

# Compute SCC
scc = components(g, mode = "strong")

# Topological ordering of SCC-blocks
scc_graph  = simplify(contract(g, scc$membership))
scc_levels = group_by_level(scc_graph)
scc_order  = V(scc_graph)[order(scc_levels)]
```

In addition, Rmod allows eliminating all explicitly solvable variables
by running `compileRmod(..., calib_elim_explicit = TRUE)`. This can
remove some additional edges from the dependency graph and allow for an
even higher number of partitions. In practice, the advantage of an even
higher number of partitions is often outweighed by the cost of more
complicated algebraic terms, which is why this option is deactivated by
default in Rmod.

### Julia

With Julia one can use the `Hungarian.jl` and the `Graphs.jl` packages
to implement these steps:

``` julia
using Graphs
using GraphPlot
using Hungarian
using LinearAlgebra

# Create a simple example binary matrix
J = [0 1 1 0;
     1 1 1 0;
     1 1 0 1;
     0 1 1 0]

vars = ["Cons0", "K0", "delta", "psi"]

# Hungarian assignment
A = copy(J)
A[J .== 0] .= 1e6
assignment = hungarian(A)
A = transpose(J[assignment, :])
A[diagind(A)] .= 0

# Convert given binary matrix A into graph
g = SimpleDiGraph(A)

# Optional plot
gplot(g, nodelabel = vars)

# Compute SCC
scc = strongly_connected_components(g)
scc_graph = condensation(g)

# Topological ordering of SCC-blocks
scc_order = topological_sort(scc_graph)
```

### Python

Using `linear_sum_assignment` from `scipy.optimize` and `networkx` in
Python lets us implement the steps as follows:

``` python
import numpy as np
import networkx as nx
from scipy.optimize import linear_sum_assignment

# Create a simple example binary matrix
J = np.array([
    [0, 1, 1, 0],
    [1, 1, 1, 0],
    [1, 1, 0, 1],
    [0, 1, 1, 0]
])

vars = ["Cons0", "K0", "delta", "psi"]

# Hungarian assignment
A = J.copy()
A[A == 0] = 1e6
_, assignment = linear_sum_assignment(A)
A = J[assignment, :].T
np.fill_diagonal(A, 0)

# Convert given binary matrix A into graph
g = nx.relabel_nodes(nx.from_numpy_array(A, create_using = nx.DiGraph),
                     dict(zip(range(len(vars)), vars)))

# Optional plot
nx.draw(g, nx.spring_layout(g, seed = 1),
        with_labels = True, node_size = 1500)

# Compute SCC
scc = list(nx.strongly_connected_components(g))
scc_graph = nx.condensation(g)

# Topological order of SCC-blocks
scc_order = list(nx.topological_sort(scc_graph))
```

### MATLAB

MATLAB has most of the functionality built in. The condensation of the
SCC graph has to be done manually though.

``` octave
% Create a simple example binary matrix
J = [0 1 1 0;
     1 1 1 0;
     1 1 0 1;
     0 1 1 0];

vars = {'Cons0', 'K0', 'delta', 'psi'};

% Hungarian assignment
A = J;
A(J == 0) = 1e6;
assignment = matchpairs(A, 1e10, 'min');
assignment(:, 2) = [];
A = J(assignment, :)';
A = A .* ~eye(size(A));

% Convert given binary matrix A into graph
g = digraph(A);

% Optional plot
plot(digraph(A, vars))

% Compute SCC
bin = conncomp(g, 'Type', 'strong');

% Build condensed graph manually
numSCC = max(bin);
scc_adj = zeros(numSCC);

for i = 1:numedges(g)
    s = bin(g.Edges.EndNodes(i, 1));
    t = bin(g.Edges.EndNodes(i, 2));
    if s ~= t
        scc_adj(s, t) = 1;
    end
end

scc_graph = digraph(scc_adj);

% Topological order of SCC-blocks
scc_order = toposort(scc_graph);
```

## Practical tips for Rmod

In Rmod, we can plot the graph of the calibration system by calling the
[`plot()`](https://rdrr.io/r/graphics/plot.default.html) function on the
`Rmodobj` object.

``` r

mymodel = compileRmod("rbc_given_psi.Rmod", run = "no_load", verbose = FALSE)
plot(mymodel, vertex.size = 50)
```

![rbc_given_psi.Rmod graph
plot](web_calib_part_files/figure-html/unnamed-chunk-10-1.png)

**Use `compileRmod(..., calib_blocks = FALSE)` to skip the
partitioning** of the calibration system. By default, Rmod splits it
into as many blocks as possible.

Calling [`summary()`](https://rdrr.io/r/base/summary.html) on the
`Rmodobj` reveals the number of calibration blocks, in this case only
one.

``` r

summary(mymodel)
#> Summary of rbc_given_psi compiled from
#>   /tmp/RtmpSJvWZ6/temp_libpath2b0cc58f9f8f7/Rmod/examples/rbc_given_psi.Rmod
#> 
#> # of equations: 3
#> # of endogenous variables: 3 (of which predetermined:
#>   1)
#> # of exogenous variables: 1
#> # of parameters: 6
#> # of user functions: 6
#> # of calibration equations: 5
#> # of calibration blocks: 1
#> The model is dynamic. Run calib() for information on
#>   the system's dynamics.
```

We now show how important setting calibration targets can be for the
partitionability of the calibration system. The only difference between
`rbc.Rmod` and `rbc_given_psi.Rmod` is that we replace `psi = 1.4` with
the calibration target `psi: L0 = 0.8`. Instead of fixing `psi`, we say
that we want to set `psi` such that `L0 = 0.8`. The advantage is that
the value of `L0` is now known a priori, which reduces the
interconnectivity of the system equations.

``` r

mymodel2 = compileRmod("rbc.Rmod", run = "no_load", verbose = FALSE)
plot(mymodel2, vertex.size = 50)
```

![rbc.Rmod graph
plot](web_calib_part_files/figure-html/unnamed-chunk-12-1.png)

The calibration can now be partitioned into three blocks.

``` r

summary(mymodel2)
#> Summary of rbc compiled from
#>   /tmp/RtmpSJvWZ6/temp_libpath2b0cc58f9f8f7/Rmod/examples/rbc.Rmod
#> 
#> # of equations: 3
#> # of endogenous variables: 3 (of which predetermined:
#>   1)
#> # of exogenous variables: 1
#> # of parameters: 6
#> # of user functions: 6
#> # of calibration equations: 5
#> # of calibration blocks: 3
#> The model is dynamic. Run calib() for information on
#>   the system's dynamics.
```

The details of the partitioning are stored in `$calib$partinfo`.

``` r

print(mymodel2$calib$partinfo)
#> [[1]]
#> [[1]]$rowind
#> [1] 2 4 5
#> 
#> [[1]]$colind
#>    K0  TFP0 delta 
#>     2     3     4 
#> 
#> [[1]]$level
#> [1] 1
#> 
#> 
#> [[2]]
#> [[2]]$rowind
#> [1] 3
#> 
#> [[2]]$colind
#> Cons0 
#>     1 
#> 
#> [[2]]$level
#> [1] 2
#> 
#> 
#> [[3]]
#> [[3]]$rowind
#> [1] 1
#> 
#> [[3]]$colind
#> psi 
#>   5 
#> 
#> [[3]]$level
#> [1] 3
```

The first list item represents the first block. It uses equations 2, 4,
and 5 of the original calibration system and solves them for variables
`K0`, `TFP0`, and `delta`. The second block then uses equation 3 to
compute `Cons0`, the third block uses equation 1 to compute `psi`.
Remember that one can check the equations of the calibration system
using [`print()`](https://rdrr.io/r/base/print.html):

``` r

print(mymodel2)
#> Rmod model object of model: rbc
#> 
#> 3 equations [mymodel2$model$str]:
#>   Eq. 1: -U_L(Cons[tt], L[tt])/U_C(Cons[tt], L[tt]) - Y_L(TFP[tt],
#>   K[tt], L[tt])
#>   Eq. 2: U_C(Cons[tt], L[tt])/U_C(Cons[tt + 1], L[tt + 1]) - betta
#>   * (Y_K(TFP[tt + 1], K[tt + 1], L[tt + 1]) + 1 - delta)
#>   Eq. 3: K[tt + 1] - (Y(TFP[tt], K[tt], L[tt]) - Cons[tt] + (1 -
#>   delta) * K[tt])
#> 
#> 3 endogenous variables [mymodel2$Rmodctrl$dyncollect$vars]:
#>   K Cons L
#> 
#> 1 exogenous variables [mymodel2$Rmodctrl$dyncollect$exovars]:
#>   TFP
#> 
#> 6 parameters [mymodel2$Rmodctrl$dyncollect$params]:
#>   alpha betta delta psi sigC sigL
#> 
#> 6 user functions [mymodel2$func$callnames]:
#>   Y(TFP, K, L) Y_L(TFP, K, L) Y_K(TFP, K, L) U(Cons, L) U_C(Cons, L) U_L(Cons, L)
#> 
#> 5 calib equations [mymodel2$model$calib_str]:
#>   Calib eq. 1: -(U_L(Cons0, L0)/U_C(Cons0, L0) + Y_L(TFP0, K0, L0))
#>   Calib eq. 2: 1 - betta * (1 + Y_K(TFP0, K0, L0) - delta)
#>   Calib eq. 3: Cons0 + delta * K0 - Y(TFP0, K0, L0)
#>   Calib eq. 4: Y(TFP0, K0, L0) - 1
#>   Calib eq. 5: delta - 0.2 * (Y(TFP0, K0, L0)/K0)
#> 
#> 5 unknowns of calib system [mymodel2$calib$unknowns]:
#>   Cons0 K0 TFP0 delta psi
```

The true benefit from calibration system partitioning usually comes with
increasing complexity of a model. Take for example an implementation of
a small open economy New Keynesian model for Austria (Schuster,
2019)[^3]. Its calibration system contains 82 equations that can be
partitioned into 66 blocks. Calibration does not require any starting
guesses by the user at all and works fine just using the fall-back
starting guess of `0.5` for all 82 unknowns.

``` r

compileRmod("~/Rmods/FISK_NK.Rmod", run = FALSE, verbose = FALSE) |> summary()
#> Summary of FISK_NK.Rmod compiled from ~/Rmods/FISK_NK.Rmod
#> 
#> # of equations:               65
#> # of endogenous variables:    65 (of which predetermined: 3)
#> # of exogenous variables:     16
#> # of parameters:              39
#> # of user functions:          6
#> # of calibration equations:   82
#> # of calibration blocks:      66
#> 
#> The model is dynamic. Run calib() for information on the system's dynamics.
```

``` r

calib(print_info = FALSE, print_vals = FALSE)
#> Solving calibration blocks [66/66]
#> 
#> Calibration successfully found!
```

[^1]: This is also the reason why Rmod makes the explicit distinction
    between calibration and computing a steady state.

[^2]: Solving the Assignment Problem for a \\10^4 \times 10^4\\ matrix
    takes less than 10 seconds in R using the `clue` package.

[^3]: Schuster, P. (2019): “On fiscal multipliers in New Keynesian small
    open economy models”, FISK Office Working Paper No. 6.
