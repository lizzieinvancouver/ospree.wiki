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

## Notes from reading papers in Spring 2019 
### Fu et al. 2014, compares one-phase versus two-phase models: 
> Moreover, the two-phase phenology model (NCD-GDD) did not perform better than the one-phase models in most vegetation types. Although it could simulate the interannual variations well for some vegetation types, it showed larger biases in the whole North Hemisphere. This result is consistent with other studies [11,59]. For example, Yuan et al. [11] analyzed the phenological characteristics of two dominant grass species for one-phase and two-phase models and also found better performance of the one- phase model. Leinonen and Kramer [33] also found that chilling was not important for good performance of models and proposed two explanations: first, with a boreal climate, winter temperatures are so low that the chilling requirement will always be fulfilled; second, the chilling requirement is observed to be lower for northern tree species and provenances compared to southern ones, i.e. relatively short exposure to low temperature is sufficient to break bud dormancy.

Pretty sure they calculate the GDD and chill for a bunch of biome types, but did not search Supp for the numbers.

I think their two phase model is based on this reference: [Murray MB, Cannell MGR, Smith RI (1989) ](https://www.jstor.org/stable/pdf/2404093.pdf) Date of Budburst of Fifteen Tree Species in Britain Following Climatic Warming. Journal of Applied Ecology 26: 693–700.

Other potentially useful refs:
Lang GA, Early JD, Martin GC, Darnell RL (1987) Endo-, para-, and ecodormancy: physiological terminology and classification for dormancy research. Horticultural Science 22(3): 371–377.

Should check but I think below are studies showing chilling matters:
1. Falusi M, Calamassi R (1990) Bud dormancy in beech (Fagus sylvatica L.). Effect of chilling and photoperiod on dormancy release of beech seedlings. Tree Physiology 6: 429–438.
2. Heide OM (1993) Dormancy release in beech buds (Fagus sylvatica) requires both chilling and long days. Physiologia Plantarum 89: 187–191.
3. Faust M, Erez A, Rowland LJ, Wang SY, Norman HA (1997) Bud Dormancy in Perennial Fruit Trees: Physiological Basis for Dormancy Induction, Mainte- nance, and Release. HortScience 32: 623–629.