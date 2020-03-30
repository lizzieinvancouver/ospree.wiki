## Predictions on general range size?
- Do we have any species with centroids in similar space and one small and one big range and see if there are effects?
- See also photoperiod hypotheses

## Chilling
- (Chilling H1) No chilling across range? Small or non-existent chilling cue **All our species get chilling.**
- (Chilling H2) High interannual variability in chilling across much of range then expect high chilling (low variability should be low chilling)
- (Chilling H3) Magnitude of chilling cue should be below chilling in range, given semiconstant chilling across range (if not, check the data)
- (Chilling H4) High variation in chilling across range? Expect chilling cues to vary (as above) across range, we think we could look at this for a few species (with lots of provenance studies).

## Forcing
- (Forcing H1) High interannual variability in forcing across much of range then expect high chilling (low variability should be low chilling)
- (Forcing H2) Magnitude of forcing cue should be below forcing in range, given semiconstant chilling across range (if not, check the data)
- (Forcing H3) Otherwise (if H1 not supported) may just be relationship between cues? (For example, imagine a situation where chilling cue is perhaps low for the range, but this is compensated for by high forcing.) 

## Photoperiod
- (Photo H1) highest (24 hour days once temperatures reasonable) and lowest (equator) latitude ranges should have lower photoperiod cues (and those in between, e.g. Scandinavia) should have high photoperiod cues
- (Photo H2) species with large north-south ranges (span a lot of latitude) should have higher photoperiod


## Tasks the above suggests:
- Do we ever have no or super low chill in any ranges? (chilling H1).
- Do we ever have no or super low force in any ranges? (forcing H2).
- Compare magnitude of chill versus chill cue (chilling H3).
- Do we have any species with lots of chilling estimated in OSPREE across populations? (chilling H4)
## Models the above suggests:
- chill cue ~ sd(chill range) + sd(force range) (Chilling H2 and Forcing H1)
- photo cue ~ total degrees of lat of range (Photo H2)
- photo cue ~ mean(lat of range) (Photo H1) 
- Others?

## Progress
- for model 1: Dan extracted cues values from main ospree model to be response variable. Then, for each species, he took the mean of the SDchill and mean of the SD GDD over time to fit a model. chill~meanSDchill+meanSDforce. The problem is this is a model based on only 6 data points (1 per species). Can we think of a better way to do this or add a lot more species?

Estimate, Est.Error
Intercept      (-9.87,      8.67)   meanSDchill     (0.54,      0.38)   meanSDforce     (0.01,      0.07)  


## Update For March 2020
- We went back and used an unsatisfying lit. review to revise our hypotheses and clarify our assumptions.

Assumptions:
* Chilling matters, and the window over which we choose to calculate it will influence results.
* Late season frost is a constraint of spring phenology
* Inter-specific variation in cue sensitivity swamps local adaptation (this seems more true in N.A. than EU.

Hypotheses:
* Higher photoperiod sensitivity ~ range geography (higher latitude range centriod with great NS range extent).
* High intra-annual variation in one temperature cue ~high sensitivity to the other.
* Also, does high range geography correlate with higher chilling as a few papers state.
