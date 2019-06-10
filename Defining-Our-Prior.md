Recall that in Bayesian regression, we need to specify:
- a suitable **probability distribution** for the *observations*,
- the type of **relationship** between predictors `x` and `y`, and
- [Bayesian specific] the **prior distribution** for the *regression coefficients* and other parameters (e.g., outcome variance)

Here, we are going to discuss further how we can define the prior distribution using the `INLA` package:
- [Let's start with a normal linear regression first](#lets-start-with-a-normal-linear-regression-first)
- [What if we don't define the prior at all?](#what-if-we-dont-define-the-prior-at-all)
- [How to define our prior distributions?](#how-to-define-our-prior-distributions)

## Let's start with a normal linear regression first



## What if we don't define the prior at all?

If we don't define the prior when calling `inla()` function, by default, a **vague** prior will be assumed, which is used to approximate a **noninformative** prior which contains minimal information.

*Wait, what is a noninformative prior?*

When we don't have adequate information on the parameters of our study, we would like the data to *speak for themselves* - this is where we use a noninformative prior (or we can also call it an *objective* prior).



## How to define our prior distributions?