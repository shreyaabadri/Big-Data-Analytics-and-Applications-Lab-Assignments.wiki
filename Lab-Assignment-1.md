# BIG DATA ANALYTICS AND APPLICATIONS

## LAB ASSIGNMENT #1 : Spark Transformation and  Actions

## Team Members

Khushbu Kolhe - 9 

Shreyaa Sridhar - 21

## Objective 

* Write Spark Transformations and Actions to find the users who have rated more than 25 items from an file which contains 100000 movie ratings by 943 users on 1682 items. 

Input : u.data file from the movielens dataset.

Output: List of (userid of the user who has rated more than 25 items, Number of items that he has rated)

* Create a Github Account: Create a repository in remote Github. Clone it to local machine. Create 2 (Source and Documentation) directories in local github. Put the source code of question (1)under Source directory in the local windows Github and sync it to remote Github. Include the documentation in the wiki page.

* Create ZenHub Account: Create a board, 3 milestones, at least 5 issues and show the analytics graph.

## Features 
 
* maps() - This function will be applied to the source RDD and eventually each elements of the source RDD and will 
         create a new RDD as a resulting values.D.

* reduceByKey() -  Merges the values for each key using an associative and commutative reduce function. This will
                 also perform the merging locally on each mapper before sending results to a reducer, similarly
                 to a "combiner" in MapReduce. Output will be hash-partitioned with the existing partitioner/
                 parallelism level.

* filter() - Return a new RDD containing only the elements that satisfy a predicate.

* saveAsTextFile() - save and return the text file in the file path directory

* collect() - This collects and returns the elements of the dataset as an array back to the driver program.

## Steps Involved

**1. Spark program**

<img src="

Spark libraries are imported and spark is initialized.

The transformations written for this assignment will to find the count of users who have rated more than 25 items from input file  u.data. 

**val lineLengths = lines.map(line => line.split("\t")).map(k=>(k(0),1)).reduceByKey(_+_)** 
 
This splits each line  based on their tab spacing and an array is formed.
From the array formed the first element ("UserId") is taken and is assigned 1. 
The reduceByKey functions finally counts the element k(0) and a reduced array of k(0) and its count is formed.

**val filterkey= lineLengths.filter(_._2 > 25 )**

Here from the reduced array the filter is applied for count greater than 25 

This will save the output in a text file and will also collect the output

**lineLengths.saveAsTextFile("Output")**

This saves the elements of the data set as a text file in a filepath directory

**val collect=lineLengths.collect()**

This collects and returns the elements of the dataset as an array back to the driver program.

Code Running Successfully and outputs were generated.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/CodeRanSuccessfully.png">

Screenshots of the Output files generated.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/OutputFilePart1.png">


<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/OutputFilePart2.png">

**2. Github Account creation**

After successfully logging into your GitHub account, click on the ‘New Repository’ button to create a new repository into your GitHub account.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/github%20page.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/new%20repository.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/new_respository_github.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/clone.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/clone%202.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/clone%203.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/clone%204.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/clone%20in%20remote%20github.png">


<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/s_d_folder.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/source.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/documentation.png">

## Configuration 

* Intellij IDE 

* Apache Spark( we have used the spark 2.2.1 version )


## Source Code

https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/tree/master/LAB1/Source


## Contribution 

Khushbu Kolhe (9) - 50%

Shreyaa Sridhar (21) - 50 %

## References 

https://spark.apache.org/docs/2.2.0/rdd-programming-guide.html#basics

http://backtobazics.com/big-data/spark/apache-spark-filter-example/

http://backtobazics.com/big-data/spark/apache-spark-reducebykey-example/
