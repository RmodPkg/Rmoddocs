# Quick Crash Course in Dynamic Programming

**TODO: review the whole vignette draft** - both infinite and finite
horizon problems should first be introduced more abstractly (instead
directly using a Ramsey model)

## Introduction

Dynamic programming is a powerful method for solving sequential decision
problems under constraints. In economics, it provides the foundation for
analyzing intertemporal optimization problems where agents make
decisions over time, taking into account how current choices affect
future opportunities.

The core idea is based on **Bellman’s principle of optimality**: an
optimal policy has the property that whatever the initial state and
decision, the remaining decisions must constitute an optimal policy with
regard to the state resulting from the first decision. This principle
allows us to break down complex multi-period problems into simpler
recursive relationships.

Dynamic programming problems in economics typically fall into two
categories: **infinite horizon** problems, where the planning horizon
extends indefinitely (common in growth models and asset pricing), and
**finite horizon** problems, where optimization occurs over a
predetermined time span (lifecycle models, project evaluation, or
resource depletion problems).

In this primer, we focus on the mechanics of setting up and solving
these problems: how to formulate the Bellman equation, derive
first-order conditions (FOCs), and apply the envelope theorem to obtain
implementable equilibrium conditions. These are precisely the conditions
that solvers like Rmod require as inputs.

## Infinite Horizon Problems

### The Framework

Consider a representative agent with instantaneous utility function
\\u(C_t, L_t)\\ who maximizes discounted lifetime utility:

\\ \max\_{\\C_t, L_t\\\_{t=0}^{\infty}} \sum\_{t=0}^{\infty} \beta^t
u(C_t, L_t) \\

subject to the resource constraint

\\ K\_{t+1} = f(K_t, L_t) + (1-\delta)K_t - C_t, \\

where \\C_t\\ is consumption, \\L_t\\ is labor supply, \\K_t\\ is
capital, \\f(\cdot)\\ is a production function, \\\delta\\ is the
depreciation rate, and \\\beta \in (0,1)\\ is the discount factor. The
initial capital stock \\K_0\\ is given.

### The Bellman Equation

We can rewrite this problem recursively using the value function
\\V(K_t)\\, which represents the maximum attainable utility starting
from state \\K_t\\:

\\ V(K_t) = \max\_{C_t, L_t, K\_{t+1}} \left\\ u(C_t, L_t) + \beta
V(K\_{t+1}) \right\\ \\

subject to

\\ K\_{t+1} = f(K_t, L_t) + (1-\delta)K_t - C_t. \\

The value function satisfies the Bellman equation, transforming an
infinite-dimensional optimization problem into a functional equation.
The state variable \\K_t\\ summarizes all relevant information about the
past, and the control variables \\C_t\\ and \\L_t\\ are chosen optimally
given the current state.

### Deriving First-Order Conditions

To derive the optimality conditions, we substitute the constraint into
the objective to eliminate \\K\_{t+1}\\:

\\ V(K_t) = \max\_{C_t, L_t} \left\\ u(C_t, L_t) + \beta V(f(K_t, L_t) +
(1-\delta)K_t - C_t) \right\\. \\

#### First-Order Condition for Consumption

Differentiating with respect to \\C_t\\:

\\ u_C(C_t, L_t) = \beta V'(K\_{t+1}), \\

where \\u_C\\ denotes the partial derivative of \\u\\ with respect to
\\C\\, and \\V'\\ denotes the derivative of the value function with
respect to its argument. This condition states that the marginal utility
of consumption today must equal the discounted marginal value of capital
tomorrow.

#### First-Order Condition for Labor

Differentiating with respect to \\L_t\\:

\\ u_L(C_t, L_t) + \beta V'(K\_{t+1}) f_L(K_t, L_t) = 0, \\

which simplifies to

\\ -\frac{u_L(C_t, L_t)}{u_C(C_t, L_t)} = f_L(K_t, L_t). \\

This is the **intratemporal** (static) optimality condition: the
marginal rate of substitution between leisure and consumption must equal
the marginal product of labor. This condition holds within each period.

### The Envelope Condition

To close the system, we apply the envelope theorem. Differentiating the
Bellman equation with respect to \\K_t\\:

\\ V'(K_t) = \beta V'(K\_{t+1}) \left\[ f_K(K_t, L_t) + (1-\delta)
\right\]. \\

This is the envelope condition, which characterizes how the value
function changes with the state variable.

### The Euler Equation

Combining the FOC for consumption at time \\t\\ with the envelope
condition evaluated at time \\t+1\\:

From the consumption FOC at \\t\\: \\u_C(C_t, L_t) = \beta
V'(K\_{t+1})\\

From the envelope condition at \\t+1\\: \\V'(K\_{t+1}) = \beta
V'(K\_{t+2}) \left\[ f_K(K\_{t+1}, L\_{t+1}) + (1-\delta) \right\]\\

Substituting the consumption FOC at \\t+1\\, \\u_C(C\_{t+1}, L\_{t+1}) =
\beta V'(K\_{t+2})\\, into the envelope condition:

\\ V'(K\_{t+1}) = u_C(C\_{t+1}, L\_{t+1}) \left\[ f_K(K\_{t+1},
L\_{t+1}) + (1-\delta) \right\]. \\

Finally, substituting this back into the original consumption FOC:

\\ u_C(C_t, L_t) = \beta u_C(C\_{t+1}, L\_{t+1}) \left\[ f_K(K\_{t+1},
L\_{t+1}) + (1-\delta) \right\]. \\

This is the **Euler equation**, the intertemporal optimality condition.
It equates the marginal cost of foregone consumption today with the
discounted marginal benefit of increased consumption tomorrow.

### Example: Simple Ramsey Model with Labor

Consider a social planner maximizing utility with the following
specifications:

**Production Function:** \\ Y_t = A_t K_t^\alpha L_t^{1-\alpha}, \quad
\alpha \in (0,1) \\

**Utility Function:** \\ u(C_t, L_t) = \begin{cases} \ln(C_t) - \psi
\frac{L_t^{1+\sigma_L}}{1+\sigma_L} & \text{if } \sigma_C = 1 \\
\frac{C_t^{1-1/\sigma_C}-1}{1-1/\sigma_C} - \psi
\frac{L_t^{1+\sigma_L}}{1+\sigma_L} & \text{otherwise} \end{cases} \\

where \\A_t\\ is total factor productivity (TFP), \\\alpha\\ is the
capital share, \\\psi\\ governs labor disutility, \\\sigma_C\\ is the
elasticity of intertemporal substitution, and \\\sigma_L\\ is the
inverse Frisch elasticity of labor supply.

**Resource Constraint:** \\ K\_{t+1} = Y_t - C_t + (1-\delta)K_t \\

#### Deriving the Optimality Conditions

**Static Labor Choice:**

The intratemporal condition for labor becomes:

\\ -\frac{u_L(C_t, L_t)}{u_C(C_t, L_t)} = Y_L(A_t, K_t, L_t), \\

where \\Y_L = \frac{\partial Y}{\partial L} = (1-\alpha) A_t K_t^\alpha
L_t^{-\alpha}\\ is the marginal product of labor.

With our utility specification (assuming \\\sigma_C = 1\\ for
simplicity):

\\ u_C(C_t, L_t) = \frac{1}{C_t}, \quad u_L(C_t, L_t) = -\psi
L_t^{\sigma_L} \\

Therefore:

\\ -\frac{-\psi L_t^{\sigma_L}}{1/C_t} = (1-\alpha) A_t K_t^\alpha
L_t^{-\alpha} \\

\\ \psi C_t L_t^{\sigma_L} = (1-\alpha) A_t K_t^\alpha L_t^{-\alpha} \\

or equivalently:

\\ -\frac{u_L(C_t, L_t)}{u_C(C_t, L_t)} = Y_L(A_t, K_t, L_t). \\

**Dynamic Euler Equation:**

The intertemporal condition becomes:

\\ \frac{u_C(C_t, L_t)}{u_C(C\_{t+1}, L\_{t+1})} = \beta \left\[
Y_K(A\_{t+1}, K\_{t+1}, L\_{t+1}) + 1 - \delta \right\], \\

where \\Y_K = \frac{\partial Y}{\partial K} = \alpha A\_{t+1}
K\_{t+1}^{\alpha-1} L\_{t+1}^{1-\alpha}\\.

With log utility in consumption (\\\sigma_C = 1\\):

\\ \frac{C\_{t+1}}{C_t} = \beta \left\[ \alpha A\_{t+1}
K\_{t+1}^{\alpha-1} L\_{t+1}^{1-\alpha} + 1 - \delta \right\]. \\

#### Implementing in Rmod

These three equations—the labor FOC, the Euler equation, and the capital
accumulation constraint—constitute the equilibrium conditions of the
model. These are the equations required for implementation in Rmod:

``` r
model:
  # Static labor choice: -U_L/U_C = Y_L
  L: -U_L[tt]/U_C[tt] = Y_L[tt]

  # Euler equation: U_C[t]/U_C[t+1] = β(Y_K[t+1] + 1 - δ)
  Cons: U_C[tt]/U_C[tt+1] = betta*(Y_K[tt+1] + 1 - delta)

  # Capital accumulation (predetermined variable)
  K|predet: K[tt+1] = Y[tt] - Cons[tt] + (1-delta)*K[tt]

func:
  # Production function and its derivatives
  Y   = function(TFP, K, L) TFP * K^alpha * L^(1-alpha)
  Y_L = partial(Y, L)
  Y_K = partial(Y, K)

  # Utility function and its derivatives
  U   = function(Cons, L) {
    ( if (sigC == 1) log(Cons) 
      else (Cons^(1-1/sigC)-1)/(1-1/sigC) ) - psi*L^(1+sigL)/(1+sigL)
  }
  U_C = partial(U, Cons)
  U_L = partial(U, L)

preproc:
  # Expand function calls for different time periods
  U@x@s = U@x(Cons@s, L@s) | @s = 0, [tt], [tt+1] | @x = , _C, _L
  Y@x@s = Y@x(TFP@s, K@s, L@s) | @s = 0, [tt], [tt+1] | @x = , _K, _L

calib:
  betta = 0.99   # Discount factor
  sigC  = 0.8    # EIS parameter  
  sigL  = 1.2    # Inverse Frisch elasticity
  alpha = 0.35   # Capital share

  # Implicit calibration
  delta: delta = 0.2*Y0/K0  # Depreciation rate from investment share
  psi:   L0 = 0.7           # Labor disutility to target L = 0.7
  TFP0:  Y0 = 1.0           # Normalize TFP for Y = 1
```

The `model` block contains the three equilibrium conditions. The `func`
block defines the production and utility functions along with their
partial derivatives. The `preproc` block uses Rmod’s preprocessor to
expand function calls across different time periods, and the `calib`
block sets parameter values.

## Finite Horizon Problems

### The Framework

Finite horizon problems differ from infinite horizon problems in that
optimization occurs over a fixed number of periods \\T\\. The agent must
account for the finite nature of the problem, which introduces terminal
conditions that can significantly affect behavior.

Consider an agent who starts with an initial endowment \\K_0 \> 0\\ and
must choose consumption over periods \\t = 0, 1, \ldots, T-1\\ to
maximize:

\\ \sum\_{t=0}^{T-1} \beta^t u(C_t) \\

subject to the constraint that the resource is depleted over time:

\\ K\_{t+1} = K_t - C_t, \quad t = 0, 1, \ldots, T-1 \\

with \\C_t \geq 0\\ and \\K_t \geq 0\\ for all \\t\\, and a terminal
condition \\K_T \geq 0\\.

This is the classic **cake-eating problem**: an agent must optimally
consume a fixed resource (the “cake”) over time with no production or
savings technology.

### The Finite Horizon Bellman Equation

Unlike the infinite horizon case, the value function now depends
explicitly on time because the problem is non-stationary. We define the
value function \\V_t(K_t)\\ as the maximum utility attainable from
period \\t\\ onward, starting with capital stock \\K_t\\:

\\ V_t(K_t) = \max\_{C_t, K\_{t+1}} \left\\ u(C_t) + \beta
V\_{t+1}(K\_{t+1}) \right\\ \\

subject to

\\ K\_{t+1} = K_t - C_t, \quad C_t \geq 0, \quad K\_{t+1} \geq 0 \\

for \\t = 0, 1, \ldots, T-1\\.

#### Terminal Condition

The key difference from the infinite horizon case is the terminal
condition. At the final period, we specify:

\\ V_T(K_T) = 0 \quad \text{for all } K_T \geq 0. \\

This boundary condition states that any remaining capital at time \\T\\
has no value, which, combined with the assumption of no satiation in
utility (\\u'(C) \> 0\\ for all \\C\\), ensures that the optimal
solution involves complete depletion: \\K_T^\* = 0\\.

### Backward Induction

Finite horizon problems are solved by **backward induction**: we start
from the terminal period and work backward. This is fundamentally
different from infinite horizon problems where we look for stationary
solutions or balanced growth paths.

**Period \\T-1\\ (Last Decision Period):**

The agent knows that any capital not consumed in period \\T-1\\ will be
worthless at \\T\\. Therefore:

\\ V\_{T-1}(K\_{T-1}) = \max\_{C\_{T-1}} \left\\ u(C\_{T-1}) + \beta
V_T(K\_{T-1} - C\_{T-1}) \right\\ = \max\_{C\_{T-1}} u(C\_{T-1}) \\

subject to \\0 \leq C\_{T-1} \leq K\_{T-1}\\.

The optimal choice is \\C\_{T-1}^\* = K\_{T-1}\\ (consume everything),
giving \\V\_{T-1}(K\_{T-1}) = u(K\_{T-1})\\.

**Period \\T-2\\:**

Now the agent trades off consumption today against the option value of
consuming tomorrow:

\\ V\_{T-2}(K\_{T-2}) = \max\_{C\_{T-2}} \left\\ u(C\_{T-2}) + \beta
u(K\_{T-2} - C\_{T-2}) \right\\. \\

And so on, working backward to period \\0\\.

### First-Order and Envelope Conditions

For interior solutions (assuming \\C_t^\* \> 0\\ and \\K\_{t+1}^\* \>
0\\), the first-order condition with respect to \\C_t\\ is:

\\ u'(C_t) = \beta V'\_{t+1}(K\_{t+1}). \\

The envelope condition, obtained by differentiating \\V_t(K_t)\\ with
respect to \\K_t\\, is:

\\ V'\_t(K_t) = u'(C_t). \\

Note that unlike the infinite horizon case, there is no return to
capital, so the envelope condition simply reflects that the marginal
value of wealth equals the marginal utility of consumption.

Combining these two conditions by substituting the envelope condition at
\\t+1\\ into the FOC:

\\ u'(C_t) = \beta u'(C\_{t+1}). \\

This is the **consumption Euler equation** for the cake-eating problem.

### Example: Cake-Eating with CRRA Utility

Suppose the utility function exhibits constant relative risk aversion
(CRRA):

\\ u(C) = \frac{C^{1-\sigma}}{1-\sigma}, \quad \sigma \> 0, \\ \sigma
\neq 1 \\

where \\\sigma\\ is the coefficient of relative risk aversion (the
inverse of the elasticity of intertemporal substitution).

The marginal utility is:

\\ u'(C) = C^{-\sigma}. \\

#### Deriving the Consumption Path

Substituting into the Euler equation:

\\ C_t^{-\sigma} = \beta C\_{t+1}^{-\sigma} \\

\\ C\_{t+1} = \beta^{1/\sigma} C_t. \\

This shows that consumption grows (declines) at a constant rate
depending on whether \\\beta^{1/\sigma}\\ is greater (less) than one.

**Case 1: \\\beta^{1/\sigma} \< 1\\ (Impatience Dominates)**

If \\\sigma \> 1\\ and \\\beta\\ is not too large, consumption declines
over time. The agent front-loads consumption due to impatience.

**Case 2: \\\beta^{1/\sigma} \> 1\\ (Patience Dominates)**

If \\\sigma \< 1\\ and \\\beta\\ is large, consumption increases over
time. The agent back-loads consumption due to strong intertemporal
substitution.

**Case 3: \\\beta^{1/\sigma} = 1\\ (Balanced)**

Consumption is constant over time: \\C_t = C_0\\ for all \\t\\.

#### Solving for the Initial Consumption

The consumption path is fully characterized once we determine \\C_0\\.
Using the resource constraint and the terminal condition \\K_T = 0\\:

Starting with \\K_0\\ and repeatedly applying \\K\_{t+1} = K_t - C_t\\:

\\ K_T = K_0 - \sum\_{t=0}^{T-1} C_t = 0. \\

With \\C_t = \beta^{t/\sigma} C_0\\:

\\ \sum\_{t=0}^{T-1} C_t = C_0 \sum\_{t=0}^{T-1} \beta^{t/\sigma} = C_0
\frac{1 - \beta^{T/\sigma}}{1 - \beta^{1/\sigma}} = K_0. \\

Therefore:

\\ C_0 = K_0 \frac{1 - \beta^{1/\sigma}}{1 - \beta^{T/\sigma}}. \\

This initial consumption level, combined with the growth rule \\C\_{t+1}
= \beta^{1/\sigma} C_t\\, gives the complete consumption path.

#### Special Case: Log Utility (\\\sigma = 1\\)

With log utility, \\u(C) = \ln(C)\\, the Euler equation becomes:

\\ \frac{1}{C_t} = \beta \frac{1}{C\_{t+1}} \\

\\ C\_{t+1} = \beta C_t. \\

The resource constraint gives:

\\ K_0 = C_0 \sum\_{t=0}^{T-1} \beta^t = C_0 \frac{1 - \beta^T}{1 -
\beta}. \\

Therefore:

\\ C_0 = K_0 \frac{1 - \beta}{1 - \beta^T}. \\

For large \\T\\, as \\\beta^T \to 0\\:

\\ C_0 \approx K_0 (1 - \beta), \\

which is the permanent income rule: consume the annuity value of the
initial wealth.

### Key Differences from Infinite Horizon

1.  **Time-Dependence:** The value function \\V_t(K_t)\\ depends
    explicitly on time, making the problem non-stationary.

2.  **Terminal Conditions:** The boundary condition \\V_T(K_T)\\ is
    crucial and directly affects the solution through backward
    induction.

3.  **Solution Method:** Backward induction starting from the terminal
    period, rather than looking for steady states or balanced growth
    paths.

4.  **Transversality Condition:** In infinite horizon problems, the
    transversality condition \\\lim\_{t \to \infty} \beta^t V'(K_t) K_t
    = 0\\ ensures that the agent does not over-accumulate or
    under-accumulate assets asymptotically. In finite horizon problems,
    this is replaced by the explicit terminal condition.

5.  **Computational Approach:** Finite horizon problems can be solved
    period-by-period backward, while infinite horizon problems typically
    require iterative methods or shooting algorithms to find the entire
    transition path simultaneously.

## Summary

Dynamic programming provides a systematic framework for analyzing
intertemporal optimization problems in economics. The key steps are:

1.  **Formulate the Bellman equation:** Express the problem recursively
    in terms of state and control variables.

2.  **Derive first-order conditions:** Differentiate with respect to
    control variables to obtain optimality conditions.

3.  **Apply the envelope theorem:** Characterize how the value function
    changes with the state variable.

4.  **Combine conditions:** Eliminate the value function to obtain
    implementable equilibrium conditions (Euler equations).

For **infinite horizon** problems, we seek stationary solutions or
balanced growth paths and verify transversality conditions. The Ramsey
model illustrates how both static (labor choice) and dynamic (savings)
decisions interact.

For **finite horizon** problems, we use backward induction from explicit
terminal conditions. The cake-eating problem demonstrates how the finite
horizon and terminal condition fundamentally affect optimal behavior.

In both cases, the resulting first-order conditions and constraints are
the equations required by numerical solvers like Rmod. Understanding the
economic structure behind these conditions helps in correctly specifying
models and interpreting results.
