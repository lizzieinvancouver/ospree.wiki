# Finish cleaning the data!
* Check all the issues for where we're at. We're getting there! I see light, I swear I do.
* Chilling has some final issues (incl. chilltemp, chilldays) **Cat: What's up here? Get the data entered!**


# Prep data for models (REVISIT at 26 January 2017 meeting)
1. Look into collinearity issues (check all predictors)
2. Center all predictor data before running models .... (center and scale? To discuss)

# Understand our data structure better - Done! Find under ~/analyses/output/studytype.table.csv
We **really need** a way to quickly classify which sort of study is which ... some sort of table with the following filled out for each study: number of unique species; number of unique field sampling dates; number of unique photoperiods; number of unique forcing temperatures; number of unique experimental chilling; number of unique latitudes WITHIN study....

And we should summarize the above results. Which study designs are common or rare etc.? Nacho & Cat! Good luck, have fun!

# Build and run the models! - Everyone!
* Change M1 -- Do we need latitude? We should simplify and we worry it's probably highlight confounded with field chilling. Maybe just do latitude analysis separately
* Do models for common data: M1 (days), M2 (percent), M3 (growth model? Would need studyID as random intercept).
* Refine M1. (Run on fake data, run on cleaned real data, change model as needed)
* Refine M2. (Run on fake data, run on cleaned real data, change model as needed)
* Build and refine model M3. (Run on fake data, run on cleaned real data, change model as needed)

NOTE! These model ideas are based on the fact that for woody species only, respvar.simple numbers (Cat updates after Zohner data entered):

percentbudburst: 3399

daystobudburst: 2580

growth: 2147

Less compelling numbers:

daystoflower: 182

flowernumber: 248

notsureabout: 688

other: 44

othernums: 471

otherpercents: 20

percentflower: 87

phenstage: 1844

thermaltime: 882



