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
### Fu et al. 2014 (PLoS One), compares one-phase versus two-phase models: 
> Moreover, the two-phase phenology model (NCD-GDD) did not perform better than the one-phase models in most vegetation types. Although it could simulate the interannual variations well for some vegetation types, it showed larger biases in the whole North Hemisphere. This result is consistent with other studies [11,59]. For example, Yuan et al. [11] analyzed the phenological characteristics of two dominant grass species for one-phase and two-phase models and also found better performance of the one- phase model. Leinonen and Kramer [33] also found that chilling was not important for good performance of models and proposed two explanations: first, with a boreal climate, winter temperatures are so low that the chilling requirement will always be fulfilled; second, the chilling requirement is observed to be lower for northern tree species and provenances compared to southern ones, i.e. relatively short exposure to low temperature is sufficient to break bud dormancy.

Pretty sure they calculate the GDD and chill for a bunch of biome types, but did not search Supp for the numbers.

I think their two phase model is based on this reference: [Murray MB, Cannell MGR, Smith RI (1989) ](https://www.jstor.org/stable/pdf/2404093.pdf) Date of Budburst of Fifteen Tree Species in Britain Following Climatic Warming. Journal of Applied Ecology 26: 693–700.

Other potentially useful refs:
Lang GA, Early JD, Martin GC, Darnell RL (1987) Endo-, para-, and ecodormancy: physiological terminology and classification for dormancy research. Horticultural Science 22(3): 371–377.

Cannell MGR, Smith RI (1983) Thermal Time, Chill Days and Prediction of Budburst in Picea sitchensis. Journal of Applied Ecology 20: 951–963.

Should check but I think below are studies showing chilling matters:
1. Falusi M, Calamassi R (1990) Bud dormancy in beech (Fagus sylvatica L.). Effect of chilling and photoperiod on dormancy release of beech seedlings. Tree Physiology 6: 429–438.
2. Heide OM (1993) Dormancy release in beech buds (Fagus sylvatica) requires both chilling and long days. Physiologia Plantarum 89: 187–191.
3. Faust M, Erez A, Rowland LJ, Wang SY, Norman HA (1997) Bud Dormancy in Perennial Fruit Trees: Physiological Basis for Dormancy Induction, Mainte- nance, and Release. HortScience 32: 623–629.

### Okie & Blackburn 2011 (HortScience)
Has a really good review of the literature to open, including:
> Measures of chilling associated with the major horticultural dormancy models include the Weinberger ‘‘chill hours’’ (Weinberger, 1950a), the Utah weighted ‘‘chill units’’ (Anderson et al., 1986; Richardson et al., 1974), and the Dynamic Model ‘‘chilling portions’’ (Erez et al., 1990; Fishman et al., 1987). Other models have been proposed for use with forest trees (Hanninen and Kramer, 2007; Harrington et al., 2010; Linkosalo et al., 2006). ...
> More recent studies with other crops have suggested that slightly higher and lower temperatures may also have some chilling effect (Harrington et al., 2010; Mahmood et al., 2000). The Utah chill models allow warm temperature to cause unlimited nega- tion of previous chilling, which is a problem in climates with extended warm spells in winter (Allan et al., 1995; Erez et al., 1979; Linsley-Noakes et al., 1995). The Dynamic Model avoids the negation issue by making accumulated chilling irreversible if subse- quent temperatures are cool. 

Some important looking citations (should have chilling models for forest trees:
1. Hanninen, H. and K. Kramer. 2007. A framework for modeling the annual cycle of trees in boreal and temperate regions. Silva Fennica 41:167– 205.
2. Linkosalo, T., R. Hakkinen, and H. Hanninen. 2006. Models of the spring phenology of boreal and temperate trees: Is there something missing? Tree Physiol. 26:1165–1172.

## Luedeling et al. 2009 (AgForestMet)
Also has nice review. Does some very complicated thing to test forcing versus chilling and try to find an inflection point. If you read the results Positive Utah and Dynamic are pretty neck in neck but the authors in the discussion come down on Dynamic being best ... not quite sure why other than bias. 

> The Chilling Hours Model is the oldest and simplest of the evaluated models. It quantifies winter chill as the number of hours during the winter season, when temperatures are between 0 and 7.2 8C (45 8F, often also converted into 7 or 7.22 8C; Bennett, 1949; Weinberger, 1950). The Utah Model (Richardson et al., 1974) was developed to explain studies indicating that these fixed threshold temperatures did not adequately represent the reality of chilling accumulation and that high temperatures had a negative effect on chilling accumulation. This model was adapted in various ways to adjust to varying climatic conditions (Norvell and Moore, 1982; Shaltout and Unrath, 1983). One such adaptation for warm subtropical climates is the Positive Utah Model, which does not contain the chill negation mechanism of the original Utah Model (Linsley-Noakes and Allan, 1994). The Dynamic Model (Fishman et al., 1987a; Fishman et al., 1987b) was developed to reflect the results of controlled temperature experiments in Israel, indicating that the sequence of cool and warm temperatures was important for describing chilling accumulation (Erez and Couvillon, 1987; Erez et al., 1979a; Erez et al., 1979b) and that moderate temperatures had a chill-enhancing effect (Erez and Couvillon, 1987).

> An often unstated assumption in most studies on chilling and heat requirements is that trees have more or less fixed chilling and forcing requirements, which have to be fulfilled one after the other. Evidence has also been found, however, for certain effects of actual winter temperatures on chilling and forcing requirements (Couvillon and Erez, 1985; Gariglio et al., 2006), indicating that a purely sequential interpretation might be a simplification. In spite of the risk of such a simplification, we adopt a purely sequential approach with fixed chilling and forcing requirements in this study. This is not only the most common approach taken to date; it also appears to be the only one that can realistically be tested, and the most likely to produce useful results with practical implications.

> (Don't assume chilling is biologically meaningful.) Unfortunately, the Chilling Hours Model has often been used in contexts where the actual number of Chilling Hours was interpreted as biologically meaningful. This tacit assumption might underlie much of the research on winter chill that has been done in the past. 

> (Constant temps differ from natural conditions) It is also implicit in all studies that have determined chilling requirements under controlled constant temperature conditions, corresponding to our site Constant6. Fig. 6 shows that the correlations of winter chill calculated with different chilling models under such conditions dramatically differ from those observed in the orchards. Consequently, when an inaccurate chilling model or a mere proxy for winter chill is used for quantifying chilling requirements under controlled conditions, the results are likely to be invalid outside the controlled environment (Dennis, 2003).

> The predictive capability of all combinations of chilling and heat models was limited, with errors of predicted dates varying widely. This confirms the cautionary note by Dennis (2003), who stated that our understanding of the rest-breaking process is not sufficient for this task.

A few refs that look worth a look:

1. Dennis, F.G., 2003. Problems in standardizing methods for evaluating the chilling requirements for the breaking of dormancy in buds of woody plants. Hortscience 38 (3), 347–350. [(see PDF here, and everyone doing a cutting expt should read!)](https://journals.ashs.org/hortsci/view/journals/hortsci/38/3/article-p347.pdf)
1. Gariglio, N., Rossia, D.E.G., Mendow, M., Reig, C., Agusti, M., 2006. Effect of artificial chilling on the depth of endodormancy and vegetative and flower budbreak of peach and nectarine cultivars using excised shoots. Scientia Horticulturae 108 (4), 371–377.Lang, G.A., Early, J.D., Arroyave, N.J., Darnell, R.L., Martin, G.C., Stutte, G.W., 1985. Dormancy—toward a reduced, universal terminology. Hortscience 20 (5), 809– 812.

### Darbyshire et al, 2016. An evaluation of the chill overlap model to predict flowering time in apple trees:
Doesn't really dive into the methods of calculating chilling much. It is more interested in how we combine the effects of chilling with forcing. The sequential model uses a particular threshold for accumulated chilling and then switches to calculating forcing. Once the heat requirement is fulfilled then flowering is predicted to initiate. The chill overlap model requires an amount of chilling to be reached (~34 chill portions) and then begins a forcing sub-model. The Chill overlap model will then calculate chilling and forcing. With more chilling, less forcing is required for flowering to occur. The study found the chill overlap model to be better. They did not make much of a claim about choosing chill portions over anything else, they more just explained how chill portions worked. 

Relevant References:
1. Olsson, Cecilia & Jönsson, Anna. (2014). Process-based models not always better than empirical models for simulating budburst of Norway spruce and birch in Europe. Global Change Biology. 20. 10.1111/gcb.12593.  


### Harrington, Gould, & St Claire 2010: Modeling the effects of winter environment on dormancy release of Douglas-fir
I found this to be a pretty comprehensive and thoughtful paper. It does not directly compare chill portions to Utah chilling but instead does a literature review on Douglas Fir to determine optimal chilling thresholds and then designs experiments around these. 

Things to note:
1. They found that using hourly data is far more accurate than simply using daily data for recording chill units.
2. Choosing the right start date for chilling can be important. They found if it was within one month, it didn't really affect the model fit, but larger shifts in start date could really change budburst predictions. 
3. Chilling and forcing likely happen at the same time - especially in temperate zones.