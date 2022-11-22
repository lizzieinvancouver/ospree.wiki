# They sound similar, but are they?
See also this issue ... [here](https://github.com/lizzieinvancouver/ospree/issues/297).

## Notes from 21 November 2022 
With Nacho, Lizzie, Jonathan 

**Baby, werewolf, silver bullet**  

**Baby**: Ecological forecasting  <br> 
**Werewolf**: Species diversity/variability  <br> 
**Silver bullet**: PMM

We discussed how the intro isn't quite sharp enough and realized we have a few too many werewolves. We have: species diversity/variability, multiple environmental cues and latent variability. That's a werewolf pack, as Nacho said. 

So we need to hone the intro to focus on:
* the baby (good ecological forecasting with climate change) and prioritize one werewolf (species variability)

That means things to add/focus are:
* Regular Bayesian mixed effects models do not give good species-level estimates -- they are too influenced still by sampling bias (and variance) 
* Alongside this, the original OSPREE paper (OG is Ettinger et al. 2020) is really focused the wrong question (which cue is biggest?) when it should be how do cues vary across species (so, instead of hiding it, we should highlight how much better this model is) 
* Bring in ED or other forecasting models that show the importance of species/functional group diversity
* Discussion: JD is already adding that the difference between cues is less than within one cue across species


## Notes from 17 November 2022 meeting
With Nacho, Will, Lizzie, Jonathan Davies

* We can interpret sigmas as a relative rate of evolution of the slope; it could be due to this model (constant rates) or late/early burst can also explain it 
* Plot posteriors of chill, photo, force lambda vs sigma
* Check that the simulated output is similar when x is z-scored
* What sort of lambda do we have here? Perhaps closest to Freckleton ... but it's on a correlation matrix (which no one does, not even) ... not a multiplier of the branch lengths (so not Pagel's lambda), not Ives (as he sets root trait to 0), Gallinat does it on multiple slopes and does not use a correlation matrix. But maybe we don't need to explain it ... Will can write a whole paper on it. 
* Have Will read the math and see if he agrees ... 
* 'Latent variable representing an interaction term' does seem a correct interpretation ... but maybe instead we say: 'we are looking at the evolution of response to environment,' and avoid 'interaction.'

## Notes from 8 November 2022 meeting
With Nacho, Lizzie, Jonathan Davies

_Reviewing our June 2022 meeting notes_

To do:
* work out variance difference per species with lambda estimated vs. lambda=0
* plot cues vs intercepts (Lizzie did [see here](https://github.com/lizzieinvancouver/ospree/blob/master/analyses/phylogeny/phylo_ospree_corplots.R))
* maybe also plot cues vs. cues (Yann asked me ... Lizzie did [see here](https://github.com/lizzieinvancouver/ospree/blob/master/analyses/phylogeny/phylo_ospree_corplots.R))
* comparison of sigmas using posterior distributions
* ask for help on getting lambda in PGLS explained vs our lambda (J goes on and on interaction) ...
* Relatedly, expand the intro part on previous work on phenophylo as justification and PWR is a justification for lambdas on slopes (non-stationarity) [Side note: PWR could be used as a way to find out if you need to fit something like our PMM.]
* drop gymnosperms as we do not have enough of them
* on that note, check what the gymno experiments are like (Lizzie)
* mv lamba=1 to supp
* revise pg 11 (clarify what the variance is)
* table of lambda=0
* try to get delta running... (Lizzie/JD)
* Or use the tree we have, evolve two traits with early and late burst and see if you capture them as separate sigmas in test code. (Lizzie/JD) -- Done, see [issue here](https://github.com/lizzieinvancouver/pmm/issues/22)


Trouble with sigma is that it's just a rate, so it will vary depending on your natural units. But if they're all z-scored traits, then can we say anything? Jonathan still thinks no, they're meaningless. **But they're also the exciting part of the paper.** If you get different sigmas across the same tree with different z-scored traits, then the assumption that Brownian motion must be constant across the tree ... which is the result we have. (And why we wanted to fit the early vs. late-burst models).

Writing notes from June 2022 meeting -- Nacho has a bunch. 

## June 2022 around IBS
With Nacho, Lizzie and Jonathan ... lots of the early-late burst sims came out of this discussion, but Nacho has most of the notes. 

## Notes from 5 October 2021 meeting
With Nacho, Geoff, Lizzie, Will Pearse, Jonathan Davies

**How to pitch paper?**

Will says:
* Frame as evolution of responses: focus on biology, evolutionary constraints on biology, some lineages do this, some do that. (Cold temperatures evolve more that warm, says Lizzie.) Sex up the method in this one! Counts as a sexy method since not many people can do this.	
* Could easily be a hardcore methods paper, he thinks it could sail in at Methods. Said 'easily' a lot.
* 'Phylogenetic natural history' (re-read Uyeda paper on this)

JD says:
* There's a challenge when you have species-specific evolving responses over the tree. Every trait might have a different response, but PGLS just squeezes everything, but sometimes we really need to unpack. (Similar to PWR -- letting each lineage and each trait and component of a trait have its time in the sun. (Highlighting these sort of data and they need a solution and we provide ONE solution ... don't say the solution, juts one resolution. )
* A good example of this is phenology.
* Here we provide a new method to address this.
* So the setup is to identify the challenge (in a broad way) and give phenology as an example. (Lizzie adds: You can tuck in at the end that even beyond this identified problem, lots of folks should be doing this.)

Rob Freckleton has a paper where he retrofits PGLS to try to do this (says Will, [here's the link](https://besjournals.onlinelibrary.wiley.com/doi/full/10.1111/2041-210X.13164))... it's painful.

**How to interpret lambda?**
* Yes, you can definitely describe as Pagel's lambda.
* Pagel's lambda is an operator, not a process.
* No one says it out loud, but we call it lambda because it's a shrinkage term. 
* It roughly varies between 0 and 1 and it's something you apply to.

Slight debate over how to interpret model (latent variation a la PGLS or GP model with species as grouping factor): You have an overall estimate of each cue, and latent variation around that and asking if there is phylogenetic patterning in that variation. 

Jonathan suggested something about fixing something (the lambda?) such that the tree does not change. (Lizzie did not understand this. Will seemed to and talked about BRMS saying the sigma is not multiple across everything, and the overall structure of the phylogeny can affect the lambda values; so, for example, older phylogenies always look the same.) 

Will mentioned a new Ives paper (phylogenetic logistic regression) that has perhaps a new definition of lambda. (Yay! One more to rule them all.)

JD suggested running this on the real data also I think (Geoff seemed to follow):
	`fitContinuous(spetree, intercepts, model="lambda")`

To do:
- check residuals with this model (real data)
- check the two outliers in the species chilling responses (drop them and make sure results are fairly robust)
- make sure the plots are super interpretable (what to call them?)

## List of tasks for March meeting on phylogenies

- Compare coefficients across models and species subsets

- Consider exploring other metrics of phylogenetic signal (e.g. unbiased Blomberg's K) 

- Fit a PMM model at the generic level, where species variation is analogous to intra-specific variation in Joly et al. (2019). Doing this would help determining if varying estimates across species subsets has to do with the statistical power of the analyses. 

- Explore simulations (i.e. simulate BM traits, collapse terminal branches, compute H2, repeat) to better understand how PMM is affected by polytomies.



## Refs

Some good refs (older, hopefully people can add newer):

Austen et al. 2017, New Phyt, [Paradox of early flowering](https://nph.onlinelibrary.wiley.com/doi/epdf/10.1111/nph.14580)

Davies et al. 2013, Journal of Ecology, Phylogenetic conservatism in plant phenology (Lizzie is biased but she thinks this paper does a good job of discussing why and how it's hard to separate geography from phenology and what that matters to assessing the phlyogenetic signal)

Munguia-Rosas et al. 2011, ELE, Meta-analysis of phenotypic selection on flowering phenology suggests that early flowering plants are favoured -- this paper has a lot of issues: they think that they found selection for earlier-flowering but it disappears when corrected for phylogeny so that means we just have a massive bias in the species we study -- I think this is an important point in the phenology literature where so much is focused on Fagus for example, anyway (I can send a marked up PDF) and it is prevalent in the literature so worth citing.

Ackerly et al. 2009, PNAS, Conservatism and diversification of plant functional traits: Evolutionary rates versus phylogenetic signal -- always good to cite and re-read when thinking on signal

Bolmgren & Cowan 2008, Oikos, Time - size tradeoffs: a phylogenetic comparative study of flowering time, plant height and seed mass in a north-temperate flora (really good paper)

Kochmer & Handel, 1986, EcoMonographs, Contraints and competition in the evolution of flowering phenology -- classic, original work on this topic (but for flowering)

Willis et al. 2008, PNAS, Phylogenetic patterns of species loss in Thoreau's woods are driven by climate change -- just a classic to cite about phylogenetic signal and phenology

[A global test for phylogenetic signal in shifts in flowering time under climate change](https://besjournals.onlinelibrary.wiley.com/doi/10.1111/1365-2745.12701) -- this paper does their stats wrong to the point that the findings are almost definitely wrong, but it's another good example of why to care about phylogeny and phenology

[Zohner et al. 2017, ELE, Spring predictability explains different leaf‐out strategies in the woody floras of North America](https://onlinelibrary.wiley.com/doi/full/10.1111/ele.12746), Europe and East Asia -- here's how Montgomery et al. 2020 review this paper: "There is growing evidence that suggests interannual spring temperature variability (STV) influences regional strategies in phenology (40). Species from areas with high STV have higher chilling requirements to ward against inappropriate leafing and subsequent frost damage (40). In addition, research suggests that regions with warmer, earlier springs house species with greater extent of photoperiodic control (29). Both high chilling re- quirements and photoperiodic control will constrain phenologi- cal shifts in response to climate change."

Note the methods for Zohner paper refer back to a lot of other phenology papers; which refer to "Bayesian models for comparative analysis integrating phylogenetic uncertainty" https://bmcevolbiol.biomedcentral.com/articles/10.1186/1471-2148-12-102 This paper is about multiple trees, which I don't think is critical to our analysis, I can't tell if they then apply PGLS or PMM....

[Zohner et al. 2016](https://www.nature.com/articles/nclimate3138) is also relevant I think

## More notes from Lizzie (15 Feb 2020, from chatting with J. Davies today and some notes from Nacho's email on 26 Feb 2020)
- Lizzie's take-home: I am not sure how useful our small subsets of data are (e.g., these 30 species we like the data from as they have multiple studies or such) -- these seemed useful for the budburst paper, but may be more confusing than we want here because we could instead be using natural cuts along the phylogeny. 

- JD suggests we fit models where we: Prune the tree to get rid of polytomies. Prune to genus, fit the phylogeny and genus in PMM -- treat species as intraspecific noise (do not include 'species' as random effect or anything). If it's a power issue, we expect the mean estimate to be the same here -- but the noise to go up. (You can also iteratively prune taxa, but that's a pain with complicated models.) _Otherwise ..._

- With few species h2 for photoperiod is strong, suggesting deep evolutionary constraints ... but h2 weakens as you add species, that is, as you look within genera species appear highly variable -- this could be true or could be because phylogeny is less accurate towards the tips. _Nacho says, "Not necessarily true (photo strengthens with fewer species) - with the HQ subset of species, photo goes down again..."_

- We don't know how h2 term in PMM is affected by polytomies (we do know how Blomberg's K is affected by polytomies)

- If you want to go deep into the PMM: Simulate a trait down the tree (with Brownian motion), see what happens in PMM when you collapse terminal nodes, randomly resolve them etc. and see what happens. (This is cool, but not manuscript-relevant agree Nacho and Lizzie.)

- Are the effects of force/photo/chill estimates fairly consistent across different data subsets? If so, we could say the model is robust at this level but the h2 is variable and thus we should be careful to interpret these (as many do). _Nacho says, "I think this is the case indeed and guess we should make this point in the paper."_

- Note to self: Given how BRMS works, it's hard (impossible) to run models without species (use species means) but with phylogeny

- Last thoughts from JD: "This is hard."

## More notes from Lizzie (8 Jan 2020, from chatting with J. Davies on 30 Dec 2019)

Some models to guide these notes:

(1) bb ~ alpha + forcing + chill + photo + phylogeny

(2) bb ~ alpha + force + phylogeny

(3) bb ~ alpha + phylogeny

A big idea with phylogeny in eco-evo lit is that phylogeny acts a latent parameter to suck up excess variation by accounting for important stuff you didn't measure (the idea being that that important stuff correlates with the phylogeny). So, it would interesting to test this (assuming we see low phylogenetic signal in our models, do we? which would mean we can sort of assume we have most of the relevant predictors -- see eqn 1): if we drop predictors from our model do estimates hold? For example, if we compare eqn (1) to eqn (2) does forcing effect stay somewhat similar? (Or even eqn (2) versus (3)?) We expect they would *if* phylogeny is acting as the latent parameter we expect it should (but Lizzie notes that here it's experimental treatments, not species traits or such, so it's pretty messy).

Talking with JD he also suggested we can plot estimated BB from of eqn 1 (i.e., plug in values for force/chill/photo and get bb dates) on phylogenetic tree and that it's not circular (but then he said he wanted to think on this more). And also plot chill, force, photo estimates from this model. 

## Notes from Lizzie (17 Dec 2019)

In 'Phylogenetic conservatism in plant phenology' (Davies 2013, Journal of Ecology) we try to tackle phylogenetic signal in phenology across sites it's still a little unsatisfying. The more recent paper by Rafferty (2017, A global test for phylogenetic signal in shifts in ﬂowering time under climate change, Journal of Ecology) using identical data and questionable methods is even less satisfying.

So we have a big chance here to model the cues, instead of the resulting phenotype and I think we should really push that (does anyone know of a similar study that does this? For example, growth per g of nitrogen or such?). One way I suggest we do this is by including both:
(a) phylogenetic signal on the cues (which we have).
(b) phylogenetic signal on the outcome of the cues -- that is, we could calculate budburst day given our model (maybe a model without phylogeny?) under perhaps two scenarios: 
	(b1) High chill, long-ish photoperiod, and moderate forcing (regular scenario)
	(b2) Low chill, shorter photoperiod, higher forcing (climate change scenario)
The trick will be first, which model to use to calculate these values and how to keep the paper then logically consistent. 

Some questions we need to answer:
(A) How do we approach wanting to use species-level output from the models and wanting to fit phylogenetically-informed models? I think our current approach of using phylo-corrected and uncorrected models is fine, but we should discuss.
(B) How do we want to pitch this paper? About phenology? About moving beyond phenotypes?
(C) Do we want to compare North America and Europe somehow? 
(D) Do we want to add any traits or range stuff?
(E) Can people add refs? Especially recent refs and refs about leafout and budburst? We also should have some refs on WITHIN-species variation.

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