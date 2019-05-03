- How does DLNM work?
- How does DLNM allow both non-linear and delayed effects simultaneously?

If you are trying to figure out the answers for the questions above, you're on the right page!

In order to run the R code in this page, install `dlnm` package and run the code below:
```
library("dlnm")
library("splines")
```
We will use the `chicagoNMMAPS` dataset, a [public dataset](https://www.rdocumentation.org/packages/dlnm/versions/2.3.9/topics/chicagoNMMAPS) provided by R. Note that this tutorial will not explain in details each required/optional parameter of the functions in the package. Please run `?[function_name]` to obtain more details.

# Steps in DLNM
There are 3 main steps in implementing DLNM:
1. For each desired exposure, create a **cross-basis**, a matrix that describes the dependency along the range of the *predictor* and in its *lag dimension* (dlnm's `crossbasis` function)
2. Run the regression function e.g., `glm` and `inla` using the predictors and resulted basis from step 1
3. Compute the predicted effect of each exposure (dlnm's `crosspred` function)

## Step 1: Cross-basis

```
# crossbasis function call example on pm10 field
cb1.pm <- crossbasis(chicagoNMMAPS$pm10, lag=3, argvar=list(df=5), arglag=list(fun="strata", breaks=1))
summary(cb1.pm)
```

Output:
```
# CROSSBASIS FUNCTIONS
# observations: 5114 
# range: -3.049835 to 356.1768 
# lag period: 0 3 
# total df:  10 
# 
# BASIS FOR VAR:
# fun: ns 
# knots: 18.87553 26.6083 34.20287 46.09932 
# intercept: FALSE 
# Boundary.knots: -3.049835 356.1768 
# 
# BASIS FOR LAG:
# fun: strata 
# df: 2 
# breaks: 1 
# ref: 1 
# intercept: TRUE 
```

If we look at the summary, we can see 2 bases created: basis for var and basis for lag. Before we proceed to the definition of cross-basis, let's start with i) what basis is and how each basis is created, then ii) how cross-basis works.

### i) Basis

A basis function transforms an original variable into a new set of variables, termed *basis variables*. This is where a non-linearity is added into a predictor or lags by passing the desired functions: splines, polynomials, strata, and linear threshold functions. The function `crossbasis` above will automatically call `onebasis` twice to generate the basis variables, one for var (the predictor) and another for lag. Note that the parameters used by the example below follow the parameters passed in the `crossbasis` function example above.

```
# crossbasis function calls onebasis function twice:
# 1) for var
basis.pm <- onebasis(chicagoNMMAPS$pm10, df=5) # the default function is "ns"
summary(basis.pm)
dim(basis.pm)

# 2) for lag; if max lag is 3 --> 'x' for lag is c(0, 1, 2, 3)
basis.lag <- onebasis(c(0, 1, 2, 3), fun="strata", breaks=1)
summary(basis.lag)
dim(basis.lag)
```

Output:
```
# BASIS FUNCTION
# observations: 5114 
# range: -3.049835 356.1768 
# df: 5 
# fun: ns 
# knots: 18.87553 26.6083 34.20287 46.09932 
# intercept: FALSE 
# Boundary.knots: -3.049835 356.1768 
#
# [1] 5114 5
#
#
# BASIS FUNCTION
# observations: 4 
# range: 0 3 
# df: 1 
# fun: strata 
# df: 1 
# breaks: 1 
# ref: 1 
# intercept: FALSE  
# 
# [1] 4 1
```

`onebasis` called for the predictor (var) generates basis variables with dimension `(n * v_x)` where `v_x` denotes the degree of freedom (df). Keep in mind that the df here is **NOT** related to the final regression model nor `y_t`; it only implies the df of the basis variables generated from the **specific** predictor and the non-linear basis function.

Similar to the basis for var, `onebasis` called for lags generates basis variables with dimension `((L + 1) * v_L)` where `L` denotes the maximum lag and `v_L` denotes its df.

Now that the desired non-linearities are already added to both the predictor and the lag, we want to *merge* those bases into one through `crossbasis` function. 

### ii) Cross-basis
[[images/equation_dlnm.PNG]]

The equation above represents cross-basis (or the main idea of DLNM). `r_{tj}` is retrieved from a `n * v_x * (L + 1)` matrix array derived from the basis variables of `x` (the predictor) and its lag dimension, while `c` is retrieved from the lag basis variables.

