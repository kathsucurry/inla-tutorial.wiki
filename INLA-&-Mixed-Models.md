## Introduction 

Now, recall that our dataset can be divided into 4 areas: Hong Kong Island, Kowloon, North Territories (South), and North Territories (North). We should take advantage of this information as there could be area-specific factors we need to consider when associating the ovitrap indices and the climate data, for instance, the mosquito control in one area could be stricter than the other areas or the residents in one area are more likely to store water in open spaces, which favor mosquito abundance. So what should we do?

*Let's merge all areas into one!*

Not a good idea... merging all of them into one would essentially lead to information loss and we don't want that!

*Okay... Then fit regression models for each area separately?*

Fitting regression models separately, unfortunately, won't help us see the correlation between different areas. Even though they are all different areas, our focus at the end of the day is Hong Kong as a whole.

*Errr.... what do we do then...?*

This is where the **mixed model** comes into the picture! It allows us to take into account area-specific factors (the unique factors each area has) as the *random effects* and the main factors we want to look at as the *fixed effects*.

*... Still don't get it :(* 

No worries! This [tutorial](http://www.bodowinter.com/tutorial/bw_LME_tutorial.pdf) provides an easy-to-follow introduction to mixed-effect models 💯 

## INLA + Mixed Models?

If we use the standard likelihood-based analysis, we can utilize the functions `lmer` for linear mixed models and `glmer` for generalized linear mixed models (GLM) provided by the [`lme4`](https://cran.r-project.org/web/packages/lme4/lme4.pdf) R package. We can also utilize [`glmmTMB`](https://cran.r-project.org/web/packages/glmmTMB/glmmTMB.pdf) R package/function for GLMM.

But how do we implement it using the Bayesian approach? Let `u` denote the random effects, then `u_i` have to be independent and identically distributed (iid). We achieve this by specifying in our model formula, for example:

```
formula <- y ~ 1 + x + f(u, model="iid")
```

Then, we can just run `inla` like usual by passing the `formula` we just defined!

A short code example can be found in the file [`src/tutorial/ovitrap_inla_dlnm_hierarchical.R`](https://github.com/katsudon16/inla-tutorial/blob/master/src/tutorial/ovitrap_inla_dlnm_hierarchical.R) where the hierarchical structure is added to the DLNM+INLA example. Notice the formula:

```
ovitrap_idx ~ cb.meanTemperature + cb.totalRainfall + f(area, model="iid")
```

The posterior distribution of the random effects can also be obtained using `$marginals.random$area`. For instance, obtaining the posterior distribution for the first area:

```
inla.fit$marginals.random$area$index.1
```