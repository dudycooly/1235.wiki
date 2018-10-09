Linear Regression assumes that the relationship between two variables x and y can be modelled by a straight line

The equation of such a line is ![](http://chart.apis.google.com/chart?cht=tx&chl=y={\beta_1x_1%2B\beta_0%2B\epsilon}) where
* ![](http://chart.apis.google.com/chart?cht=tx&chl=\beta_1) is **slope**
* ![](http://chart.apis.google.com/chart?cht=tx&chl=\beta_0) is **intercept**
* ![](http://chart.apis.google.com/chart?cht=tx&chl=\epsilon) is **residual error** or deviation of predicted value from actual value


Using this line equation, we should be able to predict value of y for any given value of x within in the range. However, having a line to touch fitting all our given data points on straight line is nearly impossible

The aim of this algorithm is finding a line that fits most of the points if not all by **reducing the residuals**


Check whether we can use Linear Regression on a given dataset by analysing

0. Linearity
1. Nearly Normal Distribution of Residual Values (
2. Extrapolation (Insufficient Data)
3. Homoscedasticity (Variability is constant for the entire range)

https://gallery.shinyapps.io/slr_diag/