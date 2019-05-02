- How does DLNM work?
- How does DLNM allow both non-linear and delayed effects simultaneously?

If you are trying to figure out the answers for the questions above, you're on the right page!

# Steps in DLNM
There are generally 3 steps in implementing DLNM:
1. For each desired exposure, create a **cross-basis**, a matrix that describes the dependency along the range of the *predictor* and in its *lag dimension* (dlnm's `crossbasis` function)
2. Run the regression function e.g., `glm` and `inla` using the predictors and resulted basis from step 1
3. Compute the predicted effect of each exposure (dlnm's `crosspred` function)

## Step 1: Cross-basis

