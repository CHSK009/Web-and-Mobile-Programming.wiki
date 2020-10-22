# NAME       :- Sai Krishna Chilukuri
# Class ID   :- 7
# Student ID :- 16279791

# In Class Programming(ICP)

## Simple Login:
Create a basic login application
Understand the starter code given for text view, button view and make a simple login application with the following requirements.
1. The main activity should look as below (make suitable changes to the login app!).
2. Create the 'LOGIN' button in login screen
3. When clicked on 'LOGIN' button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user
4. Create the 'LOGOUT' button in welcome screen
5. When clicked on 'LOGOUT' button, the screen should navigate to login screen

## Source code
* In this ICP we were asked to create an Android application for Login page using Android Studio where the user need to enter the username and password 
  and, when he clicks on the login button the application should redirect to a welcome screen.
* First i have installed the JDK(Java development Kit) and Android Studio.
* Then i have created 2 Empty Activities and each activity consist of files with extensions .java and .xml
* One of the empty activity created is used for Login page(MainActivity.java,activity_main.xml) and the other one is used for welcome 
  screen(HomePage.java, activity_home_page.xml).
* In both the xml files : activity_main.xml, activity_home_page.xml I have performed drag and drop of the required fields(example: 
  username, password, login, logout) into the layout that are to be displayed on the Mobile Application into the layout and constrained them so that all 
  the fields are properly aligned on the application.
* Then in the MainActivity.java file I have initialized some variables and declared them as private and these variables are assigned with the values from 
  id's in the activity_main.xml file
* I have defined username and password variables with static values and if the credentials entered using the mobile application didn't match with this 
  static values then a text "Invalid Credentials" is displayed on the screen. To limit the number of attempts to login I have initialized a counter which 
  will be decremented each time when the user enters invalid credentials.
* I have initialized a flag which toggles when valid credentials are entered through the login screen and when the flag toggles the welcome page can be 
  seen.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/android_manifest.xml.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/mainactivity1.java.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/mainactivity2.java.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/Homepage.java.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/activitymain.xml.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/activitymain.xml1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/activity_home_page.xml.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/actionbar.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/dashboard.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/styles.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/colors.png?raw=true)

## Output

![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/output.png?raw=true)
### entering credentials
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/entering%20credentials.png?raw=true)
### Attempts remaining
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/attempts1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/attempts0.png?raw=true)
### logout screen
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/outpurlogin.png?raw=true)
### APK
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP1/Documentation/output3.PNG?raw=true)

