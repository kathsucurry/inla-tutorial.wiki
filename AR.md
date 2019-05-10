# What is Autocorrelation (AR)?

AR **exists** when the *error terms are correlated*; we should always consider the possibility when we are dealing with **time-series data**.

# How to test the existence of AR?

- Examine the least squares residuals --> but can be subjective
- Run a formal hypothesis test
  
  There are two tests available: the Durbin-Watson test and a Lagrange multiplier test, which we will not cover here. This [lecture note](https://mcs.utm.utoronto.ca/~nosedal/sta457/ar1-and-ar2.pdf) by University of Toronto provides a clear explanation on Durbin-Watson test.

# First-Order Autoregressive Model - AR(1)

AR(1) is the most common framework to model AR. In this model, `e_t` depends on its lagged value `e_t-1` and another random component `w_t` that is uncorrelated over time with zero mean and constant variance.

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_ar.PNG" height="80">
</p>

where `ρ` denotes the correlation between the error terms. `ρ` = 0 if autocorrelation does not exist and `e_t` is a random and independent error term.