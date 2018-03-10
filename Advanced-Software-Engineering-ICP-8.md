# In Class Programming 8 <br>
## Client Server Architecture for Loading Webpage & Making REST API Calls<br>
## @Authors: Sayed Khushal Shah & Zeenat Tariq <br>
Code URL: [Source Code](https://github.com/zeenatkhushal/Student-Record/tree/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%208/Source)<br>
### Objectives <br>
The main objectives of ICP 8 were: <br>
1.To use a web service that we are using for our project in the ICP and edit the code in such a way that the result is displayed through the client server architecture module. <br>
2.The REST API call should be made through server for the above web service.
### Features <br>
NPM, HTML, Client-Server Architecture <br>
### Steps <br>
There is a built-in web service introduced in HTML5 which is one of the convenient text to speech web services. We have used that specific web service for the ICP 8 task. For our final project we will be using two components for example Clarifai API and Text to speech API. For this ICP we considered text to speech to run through the server.  The server was executed using NPM command “node service.js” which start a server on localhost: 8081. After starting the web server we passed the web page to load through the server. The webpage loaded through server lags at client side due to internet issues. <br>
#### Code Snippet: <br>
The below is screenshot of code snippet for converting the specific text into speech. <br><br>
![Code Snippet](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%208/Documentation/CodeSnippet%20Webservice.png) <br><br>
![Server:Localhost](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%208/Documentation/Server%208081.png)<br><br>
#### Result: <br>
The below screenshot is for displaying the webpage through server for the designed text to speech web service. <br><br>
![Result](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%208/Documentation/Result%20webpage.png)<br><br>
#### Text to Speech Result:<br>
The below is the link to the text to speech that is played for the text written in the code above. <br><br>
[Text to Speech](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%208/Documentation/20180309_235707.mp4)<br>
### Configuration <br>
Npm was installed to run the web service. Nodeserver.js command was executed to run the server. <br>
### Limitation	
NPM, Server Loading, Server side JavaScript. <br>
### References <br>
https://www.npmjs.com/
