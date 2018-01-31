# BIG DATA ANALYTICS AND APPLICATIONS

## LAB ASSIGNMENT #1 : Spark Transformation and  Actions

## Team Members

Khushbu Kolhe - 9 

Shreyaa Sridhar - 21

## Objective 

### 1) Write Spark Transformations and Actions to find the users who have rated more than 25 items from an file which contains 100000 movie ratings by 943 users on 1682 items. 

Input : u.data file from the movielens dataset.

Output: List of (userid of the user who has rated more than 25 items, Number of items that he has rated)

### 2) Create a Github Account

### 3) Create ZenHub Account: Create a board, 3 milestones, at least 5 issues and show the analytics graph.

## Features 

 
maps() - This function will be applied to the source RDD and eventually each elements of the source RDD and will 
         create a new RDD as a resulting values.D.

reduceByKey() -  Merges the values for each key using an associative and commutative reduce function. This will
                 also perform the merging locally on each mapper before sending results to a reducer, similarly
                 to a "combiner" in MapReduce. Output will be hash-partitioned with the existing partitioner/
                 parallelism level.

filter() - Return a new RDD containing only the elements that satisfy a predicate.

saveAsTextFile() - save and return the text file in the file path directory

collect() - This collects and returns the elements of the dataset as an array back to the driver program.



## Steps Involved

### 1 ) Transformation Action : The transformations written for this assignment will to find the count of users who have rated more than 25 items from input file  u.data. 

Transformation 1:
**_ val lineLengths = lines.map(line => line.split("\t")).map(k=>(k(0),1)).reduceByKey(_+_)_** 
 
This splits each line  based on their tab spacing and an array is formed.
From the array formed the first element ("UserId") is taken and is assigned 1. 
The reduceByKey functions finally counts the element k(0) and a reduced array of k(0) and its count is formed.


Transformation  2: 
**_val filterkey= lineLengths.filter(_._2 > 25 )_**

Here from the reduced array the filter is applied for count greater than 25 




### 2 )Actions: This will save the output in a text file and will also collect the output

Action 1:
_**lineLengths.saveAsTextFile("Output")**_

This saves the elements of the data set as a text file in a filepath directory

Action 2:
_**val collect=lineLengths.collect()**_

This collects and returns the elements of the dataset as an array back to the driver program.




### Screen Shots : 

Code Running Successfully

![image1](https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/CodeRanSuccessfully.png)

OutputFile 1

![image1](https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/OutputFilePart1.png)

OutputFile 2

![image1](https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB1/Documentation/OutputFilePart2.png)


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
