# Model 1 (M1): Days to budburst

days to budburst ~ (chill/sp) + (force/sp) + (photo/sp) + (lat/sp) + 

(chill x force/sp) + (chill x photo/sp) + (force x photo/sp) + (lat x chill /sp) + (lat x force/sp) + (lat x photo/sp) + 

(chill x photo x force /sp) + 

(1/labgroup)

## Some important details on M1:
1. What to do about species vs. taxon? Ignore variety for now and just use genus_species (otherwise we end up pulling the data too much toward well studied cultivars and such!).
2. Chill will be a combined value of field chilling + experimental chilling
3. Labgroup -- will eventually be determined by some new work
4. Force is daytime forcing temperature (this ignores any thermoperiodicity)
5. Photo is daytime photoperiod during the forcing (ignoring all photoperiods during dormancy induction etc.)

## Update from July 2017 on taxon issues:
1. It's okay to include species as a level, as long as it has at least 2 dataset IDs, and as long force, photo and chill vary somehow.
2. Okay to collapse to genus, given the collapsed genus meets (1) just above, if there were multiple species of the same genus with a single datasetID (if however, in a genus there is one species with multiple datasetIDs and one species with just 1, you just remove the species with one datasetID). 
3. MAYBE?!! To Discuss ... Each species/taxa we do use must have 2 or more datasets representing at least 2 of the 3 predictors (chill, force, photo) ... ideal is 2 or more datasets representing all 3 predictors.

# Model 2 (M2): Percent budburst model

We would need days to be a major predictor, and we would probably need studyID or StudyID*expID because for many studies (that I can think of) we have many, many observations within each experiment.

How would we model study and species together?
* days|study/sp
* days|study x sp
* days|study_sp (make some new variable that concatenates both study and species)
 

We need to do some work before finalizing a model, specifically we should:
1. table(studyID, species) to get an idea of how unique species is within study
2. exploratory analysis of %budburst~days ... plots for each study.

Current model idea:

% budburst ~ (days|study/sp)+(days*force|study/sp)+(photo|study/sp)+(chill|study/sp)

% budburst should be a beta distribution (we think); some links on this [here](http://stats.stackexchange.com/questions/41536/how-can-i-model-a-proportion-with-bugs-jags-stan)

# Some more important details:
1. We study dormant buds only (as much as possible; we're not reporting results of dormancy induction studies etc.)
2. I am sure there should be more here!