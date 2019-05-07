This page will be divided into 4 sections:
1. [Spatial and spatiotemporal statistics: why Bayesian?](#spatial-and-spatiotemporal-statistics-why-bayesian)
2. [A little bit of Bayesian](#a-little-bit-of-bayesian)
3. [Key components of INLA](#key-components-of-inla)
4. [Let's code with R-INLA!](#lets-code-with-r-inla)

# Spatial and spatiotemporal statistics: why Bayesian?

Now that the availability of spatial and spatiotemporal data is increasing, we need to take advantage of it to detect significant geographical or temporal patterns, i.e.,
- Areas close to each other are more likely to share geographical characteristics
- The incidence in subsequent years should have stronger patterns

But *why Bayesian*? The notion behind Bayesian approaches is to **base our knowledge on our experience** (*subjective* probability). Some advantages include:
- It takes into account *uncertainty* in the estimates/predictions
- Its flexibility and capability of dealing with issues e.g., missing data

Bayesian approaches in spatial and spatiotemporal problems began to appear ever since Monte Carlo Markov Chain (MCMC) was developed. However, MCMC is slow due to its computational burden :( and it's worsened by the fact that datasets are getting **BIGGER**... Luckily, a *deterministic* algorithm called the **Integrated Nested Laplace Approximations (INLA)** exists and it provides accurate results in shorter computing time! 

# A little bit of Bayesian

There are 2 things we are going to briefly go through here:
### 1. Conditional probability

Given two events A and B, a *conditional* event A|B is defined as an event where A occurs **under the condition** that B has already occurred. Then Pr(A|B) measures how likely A will occur *given that* B has already been observed:

[[images/formula_probability_cond.png]]

### 2. Bayes theorem

From conditional probability, the probability of event B conditioning on A would be:

<img src="/katsudon16/dlnm-inla-tutorial/wiki/images/formula_probability_bayes.PNG" height="100">

then added by the probability of the intersection between A and B:

<img src="/katsudon16/dlnm-inla-tutorial/wiki/images/formula_probability_intersect.PNG" height="65">

we get:

<img src="/katsudon16/dlnm-inla-tutorial/wiki/images/formula_probability_bayes_2.PNG" height="100">

We can also rephrase it as:
- Before running the experiment, we already have some information about B; Pr(B) expresses the level of uncertainty `[PRIOR]`
- **The result of the experiment** is expressed by Pr(A|B)
- Then, combining our initial belief on B and the result of the experiment, we obtain the updated probability for B expressed by Pr(B|A) `[POSTERIOR]`

Now, let's say we have a set of *mutually exclusive* and *exhaustive* events `B_1`, `B_2`, ..., `B_K`,

<img src="/katsudon16/dlnm-inla-tutorial/wiki/images/formula_probability_total.PNG" height="200">

as A ∩ B_i are mutually exclusive events. As a result, we will have

<img src="/katsudon16/dlnm-inla-tutorial/wiki/images/formula_probability_total_2.PNG" height="140">

Note that according to the formula above, the posterior probability `Pr(B_i|A)` would depend on the prior information `Pr(B_i)` as well as on the results of the experiment `Pr(A|B_i)`.

# Key components of INLA

# Let's code with R-INLA!