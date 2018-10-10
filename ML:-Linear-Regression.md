Linear Regression assumes that the relationship between two variables x and y can be modelled by a straight line

![](https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/https://coursera-course-photos.s3.amazonaws.com/31/f472a0f4e511e5bd5a676c192d8462/modeling_and_linear_regression.png?auto=format%2Ccompress&dpr=1&w=80&h=80&fit=fill&bg=FFF)

The equation of such a regression line is ![](http://chart.apis.google.com/chart?cht=tx&chl=y={\beta_1x_1%2B\beta_0%2Bd}) where
* ![](http://chart.apis.google.com/chart?cht=tx&chl=\beta_1) is **slope**
* ![](http://chart.apis.google.com/chart?cht=tx&chl=\beta_0) is **intercept**
* d (or sometime referred as ![](http://chart.apis.google.com/chart?cht=tx&chl=\epsilon)) is **residual** or deviation of predicted value from actual value i.e
![](http://chart.apis.google.com/chart?cht=tx&chl=d=y_i-y)

Using this line equation, we should be able to predict value of y for any given value of x within in the range. As you might have noticed, it is not possible for regression line to fit all our data points. Hence, the aim of this algorithm is finding a line that fits most of the points if not all  (i.e Best Fit Line)by **reducing the residuals**

There are ways to find the optimal points which would give lowest residuals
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

This is called **least squared line**

If we are able to compute (using pandas) standard deviation and correlation co-efficient (R), the slope can be worked out as follows
![](http://chart.apis.google.com/chart?cht=tx&chl=\beta_1=\frac{\sigma_y}{\sigma_x}R) 

Check whether we can use Linear Regression on a given dataset by analysing

0. Linearity
1. Nearly Normal Distribution of Residual Values 
2. Extrapolation (Insufficient Data)
3. Homoscedasticity (Variability is constant for the entire range)

https://gallery.shinyapps.io/slr_diag/