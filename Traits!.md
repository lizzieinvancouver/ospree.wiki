## Traitors manuscript writing:
Notes from December 9, 2021:

Q: How are plant phenological responses to the environment associated with common traits

If strong associations:
* phenology difficult to measure, traits easier to measure - can infer climate responses from easier to measure traits, save on effort and time
* if associated with all traits within a "syndrome", suggests phenological responses the outcome/driven by the trade-off between competition and resource acquisition - move away from early vs late and focus on resource vs acquisition

If weakly/not associated:
* syndromes that are relevant to phenology should be revised/simplified
*trade-offs driving phenology are not easily explained by the compeition/resource acquisition framework
* phenology may be driven by phylogeny instead
* plasticity - if looking at mean trait values; betatraitF * mu_trait_sp
* Can we find citations for our species that they are resource vs competition sp.
* could this be explained by ranges? phylogeny?
* stochasticity 

Abstract
...and our results align with common syndromes. Future directions...more traits

Evidence:
* Data of plant traits (incl. our estimates of them) - sla, lnc, seed mass, height
* Data on phenology
* Data on cues/phenological responses
* Model associating traits with cues/phenology
* The model fits the data well (supplementary Fig
* Check estimates against syndromes

Figures:
* Fig 1. Posterior predictive trait plots - one for each trait, 4 panel plot
* Fig 2  Like fig 3a bb : lines are max, mid, min, y axis day of bb x = temperature - run different selection of temperatures to get the slopes, based on the range in the real data; simulating with the posterior values; 12 panels 3 cues x 4 traits
* Fig 3. 3D: chill temp, trait value, y= day to bb
* Fig 4. betaforce boxplot - different boxes different colours/traits, x= early vs late
* Fig 5. Plotting the beta that gets multiplied by the trait, for plotting syndromes, we want all traits on one figure
-- similar to 4, except cue on the x, and boxplots for each of the betas that reflect the effect of trait on cue
* Fig 6. y= external forcing value (not estimate), trait, with bb as the colour gradient - like a ripple that substitutes a 3D plot
* Supp. Fig 1.  Posterior pred plot (overall, y versus y_rep in bayesplot
* Supp. Fig 2. Day of bb vs cue estimates from the our model; like bb ms fig 2; y = betaCueSp mu plot to compare to OSPREE model


## Traits Journal Club: Thursdays at 1 or Wednesdays at 12 pm, alternating

Week 1: Thursday April 1 
- Ettinger et al. 2020 (the budburst ms)

Week 2: Wednesday April 7 
- Wolkovich & Ettinger 2014
- Wolkovich & Cleland 2014

Week 3: Thursday April 15
- Dennis 2003
- Finalize outline

Week 4: Wednesday April 21
TBD

[Notes from the meetings](https://docs.google.com/document/d/1GX91DJ6GImquex8iUi9jZc-uYyr4qHA_SzUCbJ0dOlM/edit )

## Milestones

## Short term Milestones for the end of March and April:
- Journal club! 
- Agree on the framing of the paper
- Think of priors and run prior predictive checks
- Develop a single trait model with the three cues for height, SLA, LNC, and seed mass
- Write a draft of the methods for the trait data cleaning 

## Long term Milestones

May/June:
- Paper outline
- Tables and figures

July/August:
- Draft of paper

September:
- Draft ready for submission

## Things to think about
- accounting for phylogeny 
- creating a joint models for more than one trait
- overlap between BIEN and TRY 

# How do functional traits relate to phenological responses under variable climate conditions? 

Global climate change has altered the phenology and the selective pressures experienced by plant species worldwide. Recent work has focused on identifying the climatic drivers of phenological responses, with little attention given to other functional traits that may covary or even facilitate species' ability to shift their temporal niche. Advances in budburst date, for example, may also select for traits associated with greater frost tolerance, such as leaf thickness, and slower growth. In contrast, species with later budburst dates are thought to be slower growing but possess traits associated with greater tolerance of competition, such as greater height. In this study we will combine budburst data from growth chamber studies of chilling, forcing, and photoperiod to test the relative importance of these climate factors for budburst with global functional traits data to predict budburst date of woody species. Through this analysis, we aim to develop a more mechanistic understanding of how suites of functional traits respond to changes in climate and the likely responses in the functional diversity of forest communities in the future. 

# What are the trait economic spectrums?

Comparisons based on large databases of diverse species traits have given rise to the leaf economics spectrum (Wright et al., 2004) and the wood economics spectrum (Chave et al, 2009). A more recent addition is the structural economics spectrum (Verbeeck et al, 2019). Together, the LES, WES, and SES are proposed to contribute to a Global Plant Economics Spectrum. 

The leaf economic spectrum (LES) was developed using six primary traits: leaf mass area, photosynthetic assimilation rate, leaf nitrogen, leaf phosphorus, dark respiration rates, and leaf lifespan (Wright et al., 2004) . The main axis of variation reflects the rate of return in species investment of nutrients and growth. Plants with fast growth produce short-lived leaves, have low LMA values, high nutrient concentrations and high photosynthetic and respiration rates per unit mass . Slower growing leaves invest more in their construction, resulting in longer living leaves, with high LMA values, lower nutrient concentrations, and lower rates of photosynthesis and respiration. These trends reflect underlying physiological requirements, such as nutrient and resource requirements for photosynthesis and respiration. The machinery required for photosynthesis have high N requirements, while the thickness of leaves relates to the length of the diffusion pathway between stomata and chloroplasts. 

In presenting the wood economic spectrum, Chave et al (2009) discuss the ecological function of six primary wood traits: wood density, vessel or conduit length or diameter, hydraulic conductivity, wood elasticity, and secondary compounds. While no global comparisons are presented, this paper does review other common observed trends, such as negative trade-offs between resistance to embolism and conductive efficiency, as well as between mechanical strength and conductive efficiency are discussed. Wood density is also shown to relate to leaf traits, with evidence suggesting that plants with lower wood densities and bigger vessels are more likely to produce larger leaves and have faster growth. However, evidence for how wood density relates to the fast-slow growth continuum proposed by the LES is mixed. Those that do find a relationship suggest that slow growth relates to denser wood, greater mechanical strength, smaller twigs, and lower minimum water potential. 

The structural economic spectrum draws on the known relationships between the geometry of branches and resource acquisition, mechanical support, reproduction, and competitive abilities. Using new terrestrial laser scanning (TLS), three dimensional images of tree crown structure can be used to measure traits like branching angles, crown aspect ratio, crown depth/height/width, and crown density. Although data is still relatively limited, the authors found tree height, diameter at breast height, crown area, and branching angles were all correlated with each other. Further correlations were observed for crown related traits, including crown aspect ratio, relative crown width, and path fraction. 

## Hypotheses:
1. Chilling
Species with high chilling requirements will have traits associated with greater protection from harsh conditions and higher competitive abilities, but requiring longer periods to ac- cumulate chilling and days to budburst.
- SLA should positively correlate with increasing chill requirements since leaves with large SLA are less frost tolerant
- Height should positively correlate since there will be more competition for light
- Seed mass may negatively correlate, as later species have less time for seed development
2. Forcing
Species with low forcing requirements will express traits related to frost tolerance and high productivity through faster resource acquisition.
- Leaves should have smaller SLA because smaller, thicker leaves are more frost tolerant • Shorter in height, as there is less competition for light prior to canopy closure
- Seed mass may be greater as there is more time for seed development
- LNC will be greater and is a proxy for photosynthetic rates
3. Photoperiod
Species with high photoperiod requirements will budburst later and should have traits associated with greater competitive abilities.
- SLA should positively correlate with increasing photoperiod requirements
- Height should positively correlate since there will be more competition for light
- LNC will be lower in later budbursting species

## Potential figures
1. Conceptual figure of how traits vary with forcing, chilling, & photoperiod.

## Data issues to be discussed 

1. How much should we minimize variation in study design?
    + Mature individuals in natural environments only
    + Exclude experimental manipulations e.g. light or fertilizer addition
2. Dealing with the redundancy in TRY traits e.g. Height, height at 20 years, plant height observed, maximum plant height etc.
3. Exclude species that has data for fewer than X traits.     

## Trait data (November 2019)
BIEN contains trait data for 94 and TRY 96 out of the 110 species in the new species list. 

Database | Trait
------------ | -------------
| BIEN        | Flower pollination syndrome                         
|             | Leaf area                               
|             | Leaf area per leaf dry mass                                     
|             | Leaf carbon content per leaf nitrogen content       
|             | Leaf dry mass per leaf fresh mass
|             | Maximum whole plant height                           
|             | Seed mass                                    
|             | Stem wood density        
|             | Whole plant growth form                    
|             | Whole plant height                         
|             | Whole plant woodiness
|             | Leaf dry mass                           
|             | Leaf life span            

Database | Trait
------------ | -------------
| TRY         |Leaf area                               
|             | Leaf area per leaf dry mass                                     
|             | Leaf carbon content per leaf nitrogen content       
|             | Leaf dry mass per leaf fresh mass
|             | Maximum whole plant height                           
|             | Seed mass                                    
|             | Stem wood density        
|             | Whole plant growth form                    
|             | Whole plant height                         
|             | Stem dry mass per stem volume
|             | Leaf dry mass                           
|             | Leaf life span
|             | Seed Number
|             | Number of leaves
|             | Wood density of wood fresh mass
|             | Leaf vein density 
|             | Leaf photosynthesis rate per leaf area
|             | Stomata conductance
|             | Stomata density
|             | Stomata length     

## Papers we should read:
1.Sun, S. C. and Frelich, L. E. (2011). Flowering phenology and height growth pattern are associated with maximum plant height, relative growth rate and stem tissue mass density in herbaceous grassland species. Journal of Ecology 99, 991-1000.

2.Dorji, T., Totland, O., Moe, S. R., Hopping, K. A., Pan, J., and Klein, J. A. (2013). Plant functional traits mediate reproductive phenology and success in response to experimental warming and snow addition in Tibet. Global Change Biology 19, 459-472.

3.McKown, A. D., Guy, R. D., Azam, M. S., Drewes, E. C., and Quamme, L. K. (2013). Seasonality and phenology alter functional leaf traits. Oecologia 172, 653-665.

4.Perez-Harguindeguy, N., Diaz, S., Garnier, E., Lavorel, S., Poorter, H., Jaureguiberry, P., BretHarte, M. S., Cornwell, W. K., Craine, J. M., Gurvich, D. E., et al. (2013). New handbook for standardised measurement of plant functional traits worldwide. Australian Journal of Botany 61 167-234.

5.Chave, J., Coomes, D., Jansen, S., Lewis, S. L., Swenson, N. G., and Zanne, A. E. (2009). Towards a worldwide wood economics spectrum. Ecology Letters 12, 351-366.

6.Wright, I. J., Westoby, M., Reich, P. B., Oleksyn, J., Ackerly, D. D., Baruch, Z., … Villar, R. (2004). The worldwide leaf economics spectrum. Nature, 428, 821–827. 

## Archived notes from past retreats:

## Update on 19 November 2019
- *Afternoon goal* -- add info on traits and hypothesis (or links) here and we review what we'd like to do if we can and what we should try to do at retreat!
- To date we have used TRY and BIEN. 
- TRY has updated how they handle traits so perhaps we should re-think what traits we want and how we want them.
- We talked about models ... (we ignore that traits vary within species due to chilling, forcing and photoperiod):

bb ~ B_0 + B_1*chill + B_3*traitA + B_4*traitB or ...

bb ~ B_0 + B_1*chill B_2*traitA B_3(chill*traitA) or ...

bb ~ B_0[sp] + B_1*chill[sp]; extract these outputs and fit chill[sp] ~ traitA[sp] + traitB[sp] (this could have some issues!)

or joint model:

[sp] ~ traitA + traitB;

bb ~ B_0[sp] + B_1*chill[sp]

To do Nov 22: run a model with species partially pooled with traits, may be able to include dataset ID.

_Deirdre Loughnan & Darwin Sodhi  on January 31, 2019_