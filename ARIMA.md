# ARIMA, a Japanese restaurant?

Nope! The ARIMA we will be talking about is a type of statistical model for *time series* data and is short for **Autoregressive Integrated Moving Average**. *A Japanese restaurant with that name does exist in Hong Kong, though~*

From the name itself, we can derive its 3 main components:
1. [Autoregressive `AR(p)`](#autoregressive-arp)
2. [Integrated `I(d)`](#integrated-id)
3. [Moving Average - MA(q)](#moving-average---maq)

## Autoregressive `AR(p)` 

**Autocorrelation** exists when the *error terms are correlated* - a possibility we always need to consider when dealing with **time-series data**. If it does exist, the most common framework we use is the AR model where the predictors consist of the response variables *from the previous time period*. The order `p` represents the number of lags.

For instance, AR(1) can be specified by the equation below. We can see that `e_t` depends on its lagged value `e_t-1` and another random component `w_t` that is uncorrelated over time with zero mean and constant variance.

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_ar.PNG" height="80">
</p>

`ρ` denotes the correlation between the error terms. `ρ` = 0 if autocorrelation does not exist and `e_t` is a random and independent error term.

## Integrated `I(d)`

## Moving Average - MA(q)