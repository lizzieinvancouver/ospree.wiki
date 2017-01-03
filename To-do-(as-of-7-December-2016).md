# Finish cleaning the data!

1. Go through species list, make sure we're only working on woody plants - **Done**
2. Check that days to budburst is a fairly equivalent measure; any BBCH stage respvar are converted for use as days to BB if possible (**Done**).
3. Calculate chilling, a 3 part process: (a: Calculate field chilling (from climate data we have); b: Calculate experimental chilling (from chilldays and chilltemp); c: Combine these two things into one column of total chilling (so we end up with three new columns)) ... **Ailene is leading ... she will confirm - check issue #28; follow up with DanF about climate data**
4. How much new data -- including how many new studies -- would we have if we added in days to flowering and other related flowering metrics? -- **NOT MUCH, but why not add it?**
5. Make up a new labgroup variable -- **Lizzie and have someone enter as csv file** see authors.R
6. Agree on common columns we'll use in paper; exclude worry on other columns. **Re-visist as a group in January; see source/commoncols.R.
7. Create a common subset of the rows for the paper -- e.g., a file we source at the top of code for models etc. that tosses out non-woody species etc.. **Nacho!**
8. Deal with species (new possible column for lumped species?): Species in M1 and M2 --> we probably should lump species into smaller groups -- by family? Or by a few species that are common and then 'other'? **Lizzie**
9. Clean up respvar some more (see source folder): Someone should try to fix phenstageper.probonestudy to be usable. And double check all entries under notsureabout. **Still needs adjusting**
10. Clean all common columns, see next list
11. Add in Zohner data (Dan)
12. Organize github folders (Done)

* Chilling has some final issues (incl. chilltemp, chilldays) **Cat: What's up here? Get the data entered!**
* Forcetemp has lots of non-numerics, see revisiting/revisit_temp.csv **Cat re-evaluates and get fixed**
* Photoperiod_day has lots of non-numerics **Cat re-evaluates and get fixed**
* Need to check all the rest of the common columns, especially when converting out of character!!! **Nacho finds DanF's code (hopefully) and extends it to revisit file for all columns!**

# Prep data for models (REVISIT in January)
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

phenstage: 1192

phenstageper.probonestudy: 652

thermaltime: 882



