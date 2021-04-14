[The main (original) wiki page](https://github.com/lizzieinvancouver/ospree/wiki/Ranges)
## Update as of April 14 2021
* Fix North America models
* Decide how to visualize these model and do it
* Conceptual figure or simulations about why intra-annual variation select for strong secondary cues?
* Flesh out (flush out?) the gg2lf vs stv comparison idea and make some graphics for it
* write paper
* win Nobel prize for it

## Next meeting is TBA (9am PDT // noon EDT // 6pm Spain)

## Meeting on 30 October 2020 (everyone including Ranger Ben)
* Subsample to the species with really different ranges and see if this changes 
* Better design would be same range sizes, different locations... and if that did not back it up, then maybe the cues are not shaped by the range or ...
* ... our response variable is very noisy (Ben says this is what he meant by 'lack of biology on the climate side of things')
* ... it could be local adaptation, it could be phylogeny, it could be that when a species leaf/flower matters more (early versus late species) or the cues are really complex or it's the temperature from X thousand years ago that matters
* Do some pairwise species comparisons (do all species and look at differences in ranges) to get the biggest comparisons
* Try to figure out why different answer than Zohner 

## Tasks before next meeting: 
* Nacho will update the synthesis file for n(sample size) where n is all non-NA and non-zero files (or effectively NA, e.g., 180 days for last frost). 
* Nacho will write [how we did spatial/temporal](https://github.com/lizzieinvancouver/ospree/issues/383)
* Dan will start a document: [using cheap approach but with model lines](https://github.com/lizzieinvancouver/ospree/issues/384)
* Cat will work on issue #379 (and see next point) and also continue work on [pop model](https://github.com/lizzieinvancouver/ospree/issues/382)
* Lizzie and Cat will work on species selection (https://github.com/lizzieinvancouver/ospree/issues/379)... Lizzie can write it up once Cat confirms it's working
* Lizzie will update plots to answer question -- do temporal and spatial variability correlate? (done)
* Lizzie will get a meeting with Ben Cook (not 22 Sep, best for Dan Monday (not 3pm EDT) or Thursday 11 onward, or Tuesday at 11-1pm, but busy at 1pm) 
* Plot geographic_influence by continent (Dan)
* Compare answers using just two datasets (one from each continent.... use a study with max species on each continent --[see this issue](https://github.com/lizzieinvancouver/ospree/issues/385))

## Meet with Ben (1 Oct 2020, with just Lizzie)
- First question: are we averaging grid cells or are we weighting by area? For species that cover a broad latitudinal range, if you don’t weight the average by the size of the gridcells, then your answer is more heavily weighted by what’s happening at the higher grid cells.
- At first blush, spatial (mean at each location, then SD across space) and temporal variability (SD across years at each site, mean of SDs over space) is fine
- We walked through GDD to last frost, he thinks the two metrics make sense. 
- Concerns about weighting by density etc.. Address by looking at certain species? Or sample points within the range (sample 10,000 times and draw the points on x axis over and over to see if it’s robust)?
- What’s the null model? 
- Can we start with a set of species that are really similar? And a subset of species that have really different ranges (and we know their ranges are characteristic of their densities)?

## Meeting notes with Ben (29 Sep 2020)
- Many of our hypotheses depend on variability, but there are multiple scales of variability 
- Challenge is disentangling: spatial or within-year or year-to-year variability
- What is the window for chilling? Should we do chill until last frost? Should we calculate all as values relative to GDD?
- SDS-Europe figures represent the storm track -- Scandinavia and Europe -- and Oceanic versus continental 
- But all will be sensitive to the climate that you choose ... but how much of a change you'll see depends on how big a difference it is. 
- For min temps, the ocean influence is probably more important in winter and spring. Incoming energy is really low so climate is dominated by incoming air flows. 
- NAM plots are all about the jet stream (where does it move around do you get bigger year to year variation)
- He'd have to look, but he thinks temperature variability is higher in NAM compared to Europe because even if you shift the jet stream around it's still coming off the Atlantic. Could look at SD of monthly temperatures from CRU for Europe and  
- The bridge that is not built yet is how are these variables related? We're assuming chill and forcing are separate. 
- Can you pick species that cover the same climate space in Europe as in North America? (Can we somehow normalize the climate space?) 

## Meeting notes from are 9-10 September

* Nacho checked his work versus Dan's (previously: geo.mean and geo.sd was taking means across geographic cells, where each cell was already averaged for years ... so the Zohner-equivalent would be geo.STV)
* Cat's issues with strips at a certain longitude are just visualization issue (looks fine in QGIS so probably is fine)
* Nacho figured out what is up with LOW variation in plots STV x GDD last frost for Europe -- was a coding error and is fixed now

We also ...
* Discussed the paper -- we have a null results cue paper and a interesting things about climate variability etc. paper, they could be merged or separated, and one could be the focus (to merge it seems like cues should be focux?)
* We discussed that a good null results cues paper would hinge on  ... (1) Knowing why we differ from Zohner and/or (2) Sort of related to 1 figure out a population or phylogeny effect.... Can we group within NA by climate rubicon?
* more reasons our findings might differ: we have a weird subset of species for each continent (but that's hard to test) ... STV is more different across continents... and it doesn't correlate that much with GDDlast frost

Try to frame paper a little... a few notes from last meeting on that.. are the next bullet points
* Paper has any 2 of the 3 pieces (cue versus geographic range, geographic range stuff versus climate, cue versus climate) or all 3?
* Maybe questioning some basic hypotheses people have and believe but never test (chilling is higher where its colder, STV captures plant-important variation in last frost... we found GDD last frost was not related to STV as best we can tell)
* Side point: Temporal and spatial variability do NOT correlate (at least in Europe)
* Side-side point: Calendar time adds spatial variation that may not be biologically meaningful (compare variation in some of our metrics with GDD to last frost)

Other stuff done/ticked off by this meeting:
* Nacho and Cat: Added a few species see [issue here](https://github.com/lizzieinvancouver/ospree/issues/379) or make notes on why NOT to add them. 
* Dan does new (multi-parameter) models using just mean estimates from posteriors: Ran in lmer and did not show much.

## Notes from 19 August 2020
* Discussed a few things, main one to remember is that if we decide to estimate some of our climate models WITHIN species (using pop data) we need a plan for minimum data for it before we query OSPREE.

Reviewed these tasks...
* Nacho plots STV x GDD last frost
* Figure out NA climate data snags and re do all plots (email everyone before)
* Dan does new (multi-parameter) models (and emails everyone before)
* Lizzie and Dan work on intraspecific variation model
* Lizzie works on issue #379 -- and comes up with new flags for this paper...finalizes methods

## Notes from 5 August 2020!
* Multi-cue: If you have variable forcing across range (or across time at one site) and high chilling then you want a high photoperiod cue ... we would then expect a chill cue ~ chillinrange x GDDuntillastfrost (Dan predicts it as a super-additive). You can make the same argument for forcing cues: force ~ chillinrange x GDDuntillastfrost. We decided to just run them (it's only four models, run NA and Europe separately for now). 
* Discussed population model, decided nested is best and plan for Lizzie to figure out species with >1 pop and >3 (or 4) pops and email to Dan to work on more.


## Notes from 22 July 2020

Discussed: *If* we think we should find trends, then what could dilute a signal? 
* High intraspecific variation.... 
* Phylogenetic effects
* Multivariate space that has shaped the cue system that our hypotheses do not cover. 
* What about community effects? If we think it's community effects, could we not point out that we have major clusters of species in our force x climate plots and -- if they co-occur -- doesn't this suggest that they are using different cues? Could we estimate range overlap and see if cues diverge (or would this be very tricky since small range species would be much more likely to overlap)? We need to remember to write up what we have found before going too far down another path. 

We also reviewed:
* Nacho worked on out what is up with MeanTmins std dev in Turkey or at least re-colors so we can see variation there: See STV_colorscale.png (re-colored so we can see variation there) - yes there is still a gradient
* Dan made cheap cue plots with means (instead of SD) and all cue x climate plots for NA -- not much there, but need to update
* Dan made the cue x geographic plots for all species (break out Europe and NA, need to add altogether) -- not much but need to update 
* Someday: For Dan's cheap plots -- try Cat's code for upper/lower 10% (these are the lat centroid, lat min and lat max by cue plots)
* Someday: Cat makes more joint model progress



## Meetings 8-9 July 2020 

### Notes 9 July 2020
Nacho's maps (continental_climate_variation.png)
* SDev.Tmins mean -- average (across years) of the SD of the minimum temperatures (get SD of each year and then take mean) ... months should be March 1 - May 31 
* MeanTmins std dev -- SD of meanTmins (similar to STV we believe) 
* MeanTmins std dev -- Nacho will check on Turkey having a stripe
* We discussed how low GDD before last frost is and how little geographic variation it has, suggests our climate-by-fixed-months approach could be very bad for asking geographic questions. 
* Also discussed how rare false springs may be, could be really important to species but rare enough that hard to estimate with just 60 or so years of climate data.

Nacho's correlation plots
* Temporal versus spatial (geo) means (see fig) Temp_vs_Geo_climatevar_EUsps of the climate variables -- these are NOT correlated; some weird outlier species -- are they same ones across figures and which are they?
* Spatial correlations (Climate vs latitude_geo.means) -- stronger correlations here, but in part because we used fixed calendar windows where you will see geographic trends (e.g., for some min temp variables, if we capture post-spring in western Europe climate is stable, if we capture shoulder-season in Scandinavia it looks variable)
* Temporal correlations (Climate vs latitude_temp.means) -- show two groups of species (would be interesting to know what they are) 

Dan's plots:
* Not much evidence of our hypothesis
* Looked at range_startend_cues.pdf and decided we should continue to do these as they are informative (and range_size_cues.pdf, but decided those metrics less important)

### 8 July 2020
* Dan showed plots that temporal and spatial variability don't necessarily go in the same direction 
* Nacho made amazing plots for European species, but wants to check some weird issues in the SD plots (northern areas showing stairstep pattern)
* STV (Zohner) SD of the mean minimum of March-May (higher STV is lower predicatbility) ... Our MeanTmin is Mean tmin across March-May (upper right of SDS and lower left of Means should be the same), but looking quickly GDD versus last frost does not agree 
* Cat has been doing a ton of work on the joint models -- we talked about some changes to trouble-shoot current issues



## Meetings 8-10 June 2020
### Tasks for 10+ June 2020
* Dan adds model lines to his latitude data plots ... 
* Dan looks at range extent and variability for the European data
* Cat and Nacho working on NA climate; and Nacho makes plots -- see below!
* Cat keeps working on joint models
* Lizzie works on which species go in model and how 
* Dan cleans up the ranges folder 
* Which climate to plot? GDD, GDD.lastfrost, SDev.Tmins, mean.chill.utah, mean.chill.portions
* Maps of cues across ranges -- climate temporal variability (trying to understand how how much does latitude --mean-midpoint, max, min, extent -- predicts climate temporal variability)
* Maps of cues across ranges -- climate means (trying to understand how how much does latitude --mean-midpoint, max, min, extent -- predicts climate temporal variability)
* Does temporal variability predicts spatial variability? If so, we can skip over looking at spatial versus temporal variability so much. 
* Try to understand what latitude extent captures also ...

### Tasks for 9 June 2020
* Cat posts a [species list](https://github.com/lizzieinvancouver/ospree/blob/master/analyses/ranges/speciesbycontinent.txt) with NA versus Europe info
* Cat keeps working on joint model and changes range estimates to be done as fixed effects by species (not partial pooling, for now at least)
* Lizzie does main OSPREE models but splits the slopes for NA and Europe species 
* Nacho keeps working on the climate but adds a few things (see below)
* Dan makes a diagram or fake data or something to explain why our current metrics (mean and SD of each year across range for each year) likely capture spatial and interannual variation
* Dan manipulates posteriors to look at NA/Europe and also all cues by latitude

We think it would be good to:
* Do cues x latitude models and see what we find
* Then do climate of cues (the climate-cues across the ranges we have now) 
* Then do some models of OSPREE-estimated cues x climate-range-estimated cues

Our hypotheses ([see slides from spring here](https://drive.google.com/file/d/1REk-__3XUF0IITLZEBOhjKzm4-BzCtR0/view))
* We like our latitude ones as sort of null or current models out in the lit
* Otherwise we basically predict that species should have forcing cues, but if there is high variation in forcing then you need more cues (High variability in one cue should lead to dependence of other cues) ... this hypothesis could come from two places 
* We discussed a two step hypothesis where if one cue is variable, you should have another cue but only if that cue is reliable (i.e., only add chilling if chilling is consistently met (low variance) most years)

**Are we talking inter-annual or spatial variation?** <br>
We decided maybe **both!** You can both evolve multiple cues to deal with interannual variation or to deal with climate variation across a range (so maybe your range covers the Mediterranean and you don't need chilling, but you have it because it works in the part of your range in Germany). We think this means you could model using the max(var(temporal), var(spatial)) as the predictor. 

We spent a while talking about Zohner ... **Zohner's STV hypothesis** should depend on within year variability (not between years) because it is getting at warmth, then frost, right? 

We decided to add these two metrics to our climate data so we can test how frost and STV compare to what we're looking at:
* STV (take mean of each month's minimum from March-May, then take SD over years)
* Calculate date of last day before (July 1?) of -5C *and* accumulated GDD before them (Jan 1 to that date)

## Assumptions & constraints (last updated April 2020)
We assume that budburst cues help species avoid losing tissue to frost. Cues should thus be constrained to help plants:
* Avoid leafing out in the winter (use chilling for this `generally`)
* Avoid leafing out too early in the spring (maybe chilling, primarily forcing and photoperiod)
We also note that because these constraints occur within a community of species there will still be variability in these cues -- that is, some competitively inferior species will likely risk frost damage to leaf out before other species that are superior resource competitors. 
Also:
* Inter-specific variation in cue sensitivity swamps local adaptation (this seems more true in N.A. than Europe).

A little on our methods can be found in issue [#197](https://github.com/lizzieinvancouver/ospree/issues/197)

Need to better connect why we use climate data to ranges of species (geography)

Consider CV versus SD .. . (CV will deal with differences in means … so a big SD matters less if it’s  big mean)

## Lit review
### Lit review at large

* Overall, it seems like there hasn’t been a ton of exploration of our
specific question at the inter-specific level
* Several studies look at intra-specific variation in cues, find chilling
matches home environment, photoperiod is latitudinal, and forcing
and photoperiod trade off
* Many studies in this literature talk about phenology limiting range
expansion

### Other papers
* [Montgomery et al. 2020](https://www.pnas.org/content/117/19/10397) finds ... and says:
> There is growing evidence that suggests interannual spring temperature variability (STV) influences regional strategies in phenology (40). Species from areas with high STV have higher chilling requirements to ward against inappropriate leafing and subsequent frost damage (40). In addition, research suggests that regions with warmer, earlier springs house species with greater extent of photoperiodic control (29). Both high chilling requirements and photoperiodic control will constrain phenological shifts in response to climate change. Species with such constraints might be less able to take advantage of a longer active season but would likely also be less vulnerable to frost damage. Strong effects of geographic–climatic history mean that the effects of climate change on phenology of mixed species communities will be more difficult to predict....

> We also found differences in effect size of warming among plant functional types and in relation to the species range (using center of geographic range in midcontinent as a proxy). Evergreen species had a lower effect size than deciduous species (Fig. 3; F1,1143 = 20.4, P < 0.0001). Within functional groups, species from more northern, colder climates advanced budburst more in response to warming (Fig. 3; F1,1143 = 10.4, P < 0.0013); low sample sizes within functional groups suggest this latter result should be considered cautiously.

* Zohner et al. 2017 (Spring predictability... [link to Zohner paper](https://onlinelibrary.wiley.com/doi/full/10.1111/ele.12746))

> Temperate woody plants face a trade‐off between early carbon gain (early leaf expansion) and avoidance of frost damage (late leaf expansion) (Cannell 1997). In regions with an unpredictable winter progression, plants should have evolved ‘safe’ leaf‐out strategies allowing them to delay leaf unfolding until the risk of frost damage has passed (Lechowicz 1984; Körner & Basler 2010). This leads to the expectation that in such regions, chilling requirements should be high because this would help plants to avoid precocious bud development under early warm spells. In contrast, in regions with a predictable advent of spring, warming cues should be sufficient to guide leaf‐out into frost‐free periods (Körner & Basler 2010). 

> STV was calculated as the standard deviation (SD) of mean minimum temperatures of the March–May period over the past 100 years (1901–2013). The higher the value of STV, the lower the predictability of spring air temperature. Interannual winter temperature variability (WTV) was calculated as the SD of the mean minimum temperature of the coldest month over the past 100 years (1901–2013). Gridded data on monthly minimum temperatures during this period were taken from the Climatic Research Unit (CRU) time‐series data set (version 3.00 with a spatial resolution of 5‐arc minutes; Jones & Harris 2008; Harris et al . 2014).

> To detect a possible continent effect on species‐level chilling requirements, we tested for differential effects of chilling treatments among species from NA, EU and EA using ancova . SA and WA were not included in further analyses because there were only six species from these regions. To correlate species’ native ranges with the climate they experience there, we extracted species occurrences from the Global Biodiversity Information Facility ( http://www.gbif.org/) using the gbif function of the dismo R‐package (Hijmans et al . 2011). 

> The georeferenced locations of the 1130 species were queried against grid files for STV, mean annual temperature (MAT) and temperature seasonality (TS). MAT and TS were based on gridded information (2.5‐arc minute spatial resolution data) from the Worldclim data set (BIO 1 and BIO 7; Hijmans et al . 2004, 2005). TS was calculated as annual temperature range, i.e. the difference in °C between the maximum temperature of the warmest month and the minimum temperature of the coldest month. For each species, we determined the climate optimum by calculating its 0.5 quantile for the respective climate variable.

* Quintero and Wiens: What determines the climatic niche width of species? The role of spatial and temporal climatic variation in three vertebrate clades ... seems to maybe test our question of "how climatic niche breadths of localities (i.e. temporal variation) are related to overall species climatic niche breadths (i.e. temporal and spatial variation)"

* Stevens et al. 1989: "It is suggested that the greater annual range of climatic conditions to which individuals in high-latitude environments are exposed relative to what low-latitude organisms face has favored the evolution of broad climatic tolerances in high-latitude species. This broad tolerance of individuals from high latitudes has led to wider latitudinal extent in the geographical range of high-latitude species than of lower-latitude species."
