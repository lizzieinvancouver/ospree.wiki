On this wiki page I will provide a brief rundown on each of the three types of chilling we have: chilling hours, chilling portions, and the Utah Model. The majority of this information was collect from the chillR Documentation and from the references listed for each model. 

1. Chill Portions (also known as the Dynamic Model): established by Erez et al., 1990. It's a model based on three parameters.
     a) Determines an optimum distribution, with max efficiency at 6 degC and zero effect at -2 degC and 14 degC
     b) Analyzes fluctuations in temperature - i.e. smaller chilling effect if chilling hours are coupled with high temperature days.
     c) Bigger chilling effect if temperature is more consistent and if moderate temperatures coincide with chilling temperatures.


2. Chilling Hours: Bennett, 1949
     * "All hours with temperatures between 0 and 7.2 degC is 1 chilling hour."
     * chillR documentation does not recommend this method, especially when considering warmer climates. ChillR suggests we use Chill Portions (or the Dynamic Model) instead.


3. Utah Model: Richardson et al., 1974
     *  different weights for different temperature ranges, less chilling with warmer temperatures. 
     *  chillR again suggests we use the Chill Portions method, especially for warmer climates
     *  Dan pointed out that we have data for Utah since some papers report this (missing 435 rows while for other calculations we're missing 553). 

**Take home: **Seems like chill portions is better (takes into account more things, Luedeling has shown it works better) than the other two. Utah is a runner-up and pretty good. We should ignore Chill hours. 
