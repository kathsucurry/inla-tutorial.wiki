Code file: [`/src/tutorial/example_inla.R`](https://github.com/katsudon16/inla-tutorial/blob/master/src/tutorial/example_inla.R)

This page will be divided into 4 sections:
1. [Spatial and spatiotemporal statistics: why Bayesian and INLA?](#spatial-and-spatiotemporal-statistics-why-bayesian-and-inla)
2. [A little bit of Bayesian](#a-little-bit-of-bayesian)
3. [Key components of INLA](#key-components-of-inla)
4. [Let's code with INLA!](#lets-code-with-inla)

# Spatial and spatiotemporal statistics: why Bayesian and INLA?

Now that the availability of spatial and spatiotemporal data is increasing, we need to take advantage of it to detect significant geographical or temporal patterns, i.e.,
- Areas close to each other are more likely to share geographical characteristics
- The incidence in subsequent years should have stronger patterns

But *why Bayesian*? The notion behind Bayesian approaches is to **base our knowledge on our experience** (*subjective* probability). Some advantages include:
- It takes into account *uncertainty* in the estimates/predictions
- Its flexibility and capability of dealing with issues e.g., missing data

Bayesian approaches in spatial and spatiotemporal problems began to appear ever since Markov Chain Monte Carlo (MCMC) was developed. However, MCMC is slow due to its computational burden :( and it's worsened by the fact that datasets are getting **BIGGER**... Luckily, a *deterministic* algorithm called the **Integrated Nested Laplace Approximations (INLA)** exists and it provides accurate results in shorter computing time! Its R package is also available (`INLA` package) 💯 

# A little bit of Bayesian

There are 3 things we are going to briefly go through here:
1. Conditional probability
2. Bayes theorem
3. Bayesian inference

*Ready, set, go!*

### 1. Conditional probability

Given two events A and B, a *conditional* event A|B is defined as an event where A occurs **under the condition** that B has already occurred. Then Pr(A|B) measures how likely A will occur *given that* B has already been observed:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/formula_probability_cond.png" height="100">
</p>

### 2. Bayes theorem

From conditional probability, the probability of event B conditioning on A would be:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/formula_probability_bayes.PNG" height="100">
</p>

then added by the probability of the intersection between A and B

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/formula_probability_intersect.PNG" height="65">
</p>

we get:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/formula_probability_bayes_2.PNG" height="100">
</p>

We can also rephrase it as:
- Before running the experiment, we already have some information about B; Pr(B) expresses the level of uncertainty `[PRIOR]`
- **The result of the experiment** is expressed by Pr(A|B)
- Then, combining our initial belief on B and the result of the experiment, we obtain the updated probability for B expressed by Pr(B|A) `[POSTERIOR]`

Now, let's say we have a set of *mutually exclusive* and *exhaustive* events `B_1`, `B_2`, ..., `B_K`,

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/formula_probability_total.PNG" height="200">
</p>

as A ∩ B_i are mutually exclusive events. As a result, we will have

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/formula_probability_total_2.PNG" height="140">
</p>

Note that according to the formula above, the posterior probability `Pr(B_i|A)` would reflect upon the prior information `Pr(B_i)` as well as on the results of the experiment `Pr(A|B_i)`.

### 3. Bayesian inference

*Bayesian inference* is a process used when Bayes theorem is applied in general statistical analyses, where *parameters* are unknown quantities and their prior distribution **needs to be specified**. So the data are a random sample from a study population and the uncertainty originates from the fact that we only observed *that* sample only.

Instead of looking at the probability as a probability of events (`Pr(.)`), we now see it as **the probability distribution or density function for a random variable** (`p(.)`). So consider a random variable *Y* where its uncertainty is modeled using a probability function or a density function defined by `𝜃`, then the **likelihood** function is specified as:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/formula_probability_likelihood.PNG" height="60">
</p>

Note that the parameter `𝜃` is unknown and is modeled through a suitable prior distribution `p(𝜃)`. Finally, solving the inferential problem with Bayes theorem, we do

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/formula_probability_bayesian.PNG" height="90">
</p>

to obtain the **posterior** distribution `p(𝜃|y)`, which represents the uncertainty about the parameter of interest `𝜃` after **having observed the data**, thus conditioning on `y`. 

# Key components of INLA

Basically, INLA requires 3 key components to work:
1. The latent Gaussian model (LGM) framework
2. A Gaussian Markov random field (GMRF), and
3. The Laplace approximation

Let's briefly go through them one-by-one 👍 

### 1. The latent Gaussian model (LGM) framework

LGMs include most structured Bayesian models, from regression and dynamic models to spatial models. One way to retrieve the list of models is to run
```
library("INLA") # assuming the package has already been installed
inla.list.models()
```

How to define an LGM within the Bayesian framework?

A very general approach is to define a distribution for `y_i` characterized by a parameter `𝜙_i`:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_lgm.png" height="200">
</p>

Now, if we...
- collect all latent (non-observable) components of interest for the inference in a set of parameters `𝜽` where `𝜽` = {`𝜷_0`, `𝜷`, `f`},
- let `𝝍` = {`𝝍_1`, ..., `𝝍_K`} represent the vector of *K* hyperparameters, and
- assume **conditional independence**,

then the distribution of the *n* observations is given by the likelihood:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_lgm_2.png" height="100">
</p>

Assuming `𝜽 ~ Normal(0, Q^(-1)(𝝍))` where `Q(𝝍)` = the precision matrix, then the density function becomes:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_lgm_3.png" height="80">
</p>

The components of the latent Gaussian field 𝜽 are supposed to be conditionally independent. Consequently, `Q(𝝍)` would be a sparse precision matrix, a specification known as Gaussian Markov random field (GMRF).

### 2. A Gaussian Markov random field (GMRF)

The note below clearly explains the concept of GRMF.

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/note_gmrf.PNG" height="auto">
</p>

This sparse precision matrix enables computational benefits when making inference with GMRFs! 👍 

### 3. The Laplace approximation

The objectives of the Bayesian inference are the **marginal posterior distributions** for:
- each element of the parameter vector

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_laplace_1.PNG" height="80">
</p>

- each element of the hyperparameter vector

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/equation_laplace_2.PNG" height="80">
</p>

So we will need to compute 2 things:

i) `p(𝝍|y)` [Note: the math equation is not shown] <br/>
Done by running the Gaussian approximation given by the Laplace method. This method result is pretty accurate if Laplace approximations are applied to densities that are **near-Gaussian**, replacing complex dependencies with conditioning.

ii) `p(𝜽_i|𝝍, y)` <br/>
Done by using the *simplified* Laplace approximation based on the **Taylor's series expansion**.

Some details of INLA are skipped as they are math heavy. We recommend reading "Spatial and Spatio-temporal Bayesian Models with R-INLA" book by Marta Blangiardo and Michela Cameletti if you are interested in learning the math.

# Let's code with INLA!

We are finally done with the theory **(YEAH!)** so now let's go through the code example to implement INLA using R!

The way of using `inla` function from `INLA` package is similar to using other regression functions like `glm`. Recall the LGM equation we define in the previous section, we can simply specify it as a `formula` below:

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/code_inla.PNG" height="200">
</p>

where the model parameter input could be one of the models listed below:
```
names(inla.models()$latent)

#  [1] "linear"       "iid"          "mec"          "meb"          "rgeneric"     "rw1"         
#  [7] "rw2"          "crw2"         "seasonal"     "besag"        "besag2"       "bym"         
# [13] "bym2"         "besagproper"  "besagproper2" "fgn"          "fgn2"         "ar1"         
# [19] "ar1c"         "ar"           "ou"           "generic"      "generic0"     "generic1"    
# [25] "generic2"     "generic3"     "spde"         "spde2"        "spde3"        "iid1d"       
# [31] "iid2d"        "iid3d"        "iid4d"        "iid5d"        "2diid"        "z"           
# [37] "rw2d"         "rw2diid"      "slm"          "matern2d"     "copy"         "clinear"     
# [43] "sigm"         "revsigm"      "log1exp"      "logdist"  
```

Once we have defined the `formula`, we can then run INLA algorithm as follows:
```
inla(formula, family="...", data)
```
Running the code below provides possible distribution options for the `family` parameter input:
```
names(inla.models()$likelihood)
```

Now, let's try running a simple example using the `iris` dataset.

```
# First, define the formula
formula <- Petal.Length ~ 1 + Petal.Width
# Then run the INLA algorithm
output <- inla(formula, family="gaussian", data=iris)
summary(output)
```

Output:

```
# Call:
#   "inla(formula = formula, family = \"gaussian\", data = iris)"
# 
# Time used:
#   Pre-processing    Running inla Post-processing           Total 
#           0.2348          0.4168          0.1521          0.8037 
# 
# Fixed effects:
#               mean     sd 0.025quant 0.5quant 0.975quant   mode kld
# (Intercept) 1.0836 0.0729     0.9402   1.0836     1.2268 1.0836   0
# Petal.Width 2.2299 0.0514     2.1289   2.2299     2.3308 2.2299   0
# 
# The model has no random effects
# 
# Model hyperparameters:
#                                          mean    sd 0.025quant 0.5quant 0.975quant  mode
# Precision for the Gaussian observations 4.433 0.511      3.488    4.413       5.49 4.373
# 
# Expected number of effective parameters(std dev): 2.004(5e-04)
# Number of equivalent replicates : 74.85 
# 
# Marginal log-Likelihood:  -119.59 
```

Suppose we want to plot the posterior marginal distribution of the `Petal.Width` coefficient `𝛽_1`, we can extract the values through `marginals.fixed` field:

```
beta1_posterior <- output$marginals.fixed$Petal.Width
# plot the marginal posterior of beta_1
plot(beta1_posterior, type="l",
     xlab=expression(beta[1]),
     ylab=expression(tilde(p)(paste(beta[1], "|", y))))
```

<p align="center">
  <img src="/katsudon16/inla-tutorial/wiki/images/plot_inla_coef.PNG" height="auto">
</p>

Done! But wait, is it the optimal model?

When it comes to **model selection**, we can compare different INLA models according to their Deviance information criterion (DIC) and/or Watanabe Akaike information criterion (WAIC). In order to obtain DIC and WAIC of the model, we will need to add the parameter `control.compute=list(dic=T, waic=T)` when calling `inla` function. We can then call `$dic$dic` to obtain the DIC value and `$waic$waic` to obtain the WAIC value. For example,

```
output <- inla(formula, family="gaussian", data=iris,
               control.compute=list(dic=T, waic=T))
print(output$dic$dic)
print(output$waic$waic)
```

Output:

```
# > print(output$dic$dic)
# [1] 208.499
# > print(output$waic$waic)
# [1] 208.9364
```

Apart from the example above, `INLA` enables a wide range of distribution models and functionalities, so we highly encourage you to find out more! Some recommended readings include:
- Spatial and Spatio-temporal Bayesian Models with R-INLA by M. Blangiardo and M. Cameletti <br/>
  This is the main source we used to write the tutorial. Chapter 5 in the book provides a wide variety of INLA examples applying different distributions that are suitable for the given data types.
- [A Gentle INLA Tutorial](https://www.precision-analytics.ca/blog-1/inla) by Kathryn Morrison

Now, ready for learning different models? Go back to [Home](https://github.com/katsudon16/inla-tutorial/wiki/Home) to check out different frameworks!