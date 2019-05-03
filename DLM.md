# Why not DLM (Distributed Lag Model)?

The consequences of **one event** may result in changes that last in **a period of time**, i.e., the effect is _distributed_ over future time periods. Turning it around, we can say that an outcome `y_t` is affected by values of exposures `x_t`, `x_{t-1}`, ..., `x_{t-T}` where `T` denotes _the maximum lags_.

[[images/equation_dlm.png]]

This model is called **Distributed Lag Model**.

While this model has been implemented in many fields (econometrics, quantifying environmental factors, and so on), it relies on an assumption of a **linear effect** between the exposure and the outcome. That's why, we would need a model that allows **more flexibility** for non-linear effects, and that is where DLNM (Distributed Lag **Non-linear** Model) comes to the picture!

Note that there have been several solutions in relaxing the linear-effect assumption, but in this tutorial, we will only focus on [DLNM](https://github.com/katsudon16/dlnm-inla-tutorial/wiki/DLNM).