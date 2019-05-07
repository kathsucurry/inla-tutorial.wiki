This page will be divided into 4 sections:
1. [Spatial and spatiotemporal statistics: why Bayesian?](#spatial-and-spatiotemporal-statistics-why-bayesian)
2. [A little bit of Bayesian](#a-little-bit-of-bayesian)
3. [What is INLA?](#What-is-inla)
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

# Why and what is INLA?

# Let's code with R-INLA!