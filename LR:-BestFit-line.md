Conceptually, OLS technique tries to reduce the sum of squared errors ∑[Actual(y) - Predicted(y')]² by finding the best possible value of regression coefficients (β0 or b, β1 or m).
ie.
![](https://www.wired.com/images_blogs/wiredscience/2011/01/LaTeXiT-1-9.jpg)
where
![](https://www.wired.com/images_blogs/wiredscience/2011/01/LaTeXiT-1-121.jpg)

By changing different values of m and b, we can obtain S. Plotting those in graph would get something like this
![](https://www.wired.com/images_blogs/wiredscience/2011/01/Untitled-3.jpg)

As you notice, after the point where S is minimum, the slope is zero or reversing its direction. This is our point of best fit line which is represented by optimal values of m and b that we are looking for

![](https://qph.fs.quoracdn.net/main-qimg-25734e267f1ff40a0db5b43ee390d1c4)

To find these points mathematically,

i) we need to find **rate of change S** with respect to m and b individually
The partial derivatives would give them

![](https://www.wired.com/images_blogs/wiredscience/2011/01/LaTeXiT-1-14.jpg)
![](https://www.wired.com/images_blogs/wiredscience/2011/01/LaTeXiT-1-16.jpg)


ii) **minimising** (In algebraic term, setting to zero) these partial derivatives we would get intercept (b) and slope (m) as follows:

![](https://www.wired.com/images_blogs/wiredscience/2011/01/LaTeXiT-1-20.jpg)

this can be written as 

![](http://chart.apis.google.com/chart?cht=tx&chl=b=\frac{\sum{y}}{n}-\frac{m\sum{x}}{n})

![](http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{n\sum{xy}-\sum{x}\sum{y}}{n\sum{x^{2}}-(\sum{x})^{2}})

Now substituting ![](http://chart.apis.google.com/chart?cht=tx&chl=\frac{\sum{x}}{n}=\bar{X}) to get rid of sum symbol

![](http://chart.apis.google.com/chart?cht=tx&chl=b=\bar{y}-m\bar{x})

![](http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{n.n.\bar{xy}-n\bar{x}n\bar{y}}{n.n.\bar{x^{2}}-(n\bar{x})^{2}}=\frac{\bar{xy}-\bar{x}.\bar{y}}{\bar{x^{2}}-(\bar{x})^{2}})

