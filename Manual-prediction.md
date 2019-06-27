Code file: [`src/tutorial/ovitrap_inla_dlnm_prediction.R`](https://github.com/katsudon16/inla-tutorial/blob/master/src/tutorial/ovitrap_inla_dlnm_prediction.R)

Both INLA and DLNM do not provide any `predict()` function. While another package `inlabru` does provide the `predict.inla` function, the issue lies with DLNM where its `crossbasis` function converts the variable into a multi-dimension matrix, where the # columns = # df. Therefore, we will need to calculate the predicted values manually, which is what we are going to discuss in this tutorial.

This tutorial consists of several sections:
- [Fit the model with INLA](#fit-the-model-with-inla)
- [Run the manual prediction](#run-the-manual-prediction)

> Note: further check might be needed to confirm the correctness of this method

# Fit the model with INLA

As mentioned in the previous [tutorial](https://github.com/katsudon16/inla-tutorial/wiki/INLA-&-DLNM), we can fit the model using the cross-basis variables:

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

library("INLA")
library("dlnm")
library("splines")

# create crossbasis variables
cb.meanTemperature <- crossbasis(data$temperature_avg, lag=8,
                                 argvar=list(fun="ns", df=3),
                                 arglag=list(fun="ns", knots=logknots(4, 1)))
cb.totalRainfall <- crossbasis(data$total_rain, lag=5,
                               argvar=list(fun="ns", df=3),
                               arglag=list(fun="ns", knots=logknots(5, 2)))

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

inla.fit <- inla(ovitrap_idx ~ cb.meanTemperature + cb.totalRainfall,
                 data=data,
                 control.fixed=list(correlation.matrix=T),
                 control.compute=list(dic=T, waic=T, config=T))

inla.coef <- inla.fit$summary.fixed$mean
inla.vcov <- inla.fit$misc$lincomb.derived.covariance.matrix
```

Now, remember that we have to extract the relevant coefficients and variance-covariance matrix from the model when running `crosspred` function? We created a function `getRelevantCoefAndVcov()` to enable obtaining the relevant coefficients and variance-covariance matrix given the name of the cross-basis variable:

```
getRelevantCoefAndVcov <- function(varName, summary.fixed, coef, vcov) {
  cond <- paste(varName,"[[:print:]]*v[0-9]{1,2}\\.l[0-9]{1,2}",sep="")
  indvcov <- grep(cond, rownames(vcov))
  indcoef <- grep(cond, rownames(summary.fixed))
  coef <- coef[indcoef]
  vcov <- vcov[indvcov,indvcov,drop=FALSE]
  return (list("coef"=coef, "vcov"=vcov))
}

# obtain coef and vcov for each crossbasis variables
info.meanTemperature <- getRelevantCoefAndVcov("cb.meanTemperature", inla.fit$summary.fixed,
                                               inla.coef, inla.vcov)
info.totalRainfall <- getRelevantCoefAndVcov("cb.totalRainfall", inla.fit$summary.fixed,
                                             inla.coef, inla.vcov)
```
For example, after running the code above, we then can get the coefficients of `cb.meanTemperature` by calling `info.meanTemperature$coef`.

# Run the manual prediction

Crossbasis function converts the variable into a multi-dimensional matrix. When we check the coefficients generated from `inla` function, we can see that # coefficients = # df = # columns of the matrix.

```
# length(info.meanTemperature$coef) == dim(cb.meanTemperature)[2]
# TRUE

# length(info.totalRainfall$coef) == dim(cb.totalRainfall)[2]
# TRUE
```
So what we can do is to manually calculate the prediction according to the formula. Since the formula is `ovitrap_idx ~ cb.meanTemperature + cb.totalRainfall` and we know both the values in the **crossbasis matrix** and the *coefficient** values, we then can multiply and sum them to get the prediction values.

First, let us initialize the predicted values in the `predicted` variable and obtain the intercept from the inla model.

```
# manual prediction
# initiate with NA (120 in total)
predicted <- rep(NA, 120)
inla.intercept <- inla.fit$summary.fixed$mean[1]
```

`max(df(cb.meanTemperature, cb.totalRainfall)) = 9`, which means that the rows 1 - 8 of at least one of the crossbasis variables consist of `NA`.
```
# avoid NA between 1 - 8
for (row_i in 9:120) {
  temp.row <- cb.meanTemperature[row_i,]
  rain.row <- cb.totalRainfall[row_i,]
  
  # following the formula ovitrap_idx ~ cb.meanTemperature + cb.totalRainfall ( + intercept)
  predicted[row_i] <- sum(temp.row * info.meanTemperature$coef) +
                      sum(rain.row * info.totalRainfall$coef) + inla.intercept
}
```

We then can replace all negative numbers and generate the comparison plot between the predicted and the observed values!

```
predicted[predicted < 0] <- 0
plot(data$ovitrap_idx, type="l", col="red")
lines(predicted, col="blue")
```

Output:

<p align="center">
  <img src="/katsudon16/dengue-forecast-hk/wiki/images/prediction_dlnm_inla.PNG">
</p>