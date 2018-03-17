# In Class Programming 9<br>
# Due Date: 03-16-2018 <br>
# Tensor Flow Program (CNN Model) <br>
# @Authors: Sayed Khushal Shah & Zeenat Tariq<br>
## Code URL: [Source Code](https://github.com/zeenatkhushal/Student-Record/tree/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-9/Source)<br>
### Objectives <br>
The main objective of ICP-9 was to write a tensor flow program for the following task. <br>
1. Train CNN Model using different optimizers and compare their results. <br>
2. Change the configuration of the CNN Model. Use filter size 16, 36 and 128. Report the results
3. Show the tensor board of the tasks. 
### Features <br>
Pycharm, Tensorflow, Tensorboard <br>
### Steps <br>
### CNN Model for MNIST Dataset
The source code was executed using Pycharm. CNN Model for MNIST Dataset was implemented for adam and adagrad optimizers. The filter used were of the size 16, 36 and 128. The below screenshot shows the code snippet and the result shows the cross entropy and histograms obtained by executing the given data. <br>
#### Code Snippets <br>
#### 1. Adam Optimizer
![Adam](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-9/Documentation/CodeSnippet%20Adam.png)<br><br>
#### 2. Adagrad Optimizer
![Adagrad](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-9/Documentation/adagrade%20code%20snippet.png)<br><br>
### Result
#### Accuracy
The below screen shot shows the accuracy obtained from the trained data using adam optimizer<br><br>
![AdamAccuracy](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-9/Documentation/Adam%20Output(16%2C%2036%2C%20128).png)<br><br>
The below screen shot shows the accuracy obtained from the trained data using adagrad optimizer<br><br>
![Adagrad](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-9/Documentation/result%20adagrad.png)<br><br>
### Tensor Board
The command used for running the tensor board was:<br>
tensorboard --logdirectory train <br><br>
The below image shows the code for cross entropy and histogram in tensor board for adam optimizer. <br><br>
![HistogramAdam](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-9/Documentation/Histrogram%20adam.png)<br><br>
![CrossEntropyAdam](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-9/Documentation/Cross%20entropy.png)<br><br>
The below image shows the code for cross entropy and histogram in tensor board for adam optimizer. <br><br>
![AdagradHistrogram](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-9/Documentation/CrossHist_adagrad.png)<br><br>
![AdagrdaCrossEntropy](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5542-Big%20Data%20Analytics/ICP-9/Documentation/crossentropy%20adagrad.png)<br><br>
### Configuration <br>
PyCharm, tensor flow and tensor board were configured to run the source code and obtain the results. <br>
### Limitation <br>
64-bit python is required for Tensor flow <br>
### Reference <br>
https://www.tensorflow.org/
