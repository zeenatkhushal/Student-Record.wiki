# In Class Programming 3<br>
# Linear Regression and K-Mean Clustering<br>
# @Authors: Sayed Khushal Shah && Zeenat Tariq<br>
# Code URL: [Source Code](https://github.com/zeenatkhushal/Student-Record/tree/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-3)<br>

### Objectives<br>
The main objectives of ICP 3 was:<br>
1. Build a model of linear regression from the provided 3D Road Network for 50 iterations, the model should be set for 70% training and 30% of testing on the data set. After execution , the program should be able to Report training mean square error and Report testing mean square error.<br>
2. Write a Program for K-Mean clustering for the data set provided separated by comma (3D Road Network). Analyze the result by executing a 3 class and 4 class cluster models.<br>

### Features<br>
Scala, Spark, IntelliJ IDEA<br>

### Steps <br>
1. At the first instance 3D Road Network data was loaded in the program as a text file. The data inside the file having commas between the data was separated using “Split” command. Then the 70-30 threshold of training and testing was fixed and finally the number of iteration was defined. The following image shows the code and result of the executed program <br>

![Linear Regression Code](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-3/Documentation/code-Linear-70-30.jpg)<br><br>

Result: <br>
![Linear Regression Output](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-3/Documentation/Output-Linear.jpg)<br><br>


2. For K-Mean clustering the provided 3D Road Network data was loaded into the program, then the comma separated data was split in different sectors. After executing the program with 2,3 or 4 clusters it was analyzed that data is shifted more frequently between clusters when clusters are increased in number, while the error rate is greater for small number of clusters. Using 3 clusters, the data points were divided among 3 clusters while using 4 clusters, the data points were divided among 4 clusters. The following images shows the code and complete results of the clusters and its changes by increasing and decreasing clusters.<br>

### K-Means 3 Cluster Code: <br>
![K-Means 3 Cluster Code](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-3/Documentation/kmeans-code.jpg)

### Result: [Complete Output](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-3/Documentation/kmeans-output-3-class.txt) <br>
![Output-3-Cluster-KMeans](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-3/Documentation/kmeans-output-3-class.jpg)<br><br>

### K-Means 4 Cluster Code: <br>

![4-Cluster-Code](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-3/Documentation/kmeans-code-4-class.jpg)<br><br>

### Result: [Complete Output](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-3/Documentation/kmeans-output-4-class.txt)<br>
![Output-4-Cluster-KMeans](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-3/Documentation/kmeans-output-4-class.jpg)<br><br>


### Configuration<br>
The IntelliJ Integrated Development Environment (IDE) was used to modify the source code provided in ICP exercise. Scala/Spark was used to execute the program and get the desired output.<br>

### Limitation<br>
3D Road Network data was required to get the required results of the Linear Regression model and K-Mean Clustering. The analysis was done on the basis of the data provided. <br>

### References
Junaid, S. (2018, Jan). CS5542-Tutorial2A-SparkSourceCode. Retrieved from UMKC-box: https://umkc.app.box.com