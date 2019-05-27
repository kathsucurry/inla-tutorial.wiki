Code file: [`src/tutorial/example_dlnm.R`](https://github.com/katsudon16/inla-tutorial/blob/master/src/tutorial/example_dlnm.R)

# Why not Distributed Lag Model (DLM)?

The consequences of **one event** may result in changes that last in **a period of time**, i.e., the effect is _distributed_ over future time periods. Turning it around, we can say that an outcome `y_t` is affected by values of exposures `x_t`, `x_{t-1}`, ..., `x_{t-T}` where `T` denotes _the maximum lags_.

[[images/equation_dlm.png]]

This model is called **Distributed Lag Model**.

While this model has been implemented in many fields (econometrics, quantifying environmental factors, and so on), it relies on an assumption of a **linear effect** between the exposure and the outcome. That's why, we would need a model that allows **more flexibility** for non-linear effects, and that is where DLNM (Distributed Lag **Non-linear** Model) is useful!

Note that there have been several solutions in relaxing the linear-effect assumption, but in this tutorial, we will only focus on DLNM.

# But... How does DLNM work?

How does DLNM allow both non-linear and delayed effects simultaneously? Before answering the question, let's first install `dlnm` package and run the code below:

```
library("dlnm")
library("splines")
```
We will use the `chicagoNMMAPS` dataset, a [public dataset](https://www.rdocumentation.org/packages/dlnm/versions/2.3.9/topics/chicagoNMMAPS) provided by R. Note that this tutorial will not explain in details each required/optional parameter of the functions in the package or how to choose the best basis function. Please run `?[function_name]` to retrieve more details.

There are 3 main steps in implementing DLNM:
1. For each desired exposure, [create a **cross-basis**](#step-1-crossbasis), a matrix that describes the dependency along the range of the *predictor* and in its *lag dimension* (dlnm's `crossbasis` function)
2. [Run the regression function](#step-2-run-the-regression-model) e.g., `glm` and `inla` using the predictors and resulted basis from step 1
3. [Compute the predicted effect of each exposure](#step-3-crosspred) (dlnm's `crosspred` function)

## Step 1: `crossbasis`

```
# crossbasis function call example on temperature field
cb.temp <- crossbasis(chicagoNMMAPS$temp, lag=30, argvar=list(fun="bs", degree=3, df=6), arglag=list(df=5))
summary(cb.temp)
```

Output:
```
# CROSSBASIS FUNCTIONS
# observations: 5114 
# range: -26.66667 to 33.33333 
# lag period: 0 30 
# total df:  30 
# 
# BASIS FOR VAR:
# fun: bs 
# knots: 1.666667 10.55556 19.44444 
# degree: 3 
# intercept: FALSE 
# Boundary.knots: -26.66667 33.33333 
# 
# BASIS FOR LAG:
# fun: ns 
# knots: 7.5 15 22.5 
# intercept: TRUE 
# Boundary.knots: 0 30 
```

If we look at the summary, we can see that 2 bases were created: basis for var and basis for lag. Before we proceed to the definition of cross-basis, let's start with i) defining what basis is and how each basis is created, then ii) how cross-basis works.

### i) Basis

A basis function transforms an original variable into a new set of variables, termed *basis variables*. This is where a non-linearity is added into a predictor or lags by passing the desired functions: splines, polynomials, strata, and linear threshold functions. The function `crossbasis` above will internally call `onebasis` twice to generate the basis variables, one for var (the predictor) and another for lag. Note that the parameters used by the example below follow the parameters passed in the `crossbasis` function example above.

```
# crossbasis function calls onebasis function twice:
# 1) for var
basis.temp <- onebasis(chicagoNMMAPS$temp, fun="bs", degree=3, df=6)
summary(basis.temp)
dim(basis.temp)

# 2) for lag; if max lag L is 30 --> 'x' for lag is c(0, 1, 2, .., 30) or seq(0, 30)
basis.lag <- onebasis(seq(0, 30), df=5)
summary(basis.lag)
dim(basis.lag)
```

Output:
```
# BASIS FUNCTION
# observations: 5114 
# range: -26.66667 33.33333 
# df: 6 
# fun: bs 
# knots: 1.666667 10.55556 19.44444 
# degree: 3 
# intercept: FALSE 
# Boundary.knots: -26.66667 33.33333 
#
# [1] 5114 6
#
#
# BASIS FUNCTION
# observations: 31 
# range: 0 30 
# df: 5 
# fun: ns 
# knots: 6 12 18 24 
# intercept: FALSE 
# Boundary.knots: 0 30 
# 
# [1] 31 5
```

`onebasis` called for the predictor (var) generates basis variables with dimension `(n * v_x)` where `v_x` denotes the degree of freedom (df). Keep in mind that the df here is **NOT** related to the final regression model nor `y_t`; it only implies the df of the basis variables generated from the **specific** predictor and the non-linear basis function.

Similar to the basis for var, `onebasis` called for lags generates basis variables with dimension `((L + 1) * v_L)` where `L` denotes the maximum lag and `v_L` denotes its df.

Now that the desired non-linearities are already added to both the predictor and the lag, we want to *merge* those bases into one through `crossbasis` function. 

### ii) Cross-basis
[[images/equation_dlnm.PNG]]

The equation above represents cross-basis (or the main idea of DLNM). `r_{tj}` is retrieved from a `n * v_x * (L + 1)` matrix array `R` derived from the basis variables of `x` (the predictor) and its lag dimension, `c` is retrieved from the lag basis variables, `W` denotes the cross-basis matrix, and `η` denotes unknown coefficients (since a basis function itself is a regression). Below we can see how the matrix array `R` approximately looks like.

[[images/equation_dlnm_R.PNG]]

`f()` denotes the basis function for `x`. Note that the lag basis matrix `c` in the equation **does not** contain any information on `x`; it only contains information about the lag dimension.

## Step 2: Run the regression model

This is the step we all are familiar with! We just develop a regression model like we normally do, except that the predictors may include crossbasis variables.

As we already have one crossbasis variable `cb1.pm`, let's create another one for ozone predictor `o3`.
```
cb.o3 <- crossbasis(chicagoNMMAPS$o3, lag=10, argvar=list(fun="thr", thr.value=40.3), arglag=list(fun="strata", breaks=c(2,6)))
```

Then we can develop a regression model with `glm` (or any other models we want). This is where the dependent variable `y_t` (in our case, the `death` variable) comes into play!
```
glm.fit <- glm(death ~ cb.temp + cb.o3 + dow + ns(time, 7*14),
               family="quasipoisson",
               data=chicagoNMMAPS)
summary(glm.fit)
```

Output (some lines are cut):
```
# Call:
#   glm(formula = death ~ cb.temp + cb.o3 + dow + ns(time, 7 * 14), 
#       family = "quasipoisson", data = chicagoNMMAPS)
# 
# Deviance Residuals: 
#   Min       1Q   Median       3Q      Max  
# -4.0552  -0.7169  -0.0333   0.6908  12.6971  
# 
# Coefficients:
#                      Estimate Std. Error t value Pr(>|t|)    
# (Intercept)         4.8675711  0.2344347  20.763  < 2e-16 ***
# cb.tempv1.l1       -0.0019279  0.0350096  -0.055 0.956088    
# cb.tempv1.l2        0.0387638  0.0331647   1.169 0.242530    
# cb.tempv1.l3       -0.0467789  0.0332892  -1.405 0.160017    
# cb.tempv1.l4       -0.0241371  0.0333188  -0.724 0.468837    
# cb.tempv1.l5        0.0583403  0.0322865   1.807 0.070830 .  
# cb.tempv2.l1       -0.0238483  0.0209421  -1.139 0.254853    
# cb.tempv2.l2        0.0293279  0.0199417   1.471 0.141440    
# cb.tempv2.l3       -0.0230260  0.0201999  -1.140 0.254380    
# cb.tempv2.l4       -0.0090761  0.0195486  -0.464 0.642467    
# cb.tempv2.l5        0.0206402  0.0191979   1.075 0.282370    
# cb.tempv3.l1       -0.0134932  0.0256243  -0.527 0.598509    
# ...
# cb.tempv3.l5        0.0472265  0.0235842   2.002 0.045290 *  
# cb.tempv4.l1       -0.0446951  0.0237033  -1.886 0.059407 .  
# ...
# cb.tempv4.l5        0.0295622  0.0218489   1.353 0.176108    
# cb.tempv5.l1       -0.0383866  0.0271848  -1.412 0.157995    
# ...
# cb.tempv5.l5        0.0881460  0.0249989   3.526 0.000426 ***
# cb.tempv6.l1       -0.1205636  0.0294940  -4.088 4.43e-05 ***
# ...
# cb.tempv6.l5       -0.0766654  0.0274803  -2.790 0.005294 ** 
# cb.o3v1.l1          0.0028301  0.0005662   4.998 5.99e-07 ***
# cb.o3v1.l2         -0.0026857  0.0006852  -3.920 8.99e-05 ***
# cb.o3v1.l3         -0.0030003  0.0006502  -4.615 4.03e-06 ***
# dowMonday           0.0352712  0.0053092   6.643 3.39e-11 ***
# dowTuesday          0.0279096  0.0053239   5.242 1.65e-07 ***
# dowWednesday        0.0117090  0.0053442   2.191 0.028499 *  
# dowThursday         0.0140679  0.0053401   2.634 0.008455 ** 
# dowFriday           0.0203132  0.0053303   3.811 0.000140 ***
# dowSaturday         0.0226041  0.0053232   4.246 2.21e-05 ***
# ns(time, 7 * 14)1   0.1077307  0.1037099   1.039 0.298963    
# ns(time, 7 * 14)2   0.2113798  0.1373304   1.539 0.123818    
# ns(time, 7 * 14)3   0.1436757  0.1250308   1.149 0.250561    
# ...   
# ns(time, 7 * 14)98 -0.0012844  0.0430884  -0.030 0.976222    
# ---
#   Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
# 
# (Dispersion parameter for quasipoisson family taken to be 1.179474)
# 
#     Null deviance: 9821.2  on 5083  degrees of freedom
# Residual deviance: 5782.0  on 4946  degrees of freedom
#   (30 observations deleted due to missingness)
# AIC: NA
# 
# Number of Fisher Scoring iterations: 4
```

## Step 3: `crosspred`
Expressing the predicted effect of each predictor in DLNM is not as straightforward as in DLM due to its complexity. Luckily, `dlnm` package provides `crosspred` function where we can compute the predicted effects of each exposure. 

```
pred.temp <- crosspred(cb.temp, glm.fit, by=2)
plot(pred.temp, ylab="Temperature", zlab="RR")
```

Output:

[[images/figure_dlnm_temp.PNG]]

There are many ways of visualizing the predicted effect other than the plot above; another method is to show the contour graph:
```
plot(pred.temp, "contour", plot.title = title(xlab="Temperature", ylab="Lag", main="Contour Graph"), key.title=title("RR"))
```

Output:

[[images/figure_dlnm_contour_temp.PNG]]

Congrats! You have just finished the DLNM tutorial! Go back to [Home](https://github.com/katsudon16/inla-tutorial/wiki/Home) to check out the next topics!