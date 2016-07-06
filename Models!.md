# Model 1 (M1):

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

# Model 2 (M2):

percent budburst model: needs some thinking -- we would need days to be a major predictor, and we would probably need studyID or StudyID*expID because for many studies (that I can think of) we have many, many observations within each experiment

# Some more important details:
1. We study dormant buds only (as much as possible; we're not reporting results of dormancy induction studies etc.)
2. I am sure there should be more here!