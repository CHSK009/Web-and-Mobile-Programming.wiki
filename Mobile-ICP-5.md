# NAME       :- Sai Krishna Chilukuri
# Class ID   :- 7
# Student ID :- 16279791

# In Class Programming(ICP)
# SQLite:
1. Open the use case SQLite provided in the source code and understand how the control flows from source code to UI
2. Add the following functionality to the app:
* deleting employee or employer details
* Updating employee details
# Source Code:
* This ICP involves the usage of SQLite database which is an open source embedded database. We were provided with the source code for an application that 
  contains Employee and Employer activity.
* The Employer activity consists of the fields like: Company Name, Description and Established date and the Employee activity consists of the fields 
  like: Employee first name, Last name, DOB, Job Role, Joining Date and Company Name.
* We were asked to add the delete functionality to delete Employee and Employer details from the application and also update functionality to update the 
  Employee details.
* The below is the source code for EmployerActivity.java class. I have added the deleteFromDB() function in order to delete the records from the 
  database.
* I have created a instance for the database and used the Where clause to select the record to be deleted and after deleting the record an appropriate 
  message is displayed on the screen.
* The below is the source code for EmployeeActivity.java class. I have added UpdatetoDB() and deletefromDB() functions for deleting and updating the 
  employee records.
* Then I have created instances for the database and used the Where clause to select the record to be deleted or updated and after performing the 
  operation on the record an appropriate message is displayed on the screen.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.2.1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.2.3.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.2.4.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.3.1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.3.2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.3.2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.4.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.5.2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.5.2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.6.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.7.1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.7.2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.8.1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.8.2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.9xml.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.9.1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.9.2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.0.1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.0.2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.0.3.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.0.4.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/1.0.5.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/employeelist.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/employeelist1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/employerlist.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/employer.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/employer1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/employer2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot(204).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot(205).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot(206).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot(207).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot(208).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot(209).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot(210).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot(211).png?raw=true)

