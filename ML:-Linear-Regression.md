In general, ML creates a model by analysing relation between two variables (x and y for input and output respectively) and mapping them by a function

y = f(x)

Linear Regression assumes that this mapping p between two variables x and y can be modelled by a straight line

![](https://qph.fs.quoracdn.net/main-qimg-82a2512d1942859d81dcaf5db6c5be48)

The equation of such a line is

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQlu8P5kKUtyDRiR0yb7O7xGJwOyQJVdm2vE5IJR3FW6wx-bgQ8Yw)

Using this equation, we should be able to predict value of y for any given value of x within in the range. 
As you might have noticed, it is not possible for regression line to fit all our data points. 

![](https://qph.fs.quoracdn.net/main-qimg-25734e267f1ff40a0db5b43ee390d1c4)

Hence, the aim of this algorithm is finding a line that fits most of the points if not all  (i.e Best Fit Line)by **reducing the residuals**

By ignoring random error 'e' for a moment, the above formula is nothing but a linear regression line formula
![](https://www.wired.com/images_blogs/wiredscience/2011/01/LaTeXiT-1-111.jpg)

where  
* ![](http://chart.apis.google.com/chart?cht=tx&chl=\beta_1) is **slope m**
* ![](http://chart.apis.google.com/chart?cht=tx&chl=\beta_0) is **intercept b**

There are ways to find the optimal value of m & b which would give lowest residuals
1. Minimize sum of abs value of residuals
2. Minimize sum of squared residuals (is most preferred)

ie.
![](https://www.wired.com/images_blogs/wiredscience/2011/01/LaTeXiT-1-9.jpg)
where
![](https://www.wired.com/images_blogs/wiredscience/2011/01/LaTeXiT-1-121.jpg)

By changing different values of m and b, we can obtain S. Plotting those in graph would get something like this
![](https://www.wired.com/images_blogs/wiredscience/2011/01/Untitled-3.jpg)

As you notice, after the point where S is minimum, the slope is zero or reversing its direction. This is our point of best fit line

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

The slope can also be worked out as follows if correlation coefficient (R) and Standard Deviation of X and Y are known for the data

![](http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{SD_y}{SD_x}.R) 

The best fit line obtained using those values is also called as **least squared line**

References:
* [W.I.R.E.D](https://www.wired.com/2011/01/linear-regression-by-hand/)
* [Econhelp](https://www.youtube.com/watch?v=Ijd1PLmThsU)
* [sentdex video](https://www.youtube.com/watch?v=SvmueyhSkgQ&index=8&list=PLQVvvaa0QuDfKTOs3Keq_kaG2P55YRn5v)



Linear Regression may not fit for distribution for data without any relation
![](https://study.com/cimages/multimages/16/explot2_second.png)
 
So before settling down on Linear Regression, ensure dataset satisfies following conditions
0. Linearity
1. Nearly Normal Distribution of Residual Values 
2. Extrapolation (Insufficient Data)
3. Homoscedasticity (Variability is constant for the entire range)

https://gallery.shinyapps.io/slr_diag/