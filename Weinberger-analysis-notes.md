**Problem**: One common method for varying chilling treatment in budburst studies of woody plants is to collect twigs on consecutive sample dates during the winter (twig samples collected later in the winter would experience more chilling; e.g. Polgar et al 2013, Weinberger 1950). Studies typically use meteorological data from a nearby climate station to then calculating the chilling accumulated on different field sample dates. Studies do not generally calculate forcing or photoperiod changes that would also vary across field sample collection dates. Thus, the importance of chilling may be overestimated in these "Weinberger method" studies, compared to growth chamber studies that are able to isolate chilling treatments from forcing and photoperiod treatments.

**Question**: Do Weinberger method studies and experimental chilling studies yield different results in identifying the role of chilling, forcing, and photoperiod on budburst dates in woody species?

**Hypothesis**: We hypothesize that study method will affect estimates of the role of chilling, forcing, and photoperiod. 

**Approach**: Here are a few approaches we discussed:

1. _Categorical variable for chilling method_: Add a column for "chilling method" to ospree_clean_withchill_BB.csv, to identify experimental versus weinberger chilling methods (some studies may use both). Use the budburst model M1 (which includes chilling, forcing, and photoperiod plus all 2-way interactions) and add "method" as a categorical fixed effect, plus its interaction with chilling, forcing, and photoperiod and all 2-way interactions. OR perhaps just interact chilling method with chilling?
2. _Continuous variable for chilling method_: Add a column for proportion experimental chilling (Exp_Chilling_Hours/Total_Chilling_Hours). Use the budburst model M1 (which includes chilling, forcing, and photoperiod plus all 2-way interactions).  and add proportion experimental chilling as a continuous fixed effect, plus its interaction with chilling, forcing, and photoperiod and all 2-way interactions. OR perhaps just interact proportion exp chilling with chilling?

* Regardless of using 1 or 2, we could add species only at the **intercept level.** 

## Next steps:
1. See bb_weinberger.R for starter code
2. Look at output/studytype_withBB.csv and see which studies only manipulate fieldsample date and which only manipulate expchill (as a start).
3. Make a list of these studies, with a column for 'study type' (exp or fieldsample) ... then run a model!


