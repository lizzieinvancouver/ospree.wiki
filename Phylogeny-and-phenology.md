# They sound similar, but are they?

## Notes on 22 November 2019 update ...

The model with random species and phylogeneies on the slopes (and on the intercepts) drives the CIs of the fixed effects to overlap with zero (perhaps due to 'overparameterization'?). So not ideal.

Modelling the intercept only phylogenetic models for the slopes coming from the main BB model, we find differential phylogenetic structure in the sensitivities to each cue: photoperiod (&lambda; = 0.68) > forcing (&lambda; = 0.37) > chilling (&lambda; = 0.18).

Next steps involve:
- visualization of sensitivities in the phylogeny
- fitting a model with species,phylo on the intercept and only species on the slopes

Clarifications:
We had doubts regarding the shapes of priors plotted together with lambdas. Here what BRMS does (priors plotted come from the priors in the model):



## Notes on 19 November 2019 update ...
Simple option -- get mean per species: days to bb ~ int + mean_photo + mean_force + mean_chill

Most difficult option: days to bb ~ int[sp] + photo[sp] + force[sp] + chill[sp]

These models (PMM) give overall lambda ... do we want to try to get a lambda for each predictor?

How to visualize results ...

Next tasks ...
* Run the basic non-phylogeny model (days to bb ~ int[sp] + photo[sp] + force[sp] + chill[sp]) and plot coefs on tree.
* Compare coef the  basic non-phylogeny model with phylogeny model.
* Run phylogeny model without gymnosperms.

## Notes pre-retreat November 2019

Do PMM?

Here is the [brms](https://cran.r-project.org/web/packages/brms/vignettes/brms_phylogenetics.html) vignette

And here is [Dan's correspondence](https://groups.google.com/forum/#!msg/brms-users/ctG2gqnGC5c/sgqqSmrlAAAJ) with Paul Buerkner the brms developer 

Could we use PWR to look at budburst (or chilling etc.) as a f(x) of multiple traits and which traits matter across the tree?

Refs:

Housworth et al. 2004 (AmNat): "We note that the univariate phylogenetic heritability estimator is mathematically equivalent to the phylogenetic correlation estimator l examined recently in Freckleton et al. (2002) despite those authors’
claim to the contrary. The Freckleton et al. article makes a very nice companion to our current work because those authors determined the value of lambda = h2 for numerous real phylogenies and data sets from the biology literature. In this article, we discuss these ideas in the context of bivariate analyses and discuss the interpretation of the parameters for one worked ex- ample (fig. 7 in the online edition of the American Naturalist)."

Joly et al . 2019 ([link here](https://besjournals.onlinelibrary.wiley.com/doi/full/10.1111/2041-210X.13184))