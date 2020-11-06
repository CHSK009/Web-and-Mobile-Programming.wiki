# NAME       :- Sai Krishna Chilukuri
# Class ID   :- 7
# Student ID :- 16279791

# In Class Programming(ICP)

# Earthquake Info App

Create a mobile application with the following requirements.
1. The main activity should be a list of earthquakes.
2. On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web 
   browser.
3. Follow all the three TODO instructions in the QueryUtils.java file and two more TODO instructions in the EarthquakeActivity.java file and 
   AndroidManifest.xml to complete the functionality.

# Source Code
* In this ICP we were asked to create an android application which should display a list of information regarding earthquakes and if we click on any of 
  the item in the list it should redirect to USGS website where we can find more information about that particular earthquake in the list.
* The Earthquake.java file contains the information related to a single earthquake like: magnitude, location, time in milliseconds and url.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq2.png?raw=true)
* In Earthquake_Activity.java file i have performed the Fourth Todo operation by creating an intent to view the earthquake Uri. Then i have sent the 
  created intent to launch a new activity.
* Intent eqIntent = new Intent(Intent.ACTION_VIEW, earthquakeUri);
* startActivity(eqIntent);
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq_activity1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq_activity2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq_activity3.png?raw=true)

![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq1.png?raw=true)