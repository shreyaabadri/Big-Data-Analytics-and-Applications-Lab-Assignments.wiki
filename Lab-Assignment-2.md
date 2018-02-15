# BIG DATA ANALYTICS AND APPLICATIONS

## LAB ASSIGNMENT #2

## Team Members

Shreyaa Sridhar - 21

Khushbu Kolhe - 9 

## Objective 

* To build a simple application to give the summary of a video by using Clarifai API. Using OpenImg Library to extract the key-frame images from the Clarifai API.

* To classify the images collected from videos or dataset(for your project) using the below classification algorithms 

1. Naïve Bayes Model

2. Random Forest Model

3. Decision Trees Model

## Features 
 
### Clarifai API

The Clarifai API offers image and video recognition as a service.You send inputs (an image or video) to the service and it returns predictions.The type of prediction is based on what model you run the input through. For example, if you run your input through the 'food' model, the predictions it returns will contain concepts that the 'food' model knows about. If you run your input through the 'color' model, it will return predictions about the dominant colors in your image.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/ClarifaiAPI.png">

### OpenIMAJ
OpenIMAJ is a set of libraries and tools for multimedia content analysis and content generation. OpenIMAJ is very broad and contains everything from state-of-the-art computer vision and advanced data clustering, through to software that performs analysis on the content, layout and structure of webpages.

### Naive Bayes Model

Naive Bayes classifiers are a family of simple probabilistic classifiers based on applying Bayes theorem with strong independence assumptions between the features.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/naivebayes1.JPG">

Naive Bayes classification formula is 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/naiveformula.JPG">


### Random Forest Model

Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/rf1.JPG">

### Decision Tree Model

Decision tree learning uses a decision tree (as a predictive model) to go from observations about an item (represented in the branches) to conclusions about the item's target value (represented in the leaves). It is one of the predictive modelling approaches used in statistics, data mining and machine learning. Tree models where the target variable can take a discrete set of values are called classification trees; in these tree structures, leaves represent class labels and branches represent conjunctions of features that lead to those class labels. Decision trees where the target variable can take continuous values (typically real numbers) are called regression trees.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/decisiontree1.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/decisiontree2.JPG">


## Steps Involved

### Random Forest Model

1. Spark is initialized and 

## Configuration 

* Intellij IDE 

* Apache Spark( we have used the spark 2.2.1 version )


## Source Code

### Video Annotation

https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/tree/master/LAB2/Source/Video%20Annotation

### Image Classification

https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/tree/master/LAB2/Source/Image%20Classification

## Contribution 

Shreyaa Sridhar (21) - 50 %

Khushbu Kolhe (9) - 50%


## References 


