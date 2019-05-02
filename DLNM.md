- How does DLNM work?
- How does DLNM allow both non-linear and delayed effects simultaneously?

If you are trying to figure out the answers for the questions above, you're on the right page!

In order to run the R code in this page, install `dlnm` package and run the code below:
```
library("dlnm")
library("splines")
```
We will use the `chicagoNMMAPS` dataset, a [public dataset](https://www.rdocumentation.org/packages/dlnm/versions/2.3.9/topics/chicagoNMMAPS) provided by R.

# Steps in DLNM
There are 3 main steps in implementing DLNM:
1. For each desired exposure, create a **cross-basis**, a matrix that describes the dependency along the range of the *predictor* and in its *lag dimension* (dlnm's `crossbasis` function)
2. Run the regression function e.g., `glm` and `inla` using the predictors and resulted basis from step 1
3. Compute the predicted effect of each exposure (dlnm's `crosspred` function)

## Step 1: Cross-basis

```
cb1.pm <- crossbasis(chicagoNMMAPS$pm10, lag=15, argvar=list(fun="lin"), arglag=list(fun="poly", degree=5))
summary(cb1.pm)
```

Output:
```
# CROSSBASIS FUNCTIONS
# observations: 5114 
# range: -3.049835 to 356.1768 
# lag period: 0 15 
# total df:  6 
# 
# BASIS FOR VAR:
# fun: lin 
# intercept: FALSE 
# 
# BASIS FOR LAG:
# fun: poly 
# degree: 5 
# scale: 15 
# intercept: TRUE 
```