# In Class Programming 8<br>
# Due Date: 03-09-2018 <br>
# Tensor Flow Program (SoftMax Classification) <br>
# @Authors: Sayed Khushal Shah & Zeenat Tariq<br>
## Code URL: [Source Code](https://github.com/zeenatkhushal/Student-Record/tree/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Source)<br>
### Objectives <br>
The main objective of ICP-8 was to write a tensor flow program for the following task. <br>
1.Implement Softmax Classification for MNIST Dataset and report its accuracy. Show the tensor board for the task. <br>
2.Compare the logistic and Softmax Regression. <br>
3.Explain placeholders and feed_dict. <br>
### Features <br>
Pycharm, Tensorflow, Tensorboard <br>
### Steps <br>
#### 1.SoftMax Classification for MNIST Dataset
The source code was executed using Pycharm. SoftMax Classification for MNIST Dataset was implemented. The below screenshot shows the code snippet and the result shows the computation graph, bias, weights and histograms obtained by executing the given data. <br>
#### Code Snippets <br>
![Train data](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Documentation/code_snippet_train_icp8.jpg)<br><br>
![Test data](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Documentation/code_snippet_test_icp8.jpg)<br><br>
The command used for running the tensor board was:<br>
tensorboard --logdirectory train <br><br>
The below image shows the code for loading graphs in tensor board. <br><br>
![Command tensor board](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Documentation/command_start_tensorboard_icp8.jpg)<br>
### Results:
#### 1. Accuracy
The below screen shot shows the accuracy obtained from the trained data <br><br>
![Accuracy](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Documentation/accuracy_icp8.jpg)<br><br>
#### 2. Graph
The below screenshot shows the graph obtained using tensor board. <br><br>
![Graph](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Documentation/main_graph_icp8.jpg)<br><br>
#### 3. Bias and Weights
The below images shows the bias and weights obtained using tensor board. <br><br>
![Bias](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Documentation/bias_train_tensorboard_icp8.jpg)<br><br>
![Train weight](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Documentation/weight_train_icp8.jpg)<br><br>
![Max Weight](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Documentation/max_weight_icp8.jpg)<br><br>
#### 4. Histogram
The below image shows the histogram obtained using tensorflow. <br><br>
![Histogram](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-8/Documentation/cross_hint_histogram_icp8.jpg)<br>
#### 2. Logistic Regression vs. SoftMax Regression
Logistic Regression is used in binary classification while the SoftMax Regression is a generalization of logistic regression that we can use for multi-class classification by assuming that the classes are mutually exclusive. SoftMax Regression is also known as multinomial Logistic Regression as it generalizes logistic Regression to multi class program that is with more than two possible discrete outcomes. 
#### 3. Placeholders and feed_dict
A placeholder is a variable that provide entry points for data to computational graph. We create a placeholder x that is a place in memory is reserved where we can store values later on with feed_dict. 
A feed_dict is a python dictionary mapping from tf. placeholder vars (or their names) to data (numpy arrays, lists, etc.). Placeholders do not need to be statically sized. A placeholder generates an error if it is executed without a feed, so feed_dict is necessary to enter data in a placeholder. Forexample the following code can be used for place holder and feeding data.<br><br>
import tensorflow as tf<br>
x=tf.placeholder(“float”, None)<br>
y=x * 4<br>
A session should be created to run the operation. <br>
With tf.session as session:<br>
result=session.run(y, feed_dict={x: [1, 2, 3]})<br>
print (result)<br>
#### Output<br>
Running y can give us the result of [4, 8, 12]<br>
### Configuration <br>
PyCharm, tensor flow and tensor board were configured to run the source code and obtain the results. <br>
### Limitation <br>
64-bit python is required for Tensor flow <br>
### Reference <br>
https://www.tensorflow.org/
