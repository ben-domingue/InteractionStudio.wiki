Welcome to the InteractionStudio wiki!

This R package is meant to conduct analysis to guide statistical inference (via information about FDR and power) in study of interactions. Using a common set of data-generating parameters (those used to define `gamma` as described below), the package simulates data and estimates interaction models. These simulations are summarized via analysis of the p-value of the interaction terms. Crucially, the package allows users to specify a range of outcome variables, transformations of those variables, and different approaches for estimation. It is straightforward to write simple funtions for each of these and common choices for outcome variables and estimation models can be used via the `gammaToY_options` and `model_options` functions.

This R package is meant to conduct analysis to guide statistical inference (via information about FDR and power) in study of interactions. Using a common set of data-generating parameters (those used to define `gamma` as described below), the package simulates data and estimates interaction models. These simulations are summarized via analysis of the p-value of the interaction terms. Crucially, the package allows users to specify a range of outcome variables, transformations of those variables, and different approaches for estimation. It is straightforward to write simple funtions for each of these and common choices for outcome variables and estimation models can be used via the `gammaToY_options` and `model_options` functions.

## Workflow
The basic workflow for a single `studyInteraction` is as follows:
1. Input key simulation parameters (`b0,b1,b2,b3,N,rho`). 
2. Use those parameters to generate `gamma`. Using N and rho, we first simulate predictors `x` and `z` that are each of length `N` and with a correlation of `rho`. We then set `gamma=b0+b1*x+b2*z+b3*x*z`. Simulation of the outcome will be based on `gamma` and ancillary parameters, `pars`.
3. Use `gamma` to generate `y` based on the `gammaToY` function (see `GammaToY_options` but it's also straightforward to specify your own function). 
4. [Optional] If requested, `y` is then transformed via `transformY`. 
5. Estimate a simple interaction model based on `model` (see `model_options`). 

The `manyStudies` function is a wrapper that will perform many such simulation studies. 

## Basic Examlpe
Let's look at an example based on simple linear regression:

```
##linear, b3=0
b1<-1
b2<-1
b3<-0
rho<-.3
N<-1000
library(InteractionStudio)
gammaToY<-gammaToY_options("linear")
model<-model_options("linear")
p<-manyStudies(Nsim=1000,
            b1=b1,b2=b2,b3=b3,rho=rho,gammaToY=gammaToY,model=model)
summaryOfStudies(p) #false discovery, should be close to 0.05
```
Note that false discovery here is basically 0.05 which is as it should be given that this is the level of alpha. 

## Focusing on your data
See [here](https://github.com/ben-domingue/InteractionStudio/wiki/Focusing-on-your-data) for an example of how to use `myStudio` to produce power/FDR estimates for **your** data.

## Other Examples
* [Non-normal outcomes](https://github.com/ben-domingue/InteractionStudio/wiki/Outcomes-not-based-on-the-normal-distribution): What to do if your outcome is binary, count, or ordinal.
* [Transformed outcomes](https://github.com/ben-domingue/InteractionStudio/wiki/Transformed-outcome): What to do if your outcome has a transformed normal distribution (e.g., censoring).
* [Identifying parameters](https://github.com/ben-domingue/InteractionStudio/wiki/How-to-identify-relevant-parameters-for-empirical-use-cases): How to pick the simulation parameters for your study.
* [Cases with non-continuous predictors](https://github.com/ben-domingue/InteractionStudio/wiki/Non-MVN-predictors): What if you are interested in, for example, the interaction between a continuous predictor and a dichotomous predictor (e.g., sex)?
* [Resampling predictors](https://github.com/ben-domingue/InteractionStudio/wiki/Resampling-predictors): If you'd prefer to conduct power analysis using bootstrapped resamples of your data as opposed to simulated data, see here.