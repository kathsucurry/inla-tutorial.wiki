# ARIMA, a Japanese restaurant?

Nope! The ARIMA we will be talking about is a type of statistical model for *time series* data and is short for **Autoregressive Integrated Moving Average**. A Japanese restaurant with that name does exist in Hong Kong, though~

From the name itself, we can derive its 3 main components:
1. [Autoregressive - AR(p)](#autoregressive---arp)
2. [Integrated - I(d)](#integrated---id)
3. [Moving Average - MA(q)](#moving-average---maq)

## Autoregressive - AR(p)

In an autoregressive model is used when a value from a time series data is regressed from 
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

## Integrated - I(d)

## Moving Average - MA(q)