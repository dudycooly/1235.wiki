A machine learning algorithm is the process that does the learning and **creates a model** to address a [ML problem](https://github.com/dudycooly/Glossory/wiki/ML:-Problems#problems)

So, ML model is the result the learning process of a ML alogrithm, is the “program” that is saved after training, later loaded and used to make predictions on new data. e.g a) The coefficients from a linear regression, b) The weights and structure of an artificial neural network, c) The decision trees from a random forest.

ML algorithms can be grouped either by its learning style or similarities in way it creates the model

# Learning Styles
## Supervised 
The algorithm will use training dataset containing input data (your predictors) and the output value you want to predict (which can be discrete or numeric) to learn a link between input and output.

![](https://3qeqpr26caki16dnhd19sv6by6v-wpengine.netdna-ssl.com/wp-content/uploads/2013/11/Supervised-Learning-Algorithms.png)

Underlying idea is to identify a ++**generalized or approximated**++ function that maps input to output.  With this function, a prediction model will be formed to predict output for new data with some accuracy.

![](https://blogs.nvidia.com/wp-content/uploads/2018/07/Supervised_machine_learning_in_a_nutshell.svg_-672x210.png)

When to use: To analyse a fully labelled (the value to be predicated for new input) data set

## Unsupervised
On the other hand, unsupervised learning does not use training data. It learns from raw input data which is not labeled or without an attribute that we want to predict

![](https://qph.fs.quoracdn.net/main-qimg-227a03cf243a2015aa98a03fc3976860.webp)

There is no well defined prediction output. The goal is to organize data by similarity or finding a hidden pattern in the data by a mathematical process by ++**deducing structures**++ present in the input data

![](https://www.datavedas.com/wp-content/uploads/2018/05/3.1.2-UNSUPERVISED-LEARNING-1-K-1.jpg)
[Another example](https://qph.fs.quoracdn.net/main-qimg-e510d5175c56d0b7d78e8c59a7a8c8d5)

_**When to use:**_ To pre-process the data, during the exploratory analysis or to pre-train supervised learning algorithms.

## Semi-Supervised
A combination of both Supervised/Unsupervised approach. Input data is a mixture of labeled and unlabelled examples, hence must learn the structures to organize the data as well as make predictions.

![](https://3qeqpr26caki16dnhd19sv6by6v-wpengine.netdna-ssl.com/wp-content/uploads/2013/11/Semi-supervised-Learning-Algorithms.png)

One of part of algorithm, called the generator, tries to create new data points that mimic the training data. The other part, the discriminator, pulls in these newly generated data and evaluates whether they are part of the training data or fakes. The networks improve in a positive feedback loop — as the discriminator gets better at separating the fakes from the originals, the generator improves its ability to create convincing fakes.
![](https://blogs.nvidia.com/wp-content/uploads/2018/07/GANgraphic-672x248.png)

When to use: This method is particularly useful when extracting relevant features from the data is difficult, and labeling examples is a time-intensive task for experts.

## Reinforced
Algorithm (aka Agent in this case) focus on the end goal over structure of data. 
We use cues to train a dog to perform certain tasks and reward the dog for its action

Reinforcement learning operates on the same principle, AI agents (Mouse) are attempting to find the optimal way to accomplish a particular goal (finding nearest route to cheese), or improve performance on a specific task. As the agent takes action that goes toward the goal, it receives a reward. The overall aim: predict the best next step to take to earn the biggest final reward.

![](https://cdn-images-1.medium.com/max/1200/1*4u2GtNnMa9xso1WkLh7hVA.png)

When to use: ??

References:
1. [Nvidia Blog](https://blogs.nvidia.com/blog/2018/08/02/supervised-unsupervised-learning/)
2. [machinelearningmastery](https://machinelearningmastery.com/a-tour-of-machine-learning-algorithms/)

# ML Algorithms Taxonomy
![](https://s3.amazonaws.com/MLMastery/MachineLearningAlgorithms.png?__s=qobtooysrpsrn4vjpyom)

[Read more about algorithms >>](https://machinelearningmastery.com/a-tour-of-machine-learning-algorithms/)

# [Must learn for 2018](http://bigdata-madesimple.com/10-machine-learning-algorithms-know-2018/)

