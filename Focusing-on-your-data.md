If you want to focus a series of analyses on different `b3` values for **your** data, consider the use of `myStudy()`. Here is an example:

```

b1<-1
b2<-1
x<-rnorm(100)
z<-runif(100)
xz<-cbind(x,z)
##note no rho or N here
library(InteractionStudio)
gammaToY<-gammaToY_options("linear")
model.base<-model_options("linear",print=TRUE)
model<-model_options("linear",print=FALSE)
y<-b1*x+b2*z+rnorm(length(x))

p<-myStudy(xz=xz,y=y,
           b3seq=seq(0,.5,by=.05),
           Nsim=300,
           gammaToY=gammaToY,
           model.base=model.base,
           model=model
           )	    
plot(p,type='b')
