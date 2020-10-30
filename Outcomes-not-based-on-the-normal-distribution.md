Let's look at a slightly more complex example. Here we'll work in a logistic regression context:
```
##logistic, b3>0
b3<-0.5
rho<-.3
N<-1000
library(InteractionStudio)
gammaToY<-gammaToY_options("logistic")
model<-model_options("logistic")
p<-manyStudies(Nsim=1000,
            b1=b1,b2=b2,b3=b3,rho=rho,gammaToY=gammaToY,model=model)
summaryOfStudies(p) #power, should be close to unity
```
Note that power is relatively good here given that b3 is relatively large. 

We can also look at analysis of an ordinal outcome.
```
##logistic, b3>0
b3<-0.2
rho<-.3
N<-1000
library(InteractionStudio)
gammaToY<-gammaToY_options("ordinal")
model<-model_options("logistic")
p<-manyStudies(Nsim=1000,
            b1=b1,b2=b2,b3=b3,rho=rho,gammaToY=gammaToY,model=model)
summaryOfStudies(p) #power, not great!
```
