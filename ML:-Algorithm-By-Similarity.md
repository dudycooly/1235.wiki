# Regression

In Statistics, Regression is defined as **_"a measure of the relation between the mean value of one variable (e.g. output) and corresponding values of other variables (e.g. time and cost)."_**

Hence these algorithms is concerned with modelling the relationship between variables that is iteratively refined using a _measure of error_ in the predictions made by the model.

![](https://3qeqpr26caki16dnhd19sv6by6v-wpengine.netdna-ssl.com/wp-content/uploads/2013/11/Regression-Algorithms.png)
* Ordinary Least Squares Regression (OLSR)
* Linear Regression
* Logistic Regression
* Stepwise Regression
* Multivariate Adaptive Regression Splines (MARS)
* Locally Estimated Scatterplot Smoothing (LOESS)

# Instance-based (or Memory-based) 
Instead of performing explicit generalisation (or approximation as seen in regression), these algorithms compare new problem instances (data)  with instances seen in training (training data points), which have been stored in memory (database).
A similarity measure is used in comparison to make a prediction. 

![](https://3qeqpr26caki16dnhd19sv6by6v-wpengine.netdna-ssl.com/wp-content/uploads/2013/11/Instance-based-Algorithms.png)
* k-Nearest Neighbor (kNN)
* Learning Vector Quantization (LVQ)
* Self-Organizing Map (SOM)
* Locally Weighted Learning (LWL)

# Regularisation (Penalisation)
![](https://3qeqpr26caki16dnhd19sv6by6v-wpengine.netdna-ssl.com/wp-content/uploads/2013/11/Regularization-Algorithms.png)

In statistics, regularisation is a process of introducing additional information in order to solve an ill-posed problem or to prevent overfitting

The goal of a better ML is to model the pattern and ignore the noise. Anytime an algorithm is trying to fit the noise in addition to the pattern, it is [overfitting](https://www.quora.com/What-is-regularization-in-machine-learning).

This overfitting is reduced artificially by penalizing complex models by favouring simpler models that are also better at generalizing. This is called regularisation

In simple terms, these are extensions made to another algorithms (typically regression algorithms) that penalizes models based on their complexity

The most popular regularisation algorithms are:
* Ridge Regression
* Least Absolute Shrinkage and Selection Operator (LASSO)
* Elastic Net
* Least-Angle Regression (LARS)