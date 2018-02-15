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

### VIDEO ANNOTATION

1. Spark libraries are imported and spark is initialized.

2. Here we are analyzing video using Clarifai API and the video is split into keyframes and mainframes based on distinct frames. 

3. Code ran successfully and output was generated.

**KeyFrames and MainFrames generated**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Video%20Annotation/outputForkeyframedetection.png">

**Output generated**

Clarifai API has detected these based on the image.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Video%20Annotation/image1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Video%20Annotation/image2.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Video%20Annotation/image3.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Video%20Annotation/image4.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Video%20Annotation/image5.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Video%20Annotation/image6.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Video%20Annotation/image7.png">

### RANDOM FOREST MODEL

1. Spark libraries are imported and spark is initialized.

2. We have collected the input from **Food 101 dataset** .

3. Split data into training (70%) and test (30%) and Random forest function is applied.

4. Random forest Model is built and confusion matrix is obtained.

5. Accuracy of Random Forest Model is calculated. 

**Source Code**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/random1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/random2.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/random3.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/random4.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/random5.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/random6.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/random7.png">

**Random Forest Model generated**

Code ran successfully and outputs were generated. Also the model was saved. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/Random.png">

### NAIVE BAYES MODEL

1. Spark libraries are imported and spark is initialized.

2. We have collected the input from **Food 101 dataset** .

3. Split data into training (70%) and test (30%) and Random forest function is applied.

4. Naive Bayes Model is built and confusion matrix is obtained.

5. Accuracy of Naive Bayes Model is calculated. 

**Source Code**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/naive1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/naive2.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/naive3.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/naive4.png">

**Naive Bayes Model generated**

Code ran successfully and outputs were generated. Also the model was saved. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/Naive.png">

### DECISION TREE MODEL


1. Spark libraries are imported and spark is initialized.

2. We have collected the input from **Food 101 dataset** .

3. Split data into training (70%) and test (30%) and Random forest function is applied.

4. Decision Tree Model is built and confusion matrix is obtained.

5. Accuracy of Decision Tree Model is calculated. 

**Source Code**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/decision1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/decision2.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/decision3.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/decision4.png">

**Decision Tree Model generated**

Code ran successfully and outputs were generated. Also the model was saved. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/Image%20Classification/Decision.png">

## Summary

The accuracy of Random Forest , Naive Bayes and Decision Tree Models with respect to 9 classes considered are 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/summary.JPG">

Based on our dataset we have received low accuracy for all models. But on comparing the values based on our data, Decision Tree model is the best model based on the accuracy. Naive Bayes seems to be the lowest accuracy model based on the dataset for 9 classes taken.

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

https://www.clarifai.com/developer/

https://spark.apache.org/docs/1.5.1/mllib-naive-bayes.html

https://spark.apache.org/docs/1.5.1/mllib-decision-tree.html

http://openimaj.org/
