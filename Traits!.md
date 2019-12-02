## Milestones

## Short term Milestones
- By Wednesday Dec 4: Run code and remove NA in TRY
- Meet Monday Dec 9: Assigning tasks for break and data selection criteria 

## Long term Milestones

Mid January: 
- Run preliminary analysis with mean values from bb analysis and model
- Review literature on phenology and traits

## Things to think about
- accounting for phylogeny 
- Overlap between BIEN and TRY 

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

# How do functional traits relate to phenological responses under variable climate conditions? 

Global climate change has altered the phenology and the selective pressures experienced by plant species worldwide. Recent work has focused on identifying the climatic drivers of phenological responses, with little attention given to other functional traits that may covary or even facilitate species' ability to shift their temporal niche. Advances in budburst date, for example, may also select for traits associated with greater frost tolerance, such as leaf thickness, and slower growth. In contrast, species with later budburst dates are thought to be slower growing but possess traits associated with greater tolerance of competition, such as greater height. In this study we will combine budburst data from growth chamber studies of chilling, forcing, and photoperiod to test the relative importance of these climate factors for budburst with global functional traits data to predict budburst date of woody species. Through this analysis, we aim to develop a more mechanistic understanding of how suites of functional traits respond to changes in climate and the likely responses in the functional diversity of forest communities in the future. 

## Hypotheses:

- Species with an early budburst date (assuming a constant environment) will express a fast growth strategy, with lower investment in tissue, while late budbursting species express a slow growth strategies, that facilitates competitive abilities.

- Chilling, forcing, and photoperiod affect phenology, suggesting that environmental variation is important. 

- We assume species have evolved to have an optimal trait value.

- The chilling coefficient is a function of traits and environment (defined generally as the abiotic and biotic): chill coef= f(traits, envir)

Questions:
Are there additional functional traits that covary with phenology and are likely to impact woody species responses to changes in key climate factors, particularly forcing, chilling, and photoperiod. 

What is the relationship between SLA (or trait x) and the species specific chilling (or forcing, or photoperiod) coefficient in the ospree model?

## Climate change scenario:
Chilling will go down, forcing will go up, photoperiod will stay the same.


## To do:
i. Using BIEN data to explore whether there are likely to be any trends
     - graph traits with budburst 
     - can we colour points by treatments?

1. Think about specific hypothesis for species responses -- ADD LINK here!
	a. Make a list of relevant traits 
2. Collect additional trait data
	a. Clean TRY data
3. Narrow species list to match the available data
4. Think of potential figures 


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