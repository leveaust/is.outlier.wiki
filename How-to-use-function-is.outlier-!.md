# Welcome to the is.outlier wiki!
## in r environment
> `x= c(1,2,3,4,5,6,7,8,9,10)`
> `y= c(1,2,3,4,10,6,7,8,9,10)`
> `plot(x,y)`
> `out.m = lm(y~x)`
> `abline(out.m)`
> `r = out.m$residuals`
> `is_outlier(x = r,rm_outlier = F)`

