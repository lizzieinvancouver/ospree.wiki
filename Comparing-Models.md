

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

1. Look at chains for all models with study (mu, a, species, alpha)
2. Look at forcing by photoperiod interactions in OSPREE papers (are they additive?)
3. Finish running nacho's models
4. Distributions: we want to move forward with: negative binomial, truncated normal, and normal
5. Fit models with just Fagus and Betula with interactions- Lizzie, Dan, and Ailene did this. estimates had very large error for f, c, and p; interactions were negative. 

Take-home messages:
1. We will not include study in the model (models are not able to estimate this parameter consistently). This likely means that our models will be over-estimating the error around forcing, chilling, and photoperiod.
2. We will not include interactions in the models.
3. We need to decide which subset of data we want to use (all chilling, forcing, photoperiod? just exp? exp and ramped? all species? no crops?)
