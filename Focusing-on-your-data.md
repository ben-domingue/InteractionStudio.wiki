If you want to focus a series of analyses on different `b3` values for **your** data, consider the use of `myStudy()`. Here is an example:

```
b1<-1
b2<-1
N<-1000
x<-rnorm(1000)
z<-runif(1000)
xz<-cbind(x,z)
y<-b1*x+b2*z+rnorm(length(x))
##note no rho or N here
library(InteractionStudio)
gammaToY<-gammaToY_options("linear")
model.base<-model_options("linear",print=TRUE)
model<-model_options("linear",print=FALSE)


p.linear<-myStudy(xz=xz,y=y,
           b3seq=seq(-.5,.5,by=.1),
           Nsim=300,
           gammaToY=gammaToY,
           model.base=model.base,
           model=model
           )
p.linear
plot(p.linear,type="b",pch=19,ylab="Discovery Rate",xlab="b3",ylim=c(0,1))
```
The resulting plot shows the discovery rate as a function of `b3` given the main effects. Note that this is an ideal scenario wherein the `model` is the data-generating process. 