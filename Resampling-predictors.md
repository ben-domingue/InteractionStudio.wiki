If you would like to work directly with your predictors via resampling, you can do this via the `xz` argument An example:
```
b1<-1
b2<-1
b3<-.05
x<-rnorm(100)
z<-runif(100)
xz<-cbind(x,z)
##note no rho or N here
library(InteractionStudio)
gammaToY<-gammaToY_options("linear")
model<-model_options("linear")
p<-manyStudies(Nsim=1000,
            b1=b1,b2=b2,b3=b3,rho=rho,gammaToY=gammaToY,model=model,
            xz=xz
	    )
summaryOfStudies(p) 
#power substantially reduced compared to
p<-manyStudies(Nsim=1000,
            b1=b1,b2=b2,b3=b3,rho=rho,gammaToY=gammaToY,model=model
	    #sim_xz=sim_xz #xz will be multivariate normal
	    )
summaryOfStudies(p) 
