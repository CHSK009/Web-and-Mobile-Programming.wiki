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
* The below are the XML files for the EmployeeActicvity.java and EmployerActivity.java classes.
* In the activity_Employer i have added the delete button and in the activity_employee xml file i have added update and delete buttons.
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
* The below are the output screenshots of the application explaining the working of Employer Activity.
* The home page of the application consists of Employee Activity and Employer Activity buttons. When we click on the Employer Activity button then it 
  will get redirected to the Employer portal.
* Here we need to fill in the details if we miss any of the fields then the data cannot be saved to the database. After filling all the fields then we 
  need to click on the save button to save the record to the database.
* Then we can click on the search button to view the data saved to the database in the list view. When we click on the delete button the data will be 
  deleted from the database and nothing will be displayed in the List view.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot%20(204).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot%20(205).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot%20(206).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot%20(207).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot%20(208).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot%20(209).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot%20(210).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/sqlite/Screenshot%20(211).png?raw=true)

# Firebase:
1. Open the use case 'Firebase' provided in source code and understand how the control flows from source code to UI
2. Add  the following functionalities to the app:
* Log out
* Delete feature
# Source Code:
* Firebase is a service designed for real time collaborative applications. In this ICP we were asked to add either 'logout' or 'delete' feature to the 
  application.
* I have added Logout Feature to the application.
* In the HomeActivity.java file I have added the functionality for Logout button. When we click on the logout button we will get redirected from home 
  page to sign in page.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/forgetpassword.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/forgetpassword1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/home.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/home1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/home2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/home3.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/home4.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/login.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/login1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/login2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/login3.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/main.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/main2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/manifest.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/signup.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/signup1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/signup2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/signup3.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/signup4.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/user.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/welcome.png?raw=true)
* The below are the XML files showing the layouts of the application:
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(269).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(270).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(271).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(272).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(273).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(274).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(275).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(276).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(277).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(278).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(279).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(280).png?raw=true)
# Output
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(212).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(213).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(214).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(215).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(216).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(217).png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP5/Documentation/firebase/Screenshot%20(281).png?raw=true)
