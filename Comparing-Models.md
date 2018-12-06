

OSPREE Retreat 4 December 2018

**Going through models_bb_compare**

Observations we made about the model output:

1. Study models are no good! (wandering chains)
2. Sigma for cues goes down with study added
3. Interactions are not what we expect (especially for forcing by photoperiod)
4. Different distributions do not yield dramatically different estimates for cues (so we think normal is fine)
5. when we include experimental photoperiod only, estimates for photoperiod change (compared with natural photoperiod)
6. The interaction terms seem to be unstable- we think we may not want to include them

Tasks related to models:

1. Look at chains for all models with study (mu, a, species, alpha)- done they are wandering a lot
2. Look at forcing by photoperiod interactions in OSPREE papers (are they additive?)- we don't need to do this anymore since we're not including interactions in our models
3. Finish running nacho's models
4. Distributions: we want to move forward with: negative binomial, truncated normal, and normal- we have decided to stick with normal
5. Fit models with just Fagus and Betula with interactions- done- Lizzie, Dan, and Ailene did this. estimates had very large error for f, c, and p; interactions were negative. 

Take-home messages:
1. We will not include study in the model (models are not able to estimate this parameter consistently). This likely means that our models will be over-estimating the error around forcing, chilling, and photoperiod.
2. We will not include interactions in the models.
3. We need to decide which subset of data we want to use (all chilling, forcing, photoperiod? just exp? exp and ramped? all species? no crops?)
Note: we have not included this particular combination of species in our previous model runs.

**5 December 2018**
We decided to move forward with the normal distribution because we think the negative numbers are biologically meaningful. (Cat fit the truncated normal distribution. It had a stronger chilling effect than the normal distribution.)

_Species data:_ we decide that we want to:
1. Combine species such that each complex has more than 1 studies (throwing out genera that have only one study). this is important because we are not able to include study as a random effect. 
2. We do not want to include crops (including Ribes). This we will throw out Ribes, Malus, Actinidea, and Vitis. 

_Treatment data (c,f,p):_ Things that we noticed:
1. Removing ramped data increases effects sizes of c,f and especially p (because it is a lower effect to start with). 
2. we need to compare experimental vs nonexperimental chilling ... we did this, Fit models with exp vs nonexp chilling, as well as comparing  chill (utah) vs. chill.port (chill portions)- and found we do not have enough data for comparisons (3 species have exp chilling and only 7-9 studies, and the models fit poorly ... divergent transitions and nonsensical results0

To do:

2. Clean up bb_stan_leadin- ALL
3. Fit main models with new species complex (no crops, without one cue restriction)- Lizzie
4. Find studies that manipulate forcing and photoperiod during day and night (to explore impacts of covarying temp and photoperiod treatment)- Cat
5. 
6. Add flag for Weinberger method (and eventually add Weinberger model)- Dan

Other (nonmodelling tasks) to do:
1. Read photoperiod paper- ALL
2. For range papers: we need to pull range-wide daily climate data to calculate chilling from October-March for each gridcell within the range and forcing for March-May for each gridcull. We will calculate mean and standard deviation of chilling and forcing across the range for species.- Nacho
3. Add data from Flynn paper for the phylogeny- 
4. Ask jonathan about the phylogeny- Lizzie
5. Think about what studies to include in the phyogeny- ALL
6. We could at some point add back in the rows removed by other.treats in bbstandleadin
