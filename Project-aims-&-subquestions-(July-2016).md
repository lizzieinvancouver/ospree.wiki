# Overall aim: 
To understand how:
* photoperiod
* forcing temperatures
* chilling
* provenance (aka latitude for us)
* species
* labgroup (related to studyID and/or first author)

affects phenology -- specifically, days to budburst and percent budburst

# Subquestions
## Subquestion 1 (SQ1): Do any answers we find vary by the method 
That is, controlling chilling completely or using Weinberger 1950 (ref below) to estimate it

Prediction: Weinberger methods may overestimate chilling effect and underestimate photo and forcing effects compared to controlling all completely.

### How to test this: 
Divide the data into two subsets: Ones with chilling completely separated from photo and forcing and ones with Weinberger methods -- run model 1 (M1) and see how different the responses are. 

If needed, run M1:
* MINUS lat and labgroup (just to make life easier)
* PLUS new predictor variable of method (Wein1950: yes/no) as main effect with all interactions

## Subquestion 2 (SQ2): How we can we estimate latitude (provenance) effects? 
### How to test this: 
(Step 1) Look for collinearity of predictor variables (VIF of 5-10 or above?) ... aka check out bias.

(Step 2) Run Model 1 with all data and with only the datasets where latitude was truly crossed with photo and/or temp (we didn't really discuss the crossing, beyond needing the crossing with latitude)

(Alt. 1) Add lat/long to look for spatial responses?

## Subquestion 3 (SQ3): How much does labgroup affect our results?
### How to test this: 
First, we decided not to try to use studyID or such as we think there will be MAJOR confounding with other variables (e.g., model will not know if it should load 24 hour photoperiods or certain species onto the labgroup or onto species or photoperiod).

Instead we decided to create a labgroup variable that will be trying to combine studies with the same main author (TBD how to do this). 

We will then add labgroup to the model as a random intercept.

We should probably worry about whether it will be confounded with latitude!

refs! 
Weinberger, JH, 1950. Chilling requirements of peach varieties. PNAS.

## Additional subquestions (ASQ): More ideas as of December 2016
### How much work would it be to add traits? (Use TRY?)
### Build phenological models with the data-rich species!
