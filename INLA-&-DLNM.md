Code file: [`src/tutorial/ovitrap_inla_dlnm.R`](https://github.com/katsudon16/inla-tutorial/blob/master/src/tutorial/ovitrap_inla_dlnm.R)

How can we use the Bayesian approach, specifically INLA, when fitting a DLNM? This page will discuss how we can incorporate INLA in DLNM functions using our [ovitrap dataset](https://github.com/katsudon16/inla-tutorial/wiki/Our-Dataset) and its existing challenges.

## Implement the code in R

There are 5 main steps in running the code in R:
1. [Load and clean the dataset](#1-load-and-clean-the-dataset)
2. [Create cross-basis variables](#2-create-cross-basis-variables)
3. [Run INLA](#3-run-inla)
4. [Run `crosspred` function](#4-run-crosspred-function)
5. [Plot the result and evaluate the performance](#5-plot-the-result-and-evaluate-the-performance)

So let's talk about the step one-by-one!

### 1. Load and clean the dataset

Some values in the climate data may include `#`, which indicates incomplete data. We will ignore those symbols and convert the values into valid numbers.

```
# clean the environment
rm(list=ls(all=TRUE))

# select an area between: NTS, NTN, KL, HK
area <- "NTS"

# load from csv file into 'data' variable
filePath <- paste("../../dat/monthly_data_", area, ".csv", sep="")
data <- read.csv(filePath, header=T)

# clean data (esp. those with '#')
for (fieldName in names(data)) {
  data[[fieldName]] <- as.numeric(gsub("[^.0-9]", "", data[[fieldName]]))
}
```

### 2. Create cross-basis variables

Let's first load the required libraries:

```
library("INLA")
library("dlnm")
library("splines")
```

Here, we will create crossbasis variables from `temperature_avg` and `total_rain` fields and store them into the `cb.meanTemperature` and `cb.totalRainfall` respectively. We use `lag=8` for the temperature and `lag=5` for the rainfall.

```
# create crossbasis variables
cb.meanTemperature <- crossbasis(data$temperature_avg, lag=8,
                                 argvar=list(fun="ns", df=3),
                                 arglag=list(fun="ns", knots=logknots(4, 1)))
cb.totalRainfall <- crossbasis(data$total_rain, lag=5,
                               argvar=list(fun="ns", df=3),
                               arglag=list(fun="ns", knots=logknots(5, 1)))
```

We use the natural cubic B-splines `ns` for the non-linearity of predictors and lags of both variables. Further details of selecting the basis function are described under the [Challenges](#challenges) section.

Now, `crossbasis` function would generate `v1.lx` field where x = 1, 2, and so on based on the # df. If we want to use more than one crossbasis variables, however, later on `inla` function will complain that the crossbasis variables have duplicated field names. 

```
# Error in inla.lincomb.section(file = file.ini, data.dir = data.dir, contr = cont.lincomb,  : 
#   Duplicated name [lincomb.v1.l1] in 'lincomb'; need unique names or NA or ''.
```

So what we need to do is to modify the field names so that each crossbasis variable would have unique field names. One thing we can do is to add the name of the variable as a *prefix* to the existing field names. For instance,

```
# variable name: cb.meanTemperature
# field names  : v1.l1, v1.l2, v1.l3 (run "colnames(cb.meanTemperature)")
# updated -----> cb.meanTemperaturev1.l1, cb.meanTemperaturev1.l2, cb.meanTemperaturev1.l3
```

In order to make it more automatic, we created a loop function to allow updating different variables:

```
getUpdatedColnames <- function(varName, oldColnames) {
  newColnames <- c()
  for (colname_i in 1:length(oldColnames)) {
    newColnames[colname_i] <- paste(varName,
                                    oldColnames[colname_i],
                                    sep="")
  }
  return (newColnames)
}

# update colnames
colnames(cb.meanTemperature) <- getUpdatedColnames("cb.meanTemperature", colnames(cb.meanTemperature))
colnames(cb.totalRainfall) <- getUpdatedColnames("cb.totalRainfall", colnames(cb.totalRainfall))
```

### 3. Run INLA

We set `ovitrap_idx` as the observed variable that is influenced by both `cb.meanTemperature` and `cb.totalRainfall`. Excluding `family` parameter would allow it to have the default value `gaussian`.

```
inla.fit <- inla(ovitrap_idx ~ cb.meanTemperature + cb.totalRainfall,
                 data=data,
                 control.fixed=list(correlation.matrix=T),
                 control.compute=list(dic=T, waic=T))
```

### 4. Run `crosspred` function

`crosspred` requires both coefficients and the variance-covariance matrix of the model. For models that allow retrieving the values by running `coef(model)` and `vcov(model)`, we can just pass the model under the `model` parameter. Unfortunately, an INLA object does not have those functions so we will need to manually retrieve those values. Note that in the previous code we have `control.fixed=list(correlation.matrix=T)`, which allows us to obtain the values through `$summary.fixed$mean` and `$misc$lincomb.derived.covariance.matrix`.

```
inla.coef <- inla.fit$summary.fixed$mean
inla.vcov <- inla.fit$misc$lincomb.derived.covariance.matrix
```

Having the coefficients and covariance matrix is not sufficient... `crosspred` requires only the **relevant** coefficients and covariance matrix values to the inputted crossbasis variable, meaning, if we put `cb.meanTemperature` as the crossbasis variable, then following the previous steps, we will have to retrieve coefficients and covariance matrix values that **include "cb.meanTemperature"** in the field names.

```
# obtaining values relevant to cb.meanTemperature
cond <- paste("cb.meanTemperature","[[:print:]]*v[0-9]{1,2}\\.l[0-9]{1,2}",sep="")
indvcov <- grep(cond, rownames(inla.vcov))
indcoef <- grep(cond, rownames(inla.fit$summary.fixed))
inla.coef <- inla.coef[indcoef]
inla.vcov <- inla.vcov[indvcov,indvcov,drop=FALSE]
``` 
The code above is obtained from the `crosspred` code itself; it is used to retrieve relevant values when we only pass the `model` parameter. It mainly filters out the rownames of both `inla.vcov` and `inla.fit$summary.fixed` that do not contain "cb.meanTemperature". Both `grep()` function calls return the indices of the elements in `inla.coef` and `inla.vcov` that are relevant.

```
# > indcoef
# [1]  2  3  4  5  6  7  8  9 10
# > indvcov
# [1]  2  3  4  5  6  7  8  9 10
``` 

Finally, we can run `crosspred` function to see the exposure-lag-response relationship of the mean temperature predictor.

```
pred.meanTemperature <- crosspred(cb.meanTemperature, at=10:30, bylag=0.2,
                                  cumul=T, coef=inla.coef, vcov=inla.vcov)
```

### 5. Plot the result and evaluate the performance

Plotting the `crosspred` result, we will get:

```
plot(pred.meanTemperature, xlab="Temperature", zlab="Ovitrap Index", ylab="Lag")
plot(pred.meanTemperature, "contour",
     plot.title = title(xlab="Temperature", ylab="Lag", main="Contour Graph"),
     key.title=title("OI"))
```

Output:
<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/figure_dlnm_inla.PNG">
</p>

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/figure_dlnm_inla_contour.PNG">
</p>

But... how do we know if it's good enough?

As mentioned in the [INLA tutorial page](https://github.com/katsudon16/inla-tutorial/wiki/INLA), the model selection is done by choosing the one with the lowest DIC and/or WAIC. Extracting both DIC and WAIC from the model, we get:

```
# print(inla.fit$dic$dic)
[1] 301.7008
# print(inla.fit$waic$waic)
[1] 306.7092
``` 

We will talk about the challenges of building the right model in the next section!

## Challenges

When it comes to model selection, we know that we can compare different Bayesian models with DIC/WAIC and select the model with the lowest DIC/WAIC value. However, there are a huge number of parameter options when developing the model...

For instance, when creating a crossbasis variable, there are plenty of options to choose when selecting the basis function for both `argvar` and `arglag`. We can find those choices under the `Details` section when running `?onebasis`:

```
"ns" and "bs": natural cubic B-splines or B-splines of various degree. Performed through a call to functions ns or bs from package splines. Arguments passed through ... may include df, knots, intercept, and Boundary.knots.

"ps" and "cr": penalized splines with different parameterizations and penalties. Performed through a call to functions ps or cr. Arguments passed through ... may include df, knots, degree, intercept, fx, S, and diff.

"poly": polynomials functions. Performed through a call to the internal function poly (be aware that this is different from poly in the package stats). Arguments passed through ... may include degree, scale and intercept.

"strata": indicator variables defining strata. Performed through a call to the function strata. Arguments passed through ... may include df, breaks, ref and intercept.

"thr": high, low or double linear threshold functions. Performed through a call to the function thr. Arguments passed through ... may include thr.value, side and intercept.

"integer": indicator variables for each integer value. Performed through a call to the internal function integer (be aware that this is different from the function integer in the package base). Arguments passed through ... may include intercept.

"lin": linear functions. Performed through a call to the internal function lin. Arguments passed through ... may include intercept.
```

Furthermore, we also need to select a suitable maximum lag. Choosing the right parameters definitely would require a deeper understanding of both the data and the functions. We can also rely on regression diagnostics, such as analyzing the residuals.