Before we get there here are my notes on cheaper options from meeting with Andrew Gelman on 28 September 2017:
* Double-check we cannot make a good, educated guess
* Draw randomly from a distribution of the data we have 
* Put the same number in for each missing data point

Or model it based on our model and outcome (some work on this by Zhao Li at Harvard, Dead of Grad studies), given you have `X_1, X_2, X_3` (3 X variables) as a matrix, then you need a LKJ prior, trivariate normal and (see also [Gelman's notes](https://github.com/lizzieinvancouver/ospree/blob/master/notes/2017Sep_GelmanImputeMissingData.pdf)) ... 
* You have N total rows of data
* Give each observation a number: 1:i
* Each study is 1:n
* You have some other grouping factor (I think), 1:k
* And you have your X data, say a vector of X
* For imputation you also need an observation column for data present? Y/N
Now ... you define (in data block I think):
* `x_vec_obs`, which is a vector of all your observed X data (Important note: Based on my notes I am not sure if you need this given that you create `i`)
* `x_vec_miss`, which is a vector of all your unobserved X data (note that the lengths of `x_vec_obs+ x_vec_miss` should equal N)... (Important note: Based on my notes I am not sure if you need this given that you create `i`)
* `i_obs`, which is a vector of all i's (observation number) your observed data
* `i_miss`, which is a vector of all i's (observation number) your unobserved data
Now ... you define (in transformed parameters block):
* `x_vec[i_obs]=x_vec_obs`
* `x_vec[i_miss]=x_vec_miss`
* `x_mat=as.matrix(x_vec)`
Now, eventually in your model block (I think) you need:
* `x_mat=multinormal()`
* `y~your model`
* Missing data goes in the parameters block then (see Missing Data & Partially Known Parameters section in Stan Manual)
* You have to then define stuff based on n_miss + n_obs (e.g., from Stan Manual: vector[N_observed + N_missing] y;) in transformed parameters block. See also Sparse Data Structures (15.1).

Note: It is much easier to do this for CONTINUOUS predictors. 

Some useful links Lizzie found on her own:
* Most useful example seems to be IRT model in Stan Manual (8.11 in my version)
* Also useful [example here from Bob Carpenter](https://stackoverflow.com/questions/35243449/how-to-deal-with-the-missing-data-in-stan) (ignore the usual negativity that Ben lobs on at the bottom).
* [Very brief overview of approaches by Bob here](https://groups.google.com/forum/#!topic/stan-users/0hqV_RDx9MU)
* [And here's an example, BUT](https://groups.google.com/forum/#!topic/stan-users/zCNuAisdIyw) it's not the joint model we want to do. 

Some other notes from that meeting with Andrew:
* He thinks we should have paperID on the intercept ... and try with fake data to understand why it is not working (if it is not working). 
* Average effects are main effects when you don't include an interaction in your model. So we can sort of think of our model that way. 