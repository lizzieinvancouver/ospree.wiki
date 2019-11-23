# They sound similar, but are they?
See also this issue ... [here](https://github.com/lizzieinvancouver/ospree/issues/297).

## Notes on 22 November 2019 update ...

The model with random species and phylogeneies on the slopes (and on the intercepts) drives the CIs of the fixed effects to overlap with zero (perhaps due to 'overparameterization'?). So not ideal.

Modelling the intercept only phylogenetic models for the slopes coming from the main BB model, we find differential phylogenetic structure in the sensitivities to each cue: photoperiod (&lambda; = 0.68) > forcing (&lambda; = 0.37) > chilling (&lambda; = 0.18).

Next steps involve:
- visualization of sensitivities in the phylogeny
- fitting a model with species,phylo on the intercept and only species on the slopes

Clarifications:
We had doubts regarding the shapes of priors plotted together with lambdas. Here what BRMS does (priors plotted come from the priors in the model):


`Among others, \code{hypothesis} computes an evidence ratio
#'   (\code{Evid.Ratio}) for each hypothesis. For a one-sided hypothesis, this
#'   is just the posterior probability (\code{Post.Prob}) under the hypothesis
#'   against its alternative. That is, when the hypothesis is of the form
#'   \code{a > b}, the evidence ratio is the ratio of the posterior probability
#'   of \code{a > b} and the posterior probability of \code{a < b}. In this
#'   example, values greater than one indicate that the evidence in favor of
#'   \code{a > b} is larger than evidence in favor of \code{a < b}. For an
#'   two-sided (point) hypothesis, the evidence ratio is a Bayes factor between
#'   the hypothesis and its alternative computed via the Savage-Dickey density
#'   ratio method. That is the posterior density at the point of interest
#'   divided by the prior density at that point. Values greater than one
#'   indicate that evidence in favor of the point hypothesis has increased after
#'   seeing the data. In order to calculate this Bayes factor, all parameters
#'   related to the hypothesis must have proper priors and argument
#'   \code{sample_prior} of function \code{brm} must be set to \code{"yes"}.
#'   Otherwise \code{Evid.Ratio} (and \code{Post.Prob}) will be \code{NA}.
#'   Please note that, for technical reasons, we cannot sample from priors of
#'   certain parameters classes. Most notably, these include overall intercept
#'   parameters (prior class \code{"Intercept"}) as well as group-level
#'   coefficients. When interpreting Bayes factors, make sure that your priors
#'   are reasonable and carefully chosen, as the result will depend heavily on
#'   the priors. In particular, avoid using default priors.`

## Update from Lizzie on whether brms models scale phylogeny (as pgls does in caper). 
Short answer -- seems like, yes it does. Estimates from brms model are most similar to pgls with lambda allowed to vary. Interestingly, caper estimates a larger lambda than brms does (below code from Lizzie's file pglsbrms.R on her laptop; not on OSPREE repo) ...

`library(ape)`
`library(caper)`
`library(brms)`

`# using brms vignette data `
`phylo <- ape::read.nexus("https://paul-buerkner.github.io/data/phylo.nex")`
`data_simple <- read.table(`
  `"https://paul-buerkner.github.io/data/data_simple.txt", `
  `header = TRUE`
`)`
`head(data_simple)`

`# run pgls models with and without allow lambda to vary`
`datsimp <- comparative.data(phylo, data_simple, phylo, vcv=TRUE, vcv.dim=3)`
`pgls.varlam <- pgls(phen ~ cofactor, data=datsimp, lambda='ML', delta='ML')`
`pgls.basic <- pgls(phen ~ cofactor, data=datsimp)`

`summary(pgls.varlam)`
`summary(pgls.basic)`

`# brms simple phylo model`
`A <- ape::vcv.phylo(phylo)`

`model_simple <- brm(`
  `phen ~ cofactor + (1|phylo), data = data_simple, `
  `family = gaussian(), cov_ranef = list(phylo = A),`
  `prior = c(`
    `prior(normal(0, 10), "b"),`
    `prior(normal(0, 50), "Intercept"),`
    `prior(student_t(3, 0, 20), "sd"),`
    `prior(student_t(3, 0, 20), "sigma")`
  `)`
`)`

`summary(model_simple)`

`plot(model_simple, N = 2, ask = FALSE)`

`# website says: The so called phylogenetic signal (often symbolize by lambda) can be computed with the hypothesis method and is roughly lambda=0.7 for this example.`
`hyp <- "sd_phylo__Intercept^2 / (sd_phylo__Intercept^2 + sigma^2) = 0"`
`(hyp <- hypothesis(model_simple, hyp, class = NULL))`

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