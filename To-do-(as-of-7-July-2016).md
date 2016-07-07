# Finish cleaning the data!

1. Go through species list, make sure we're only working on woody plants - **Done**
2. Check that days to budburst is a fairly equivalent measure (CC is working on).
3. Calculate chilling, a 3 part process: (a: Calculate field chilling (from climate data we have); b: Calculate experimental chilling (from chilldays and chilltemp); c: Combine these two things into one column of total chilling (so we end up with three new columns)) ... Ailene and Dan -- VERY CLOSE!
4. How much new data -- including how many new studies -- would we have if we added in days to flowering and other related flowering metrics? -- NOT MUCH, but why not add it?
5. Make up a new labgroup variable -- TO DO
6. Agree on common columns we'll use in paper; exclude worry on other columns. Close to DONE -- see source/commoncols.R.
7. Create a common subset of the rows for the paper -- e.g., a file we all use that tosses out non-woody species etc..
8. Clean all common columns, see next list


* Chilling has some final issues (incl. chilltemp, chilldays)
* Forcetemp has lots of non-numerics, see revisiting/revisit_temp.csv
* Photoperiod_day has lots of non-numerics
* Need to check all the rest of the common columns, especially when converting out of character!!!


Look into collinearity issues

Species in M1 and M2 --> we probably should lump species into smaller groups -- by family? Or by a few species that are common and then 'other'?




Change the models?
* Do we need latitude? We should simplify and we worry it's probably highlight confounded with field chilling. Maybe just do latitude analysis separately

Center all predictor data before running models .... (center and scale? To discuss)

Do models for common data: M1 (days), M2 (percent), M3 (growth model? Would need studyID as random intercept).



Build and refine model M3. (Run on fake data, run on cleaned real data, change model as needed)

Refine M1. (Run on fake data, run on cleaned real data, change model as needed)

Refine M2. (Run on fake data, run on cleaned real data, change model as needed)


We **really need** a way to quickly classify which sort of study is which ... some sort of table with the following filled out for each study: number of unique species; number of unique field sampling dates; number of unique photoperiods; number of unique forcing temperatures; number of unique experimental chilling; number of unique latitudes WITHIN study....

And we should summarize the above results. Which study designs are common or rare etc.?





1. Go through species list, make sure we're only working on woody plants - **Done**
2. Check that days to budburst is a fairly equivalent measure (CC is working on).
3. Calculate chilling, a 3 part process: (a: Calculate field chilling (from climate data we have); b: Calculate experimental chilling (from chilldays and chilltemp); c: Combine these two things into one column of total chilling (so we end up with three new columns))
4. How much new data -- including how many new studies -- would we have if we added in days to flowering and other related flowering metrics?
5. Make up a new labgroup variable
6. Make up the models in Stan!
7. Fix all the remaining issues with the papers
8. Look into collinearity issues