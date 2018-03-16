# BIG DATA ANALYTICS AND APPLICATIONS

## LAB ASSIGNMENT #4

## Team Members

Shreyaa Sridhar - 21

Khushbu Kolhe - 9 


## Objective 

To write a TensorFlow program for the following Task. 

1. Implement linear regression for your project dataset 

2. Plot training cost using Matplotlib in python. 

3. Implement SoftMax Classification for your project Dataset. Report accuracy

4. Visualizations (Tensor Board): training and testing both.


## Features 
 



### Tensorflow

TensorFlow is an open source software library for numerical computation using data flow graphs. Nodes in the graph represent mathematical operations, while the graph edges represent the multidimensional data arrays (tensors) communicated between them. The flexible architecture allows you to deploy computation to one or more CPUs or GPUs in a desktop, server, or mobile device with a single API. TensorFlow was originally developed by researchers and engineers working on the Google Brain Team within Google's Machine Intelligence research organization for the purposes of conducting machine learning and deep neural networks research, but the system is general enough to be applicable in a wide variety of other domains as well.

### MNIST Classification

MNIST is a simple computer vision dataset. It consists of images of handwritten digits like these:

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/5041.JPG">

It also includes labels for each image, telling us which digit it is. For example, the labels for the above images are 5, 0, 4, and 1.

The MNIST data is hosted on Yann LeCun's website. If you are copying and pasting in the code from this tutorial, start here with these two lines of code which will download and read in the data automatically:

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/code.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/image.JPG">

Each image in MNIST has a corresponding label, a number between 0 and 9 representing the digit drawn in the image.

### Linear Regression

Linear regression is a basic and commonly used type of predictive analysis.  The overall idea of regression is to examine two things: 

(1) does a set of predictor variables do a good job in predicting an outcome (dependent) variable?  

(2) Which variables in particular are significant predictors of the outcome variable, and in what way do they–indicated by the magnitude and sign of the beta estimates–impact the outcome variable.

These regression estimates are used to explain the relationship between one dependent variable and one or more independent variables.  The simplest form of the regression equation with one dependent and one independent variable is defined by the formula y = c + b*x, where y = estimated dependent variable score, c = constant, b = regression coefficient, and x = score on the independent variable.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/linear.JPG">

### SoftMax Regression Model 

Softmax regression is a generalized form of logistic regression which can be used in multi-class classification problems where the classes are mutually exclusive.The hand-written digit dataset used in this tutorial is a perfect example. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/softmax.JPG">

## Steps Involved

In this assignment we are using our project dataset, to do so we need to convert the images to mnist format.

We refered this https://github.com/gskielian/JPG-PNG-to-MNIST-NN-Format to convert our images.

First, we resize our images to 28X28 size format.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/resize-script.JPG">



Now we run the **convert-images-to-mnist-format.py** and the mnist files are created successfully.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/jpgtomnist.png">

We are using this Mnist files to train our model for both Linear Regression and Softmax Regression.

### Linear Regression

The MNIST_data generated was considered as input. Here we have used the following code to obtain accuracy for our linear regression model.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Linear%20Regression/code1.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Linear%20Regression/code2.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Linear%20Regression/code3.JPG">

Here we have set the Validation size to be 200 and Learning rate as 0.1.

On running this code, the following output was generated.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Linear%20Regression/output.JPG">

**Accuracy of our model is 24.6%**

Graph shows the Training cost and Loss value 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Linear%20Regression/graph.JPG">

The training cost for the first epoch is **2.15** whereas the training cost of last epoch is **0.73**. Even though there are few variations the model is good.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Linear%20Regression/output1.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Linear%20Regression/output2.JPG">


### SoftMax Regression

The MNIST_data generated was considered as input. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/mnist_data.png">

Here we have used the following code to obtain accuracy for our linear regression model.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/code1.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/code2.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/code3.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/code4.JPG">

Here we have set the Validation size to be 100.

First, we run the **mnist_train.py** to train our model.The code ran successfully and mnist_model was generated.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/mnist_train.png">

Now we use the trained model to test the accuracy of model.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/mnist_test.png">

**Accuracy of our model is 36.66%**

Launch the tensorboard to view the different Visualizations.

**tensorboard --logdir=train**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/tensorboard.JPG">

### Tensorboard Visualizations generated 

**Cross-entropy**

The cross entropy has decreased very slowly from approx. 2.10 in first epoch to approx. 1.60 in the 1000th epoch

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/crossentropy.png">


**Graphs**

The graph visualization helps to understand the complicated tensorflow computation.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/graph.png">

**Distributions**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/distributioncrosshist.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/distributionbias.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/distributionmaxweight.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/distributionweights.png">

**Histograms**

The histogram shows how the distribution of tensors like weight, bias, cross_entropy has changed over time.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/histogrambias.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/histogramcrosshist.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/histogrammaxweight.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/Softmax%20Regression/histogramweights.png">

## Compare Accuracy of Linear and Softmax Regression

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB4/Documentation/accuracy.JPG">

Based on our project dataset, the Softmax Regression has better accuracy of 36.66%


## Configuration 

* PyCharm  

* Tensorflow using Anaconda 3

* Python 3.6



## Source Code

### Linear Regression

https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/tree/master/LAB4/Source%20Code/Linear%20Regression

### Softmax Regression

https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/tree/master/LAB4/Source%20Code/Softmax%20Regression



## Contribution 


Shreyaa Sridhar (21) - 50 %

Khushbu Kolhe (9) - 50%


## References 

http://www.xiaoliangbai.com/2017/02/01/tensorflow-applying-linear-regression-on-mnist-dataset

https://github.com/gskielian/JPG-PNG-to-MNIST-NN-Format
