# In Class Programming 9 <br>
## MongoDb CRUD & Search<br>
## @Authors: Sayed Khushal Shah & Zeenat Tariq <br>
Code URL: [Source Code](https://github.com/zeenatkhushal/Student-Record/tree/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%209/Source)<br>
### Objectives <br>
The main objectives of ICP 9 were: <br>
1. Create an account in Mlab.com then create a new collection for our database and assign a user to it so that user will be able to push data to the database and get data from the database.
2. Create a document with fields UserID, First Name, Last Name, Mobile Number, City and Subject.
3. After insertion of data successfully design a good UI/UX for the web application to search the database for a record filtered by a phone number.
### Features <br>
NodeJs, HTML, MongoDb<br>
### Steps <br>
Initially we created a user account on MLab.com which is a mongo DB platform to get access of the available features. We create a database to start using our application, for the purpose of storing data in mongoDb we need to create collection and assign a new user to it. The user created on name ZeenatKhushal will be able to post data from html forms to mongo DB and fetch data from mongo DB. After setting up all appropriate paths and configuring the database path, database name, Collection and user. We create a web form in which search can be performed by phone number. When search is performed it returns the full result of the userID who have the phone number that was searched for<br>
#### Code Snippets & Results: <br>
The below is screenshot of code snippet for Search HTML webpage its , web browser GUI display interface and displayed result that was fetched from the database. <br><br>
![Search Code Snippet](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%209/Documentation/Code_Search.jpg)
<br><br>
![Search GUI](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%209/Documentation/search_code.jpg)<br><br>

![Displayed Result](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%209/Documentation/display_result.jpg)

<br><br>

The below screenshot is the code snippet for Mong.js file from where data is inserted to the database. And the Mlab web display to show data was inserted successfully<br><br>
![Data Insertion](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%209/Documentation/source_code_mongo.jpg)<br><br>

![Record Inserted](https://github.com/zeenatkhushal/Student-Record/blob/master/Semester%201/CS5551-Advance%20Software%20Engineering/ICP%209/Documentation/record_inserted_success.jpg)

<br><br>
### Configuration <br>
Npm was installed to run the web service. By running the index.html file it runs the html file in web browser using localhost as a server<br>
### Limitation	
NPM, Server Loading, Server side JavaScript and Connectivity to MongoDB, Correct paths, MongoDb Collections and users. <br>
### References <br>
https://www.npmjs.com/ <br>
https://www.mlab.com
