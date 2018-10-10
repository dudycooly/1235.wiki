Linear Regression is a statistical analysis for predicting the value of a quantitative variable. Based on a set of independent variables, we try to estimate the magnitude of a dependent variable which is the outcome variable.

In general, ML **analyse the relation** between a response/dependent variable (variable to be predicted) say y and predictor/independent (variable that affects the value of response variable) x and **creates a model with a mapping function** between them

y = f(x)

This Linear Regression algorithm works on philosophy the mapping between two variables x and y can be modelled by a straight line

![](https://qph.fs.quoracdn.net/main-qimg-82a2512d1942859d81dcaf5db6c5be48)

The equation of such a line is

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQlu8P5kKUtyDRiR0yb7O7xGJwOyQJVdm2vE5IJR3FW6wx-bgQ8Yw)

Using this equation, we should be able to predict value of y for any given value of x within in the range. 
We just need values for those coefficients

If you notice not all data points are falling on regression line  

![](https://i0.wp.com/statisticsbyjim.com/wp-content/uploads/2017/04/residuals.png?resize=300%2C186)

The vertical lines between the data points and regression line are illustrating the deviation of predicated value from the actual value. This is called residual which makes up *most of* random error in the equation

Let us assume **Best Fit** fits all the points without any residual, then equation above can be treated as normal linear equation

y = mx +b

where

βo is intercept "b"

β1 is slope "m"

However Error is an inevitable part of the prediction-making process. No matter how powerful the algorithm we choose, there will always remain an (∈) irreducible error 

We can't completely eliminate the (∈) error term, but we can still try to reduce it to the lowest.
Such a regression line with lowest residual is called **Best Fit** line and the process is called fitting

There are different fitting methods 

* Ordinary Least Square (OLS)
* Generalized Least Square
* Percentage Least Square
* Total Least Squares
* Least absolute deviation
* and many more.

Let us use the most preferred technique for regression i.e Ordinary Least Square (OLS).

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
3. Homoscedasticity (Variability is constant for the entire range or distribution of residuals has to be described by the classic bell curve of the same width and heigh everywhere along the X axes).

https://gallery.shinyapps.io/slr_diag/