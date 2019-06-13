Recall that in Bayesian regression, we need to specify:
- a suitable **probability distribution** for the *observations*,
- the type of **relationship** between predictors `x` and `y`, and
- [Bayesian specific] the **prior distribution** for the *regression coefficients* and other parameters (e.g., outcome variance)

Here, we are going to discuss further how we can define the prior distribution using the `INLA` package using the [`chicagoNMMAPS`](https://www.rdocumentation.org/packages/dlnm/versions/2.3.9/topics/chicagoNMMAPS) dataset:
- [What if we don't define the prior at all?](#what-if-we-dont-define-the-prior-at-all)
- [How to define our prior distributions?](#how-to-define-our-prior-distributions)

## What if we don't define the prior at all?

Let's say we would like to see the association between `pm10` as the response variable and the temperature `temp` as the predictor. First, load the `INLA` library and the dataset:

```
library("INLA")
data(chicagoNMMAPS)
```

Then we can run `inla()` function with the formula below:

```
formula <- pm10 ~ 1 + temp
mod_linear <- inla(formula, family="gaussian", data=chicagoNMMAPS)
# getting the estimates
mod_linear$summary.fixed
```

Output:
```
#                   mean         sd 0.025quant   0.5quant 0.975quant       mode          kld
# (Intercept) 27.2571705 0.35352904 26.5630465 27.2571605 27.9507216 27.2571704 1.466698e-08
# temp         0.6428622 0.02391844  0.5959004  0.6428615  0.6897852  0.6428622 1.466647e-08
```

In the example above, we did not add any specification related to the prior in the `inla()` function. But what does it imply? If we don't define the prior when calling `inla()` function, by default, a **vague** prior will be assumed, which is used to approximate a **noninformative** prior which contains minimal information. Having a closer look at the vague prior, we get:
- The prior for the **intercept** ~ N(0, ~), which implies that the intercept is equally likely to be anything
- The **fixed-effect parameters** have prior distribution N(0, 1000)
- The prior for the **error variance** (`(σ_e)^2`) and the **random-effect variance** are defined in terms of logged precision that follows log-gamma distribution `Gamma(a,b)` with mean `a/b` and variance `a/(b^2)`; the values for the default prior are `a` = 1 and `b` = 10^-5

*Wait, what is a noninformative prior?*

When we don't have adequate information on the parameters of our study, we would like the data to *speak for themselves* - this is where we use a noninformative prior (or we can also call it an *objective* prior).

Now, if we actually run and check the summary of the standard linear regression model,

```
summary(lm(formula, data=chicagoNMMAPS))
```

Output:
```
# Call:
# lm(formula = formula, data = chicagoNMMAPS)
# 
# Residuals:
#    Min     1Q Median     3Q    Max 
# -43.66 -11.78  -2.31   8.80 316.24 
# 
# Coefficients:
#             Estimate Std. Error t value Pr(>|t|)    
# (Intercept) 27.25716    0.35357   77.09   <2e-16 ***
# temp         0.64286    0.02392   26.87   <2e-16 ***
# ---
# Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
# 
# Residual standard error: 18.02 on 4861 degrees of freedom
#   (251 observations deleted due to missingness)
# Multiple R-squared:  0.1294,	Adjusted R-squared:  0.1292 
# F-statistic: 722.2 on 1 and 4861 DF,  p-value: < 2.2e-16
```

Notice that the temperature coefficient and the intercept are highly similar to the estimates by `inla` due to the noninformative prior distribution assumption we made.

## How to define our prior distributions?

Let's say we want to specify `temp` ~ Normal(0, 1) and the intercept ~ Normal(0, 10000), then we can pass the information through the `control.fixed` parameter in `inla()`:

```
mod_linear_updated <- inla(formula, family="gaussian", data=chicagoNMMAPS,
                           control.fixed=list(mean=0, prec=1, mean.intercept=0, prec.intercept=0.0001))
mod_linear_updated $summary.fixed
```

Output:
```
#                   mean        sd 0.025quant   0.5quant 0.975quant       mode          kld
# (Intercept) 27.2605399 0.3535237 26.5664261 27.2605292  27.954076 27.2605378 2.185396e-10
# temp         0.6425103 0.0239145  0.5955558  0.6425097   0.689425  0.6425105 2.183419e-10
```

If we'd like to specify the prior for the error variance, for instance, we'd like to have the standard Normal(0,1) prior on the logarithm of the error (precision), then we can pass the specifications through the `control.family` parameter:

```
mod_linear_updated <- inla(formula, family="gaussian", data=chicagoNMMAPS,
                           control.family=list(hyper=list(prec=list(prior="gaussian", param=c(0,1)))))
mod_linear_updated $summary.fixed
```

Output:
```
#                   mean         sd 0.025quant   0.5quant 0.975quant       mode          kld
# (Intercept) 27.2571729 0.35322874 26.5636366 27.2571628 27.9501294 27.2571727 6.079614e-10
# temp         0.6428619 0.02389811  0.5959399  0.6428613  0.6897447  0.6428619 6.080497e-10
```
