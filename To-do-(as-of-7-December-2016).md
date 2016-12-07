# Finish cleaning the data!

1. Go through species list, make sure we're only working on woody plants - **Done**
2. Check that days to budburst is a fairly equivalent measure (**CC is leading**).
3. Calculate chilling, a 3 part process: (a: Calculate field chilling (from climate data we have); b: Calculate experimental chilling (from chilldays and chilltemp); c: Combine these two things into one column of total chilling (so we end up with three new columns)) ... **Ailene is leading ... VERY CLOSE!**
4. How much new data -- including how many new studies -- would we have if we added in days to flowering and other related flowering metrics? -- **NOT MUCH, but why not add it?**
5. Make up a new labgroup variable -- **Dan** see authors.R
6. Agree on common columns we'll use in paper; exclude worry on other columns. **Dan, check our work, we think it's ... Close to DONE!** -- see source/commoncols.R.
7. Create a common subset of the rows for the paper -- e.g., a file we source at the top of code for models etc. that tosses out non-woody species etc.. **Dan?**
8. Deal with species (new possible column for lumped species?): Species in M1 and M2 --> we probably should lump species into smaller groups -- by family? Or by a few species that are common and then 'other'? **Ailene**
9. Clean up respvar some more (see source folder): Someone should try to fix phenstageper.probonestudy to be usable. And double check all entries under notsureabout. **CC is leading**
10. Clean all common columns, see next list
11. Add in Zohner data

* Chilling has some final issues (incl. chilltemp, chilldays) **Ailene builds file, Cat assigns Nicole or Ryan?**
* Forcetemp has lots of non-numerics, see revisiting/revisit_temp.csv **Cat assigns Nicole or Ryan**
* Photoperiod_day has lots of non-numerics **Cat assigns Nicole or Ryan? at least for shortday, longday**
* Need to check all the rest of the common columns, especially when converting out of character!!! **Dan returns, extends his papers to revisit file for all columns!**

# Prep data for models
1. Look into collinearity issues (check all predictors)
2. Center all predictor data before running models .... (center and scale? To discuss)

# Understand our data structure better - Cat
We **really need** a way to quickly classify which sort of study is which ... some sort of table with the following filled out for each study: number of unique species; number of unique field sampling dates; number of unique photoperiods; number of unique forcing temperatures; number of unique experimental chilling; number of unique latitudes WITHIN study....

And we should summarize the above results. Which study designs are common or rare etc.?

# Build and run the models! - Dan and Ailene and others
* Change M1 -- Do we need latitude? We should simplify and we worry it's probably highlight confounded with field chilling. Maybe just do latitude analysis separately
* Do models for common data: M1 (days), M2 (percent), M3 (growth model? Would need studyID as random intercept).
* Refine M1. (Run on fake data, run on cleaned real data, change model as needed)
* Refine M2. (Run on fake data, run on cleaned real data, change model as needed)
* Build and refine model M3. (Run on fake data, run on cleaned real data, change model as needed)

NOTE! These model ideas are based on the fact that for woody species only, respvar.simple numbers:

percentbudburst: 3371

daystobudburst: 2827

growth: 1782

Less compelling numbers:

daystoflower: 227

flowernumber: 490

notsureabout: 688

other: 150

othernums: 64

otherpercents: 20



