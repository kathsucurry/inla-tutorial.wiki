Code file: [`src/tutorial/example_arima.R`](https://github.com/katsudon16/inla-tutorial/blob/master/src/tutorial/example_arima.R)

# ARIMA, *the* Japanese restaurant in Hong Kong?

Nope! The ARIMA we will be talking about is a type of statistical model for *time series* data and is short for **Autoregressive Integrated Moving Average**. *The Japanese restaurant in Hong Kong with that name is located in Admiralty, btw~*

In this tutorial, we will be discussing [the key components in ARIMA](#key-components) and how we can [run ARIMA in R](#lets-code). So let's dive in!

## Key components

From the name itself, we can derive its 3 main components:
1. [Autoregressive `AR(p)`](#autoregressive-arp)
2. [Integrated `I(d)`](#integrated-id)
3. [Moving Average `MA(q)`](#moving-average-maq)

### Autoregressive `AR(p)` 

**Autocorrelation** exists when the *error terms are correlated* - a possibility we always need to consider when dealing with **time-series data**. If it does exist, the most common framework we use is the AR model where the predictors consist of the response variables *from the previous time period*. The order `p` represents the number of lags.

For instance, AR(1) can be specified by the equation below.

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_ar1.PNG" height="80">
</p>

We can see that `Y_t` depends on its lagged value `Y_t-1` and another random component `e_t` that is uncorrelated over time with zero mean and constant variance. `Φ` denotes the correlation between the error terms. `Φ` = 0 if autocorrelation does not exist and `Y_t` is a random and independent error term.

### Integrated `I(d)`

If the probability distribution i.e., the mean and variance in the series are the same for all starting values of `t`, then we can say that the model is **stationary**. If this is the case, then we can just do **ARMA** model (without **I**).

If the series is nonstationary, however, we will need to do **differencing** to stabilize the series such that the stationary assumption is met. `d` represents the degree of the differencing, or the number of times the differencing is done.

*Why do we need to resolve the nonstationarity?*

ARIMA uses previous lags of the series in the model. That is why a more stable series would be more ideal as it includes lower uncertainty. The images below ([source](https://www.datascience.com/blog/introduction-to-forecasting-with-arima-in-r-learn-data-science-tutorials)) display how stationary and non-stationary series differ; we can see the mean of the stationary series is steady compared to the nonstationary series.

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_stationary_vs_nonstationary.PNG">
</p>

*Okay... But what is differencing?*

If the original series does not have steady distribution properties over time, then the change between periods might! So by differencing, we subtract one period's value from the previous period's values:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_diff.PNG", height="80">
</p>

Same for higher order differences e.g., for `d` = 2:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_diff2.PNG", height="120">
</p>

### Moving Average `MA(q)`

If AR represents the responses as a combination of the previous responses with lags `p`, MA represents the **error** of the model as a combination of previous error terms `e_t`. `q` represents the number of error terms included in the model.

**IMPORTANT NOTE!!**

> The Moving Average here is **NOT THE SAME** as the moving average method that is used to *smoothen* a series by replacing every observation with the average of `k` observations in the consecutive periods. The `MA(q)` in ARIMA refers to the *error lags and combinations*.

## Putting those components together

In general, the equation for `ARIMA(p,d,q)` looks like:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_arima.PNG" height="180">
</p>

[Professor Bob Nau](https://people.duke.edu/~rnau/411arim.htm) has written a really nice explanation on what different combinations of ARIMA parameters mean, so we highly recommend you to take a look!

## Let's code!

The tutorial code below follows the tutorial written by [Ruslana Dalinina](https://www.datascience.com/blog/introduction-to-forecasting-with-arima-in-r-learn-data-science-tutorials). We will be using the same [daily bicycles checkouts data from a bike-sharing service](https://archive.ics.uci.edu/ml/datasets/Bike+Sharing+Dataset) dataset, particularly the `day.csv` file stored as `dataset_bike_day.csv` in [dat folder](https://github.com/katsudon16/inla-tutorial/blob/master/dat/dataset_bike_day.csv).

There are several steps we need to go through when fitting an ARIMA model:
1. [Loading all required libraries and data](#1-loading-all-required-libraries-and-data)
2. [How do my data look like?](#2-how-do-my-data-look-like)
3. [Remove the seasonality](#3-remove-the-seasonality)
4. [How to determine the parameters?](#4-how-to-determine-the-parameters)
5. [Fitting the model](#5-fitting-the-model)

### 1. Loading all required libraries and data

```
library("ggplot2")
library("forecast")
library("tseries")

daily_data = read.csv("dataset_bike_day.csv", header=T, stringsAsFactors=F)
```

### 2. How do my data look like?

Before fitting the model right away, it is really important to be aware of how your data look like. A good starting point is to plot the series to visually examine it:

```
daily_data$Date = as.Date(daily_data$dteday)
ggplot(daily_data, aes(Date, cnt)) +
  geom_line() + scale_x_date('month')  + ylab("Daily Bike Checkouts")
```

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_arima_series.PNG">
</p>

One possible issue with the current data is that outliers may exist, for instance, when the number dropped significantly to 22 on 2012/10/29. We can run `tsclean()` to identify and replace those outliers through smoothing and decomposition.

```
# convert to time series
count_ts = ts(daily_data[, c("cnt")])

# run tsclean
daily_data$clean_cnt = tsclean(count_ts)

ggplot(daily_data, aes(Date, clean_cnt)) +
  geom_line() + scale_x_date('month')  + ylab("Daily Bike Checkouts")
```
<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_arima_series_2.PNG">
</p>

Looks better but still a bit too volatile... In order to further smoothen the series, we can run the **moving average** method. Again, this moving average is **NOT THE SAME** as the ARIMA's MA. In this method, we replace the value in period `t` by the average of all values between `[t-k, t+k]` inclusive. Higher `k` would lead to a *wider window*, hence, a smoother series.

```
# using a weekly moving average
daily_data$ma_cnt = ma(daily_data$clean_cnt, order=7)

# plot the ma result against the previous result
ggplot() +
  geom_line(data=daily_data, aes(x=Date, y=clean_cnt, colour="Counts"), size=1) +
  geom_line(data=daily_data, aes(x=Date, y=ma_cnt, colour="Weekly Moving Average"), size=1)  +
  scale_color_manual(values=c("#000000","#F25CAC")) +
  ylab("Bicycle Count")
```
<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_arima_series_3.PNG">
</p>

### 3. Remove the seasonality

Seasonality refers to the fluctuations related to the *calendar cycles*. Why would we want to deseasonalize the series before proceeding to the next steps? This [answer](https://stats.stackexchange.com/questions/130917/why-should-we-remove-seasonality-from-a-time-series) provides clear explanation; basically, the two main reasons are:
- For convenience, especially when dealing with multiple series at the same time
- For trend extraction; many series are inherently seasonal and hence, the seasonality does not actually provide much information

So let's deseasonalize the series!

```
# clean the data to remove NAs by month
clean_count_ma = ts(na.omit(daily_data$ma_cnt), frequency=30)

# decompose the series to calculate the seasonal component
# run plot(decomp) to see the decomposition result
decomp = stl(clean_count_ma, s.window="periodic")

# deseasonalize the series
deseasonal_cnt = seasadj(decomp)
```

### 4. How to determine the parameters?

When it comes to defining the parameters (p,d,q), we can either manually define them or we can let R package to do it manually using `auto.arima()` function. To be able to understand and define those parameters manually is still important, though, and we'll see why!

1. Resolve the nonstationarity through `d`

First, we need to assess the **stationarity** of the series. We use the **augmented Dickey-Fuller (ADF)** (`adf.test()`) as the formal statistical test for stationarity where its null hypothesis (H0) assumes that the time series is nonstationary. The test examines whether the change in Y can be explained by lagged values; if the lagged values have no relevance towards the change in Y, then the series is nonstationary and H0 will not be rejected.

```
adf.test(deseasonal_cnt, alternative="stationary")
```

Output:
```
#        Augmented Dickey-Fuller Test
# 
# data:  clean_count_ma
Dickey-Fuller = -0.18385, Lag order = 8, p-value = 0.99
# alternative hypothesis: stationary
```

The resulted p-value is >0.05, hence it fails to reject H0. Now that we know the series is nonstationary, we will need to experiment with the differencing order `d`. Start with `d` = 1 and re-evaluate whether further differencing is needed.

```
count_d1 = diff(deseasonal_cnt, differences = 1)
plot(count_d1)
adf.test(count_d1, alternative = "stationary")
```
Output:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_arima_series_4.PNG">
</p>

```
#         Augmented Dickey-Fuller Test
# 
# data:  count_d1
# Dickey-Fuller = -9.9255, Lag order = 8, p-value = 0.01
# alternative hypothesis: stationary
```

From the plot, we could see that the series oscillates around 0 and there is no clear trend. The ADF test (p-value <= 0.05) also shows that the nonstationarity has been resolved. Hence, `d` = 1.

2. Find `p` and `q`

In order to determine `p` and `q`, we can use the autocorrelation function (ACF) and the partial autocorrelation function (PACF) plots.
- ACF measures the relationship between `Y_t` and {`Y_{t-1}`, ..., `Y_{t-k}`} given the autocorrelation assumption; we can use it to determine the order `q` for `MA(q)` model
- PACF, on the other hand, only measures the correlation between `Y_t` and `Y_{t-k}` (excluding the influence of the observations in-between); we can use it to determine the order `p` for `AR(p)` model

```
Acf(count_d1, main="")
Pacf(count_d1, main="")
```

Output:
<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_arima_acf.PNG">
</p>
<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_arima_pacf.PNG">
</p>

ACF plot shows significant autocorrelations at lag 1, 2, and 7 while PACF plot shows significant spikes at lag 1 and 7. Therefore, we would want to test the models with `p` = 1 or 7 and `q` = 1, 2, or 7.

### 5. Fitting the model

As mentioned before, we can either explicitly specify the orders `p`, `d`, and `q` or allow `auto.arima()` from the `forecast` package to generate a set of optimal orders. To choose the most optimal model, we can select the model with the lowest specified information criterion, such as AIC or BIC. Let's use AIC in our tutorial!

```
fit_auto = auto.arima(deseasonal_cnt, seasonal=F)
fit_auto
```

Output:

```
# Series: deseasonal_cnt 
# ARIMA(2,1,0) 
# 
# Coefficients:
#         ar1     ar2
#       0.2929  0.1055
# s.e.  0.0370  0.0370
# 
# sigma^2 estimated as 26137:  log likelihood=-4708.32
# AIC=9422.64   AICc=9422.68   BIC=9436.4
```

Is the fitted model good enough, though? One way to evaluate the model is to run `checkresiduals()`. `checkresiduals()` function will display the ACF plot of the residuals and by default, running a Ljung-Box test on the residuals. If all autocorrelations are **within the threshold limits** and the Ljung-Box test gives **high p-value**, then the residuals are behaving like *white noise*, meaning, the model is pretty good 👍 

```
checkresiduals(fit_auto, lag.max=30)
```

Output:
```
#          Ljung-Box test
# 
# data:  Residuals from ARIMA(2,1,0)
# Q* = 246.19, df = 58, p-value < 2.2e-16
# 
# Model df: 2.   Total lags used: 60
```

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_arima_model.PNG">
</p>

There exist significant autocorrelations at lag 7 according to the ACF plot, which suggests that it might be better to use `q` = 7. Furthermore, running a Ljung-Box test also gives low p-value... So let's try to define the parameters manually (and this is why it's important to know how)!

According to the previous steps, we can test with the combinations of `p`, `d`, and `q`, where:
- `p` could be 1 and 7
- `d` is 1
- `q` could be 1, 2, 7

Let's say we want to fit ARIMA(p=1, d=1, q=1), then we can run the function below:

```
fit111 = arima(deseasonal_cnt, order=c(1,1,1))
```

Iterating the fitting process with different parameters produce the following AICs:

```
# Model orders | AIC
# ------------------
# (1, 1, 1)    | 9423.82
# (1, 1, 2)    | 9424.35
# (1, 1, 7)    | 9024.56 <-- the lowest
# (7, 1, 1)    | 9226.47
# (7, 1, 2)    | 9220.45
# (7, 1, 7)    | 9028.97
```

The model with parameters (1, 1, 7) produces the lowest AIC and its residuals check also seems to be so much better! 👍 

```
checkresiduals(fit117, lag.max=30)
```

Output:

```
#          Ljung-Box test
# 
# data:  Residuals from ARIMA(1,1,7)
# Q* = 55.162, df = 52, p-value = 0.356
# 
# Model df: 8.   Total lags used: 60
```

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_arima_model_2.PNG">
</p>

Further readings and source:
- [ARIMA modelling in R, R. Hyndman and G. Athanasopoulos](https://otexts.com/fpp2/arima-r.html)
- [ARIMA Models, PennState](https://newonlinecourses.science.psu.edu/stat501/node/362/)
- [Introduction to ARIMA: nonseasonal models by Bob Nau, Duke University](https://people.duke.edu/~rnau/411arim.htm)
- [Introduction to Forecasting with ARIMA in R by Ruslana Dalinina](https://www.datascience.com/blog/introduction-to-forecasting-with-arima-in-r-learn-data-science-tutorials)