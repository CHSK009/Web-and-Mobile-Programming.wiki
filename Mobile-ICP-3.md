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
* Then, in QueryUtils.java file i have performed three Todo operations: First i have created a URL from request URL string and made a GET request to it. 
  url = new URL(requestUrl);
* Then I have performed read operation from the URL connection and stored the JSON response as a string and then I have parsed this JSON response string 
  into JSON object to obtain values earthquake parameters like: magnitude, Place, time and URL.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/queryutils1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/queryutils2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/queryutils3.png?raw=true)
* EarthquakeAdapter.jave file is used to create an list item layout for each earthquake and created list item layouts will be provided to an adapter to 
  display to the user.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq_adapter1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq_adapter2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq_adapter3.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq_adapter4.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eq_adapter5.png?raw=true)
* Then in the AndroidManifest.xml file i have added the internet permission which is the fifth Todo operation in the application.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/manifest.png?raw=true)
* The below are the Xml files corresponding to java files in the application and also for styling.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/actionbar.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eqactivity.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eqlist.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eqlist1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/eqlist2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/colors.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/colors1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/styles.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/strings.png?raw=true)

# output
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/report.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/info.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/map.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%203/Documentation/icon.png?raw=true)
