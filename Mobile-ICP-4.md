# NAME       :- Sai Krishna Chilukuri
# Class ID   :- 7
# Student ID :- 16279791

# In Class Programming(ICP)

1. Google Maps:
a. Modify the LocationActivityclass to display user's current location with a marker on the map
b. Hint: Use Location service and Geocoder classes to complete the task
c. Reference: https://developers.google.com/maps/documentation/android-api/current-place-tutorial
2. Camera:Modify the CameraActivityclass to capture the image
3. Audio (microphone): Modify the AudioRecordingActivityclass to record and reply the audio
4. Storage:Modify the StorageActivityclass to store and display the stored text

# Source code
* In this ICP we were asked to access hardware components of the android system like Location, camera, microphone and Storage.
* The MainActivity.java file contains four buttons related to the four hardware components. If we click on any of the button then we will be redirected 
  to the corresponding java class.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/main.png?raw=true)
* When the user clicks on display current location then he will redirected to the below page.
* In order to obtain the user's current location we need to obtain maps and location so i have generated the Google maps API token and placed them in the 
  strings.xml and androidmanifest.xml file. Then i have requested the ACCESS_FINE_LOCATION(permission for GPS provider) and 
  ACCESS_COARSE_LOCATION(permission for network provider) in order to obtain the user's current location.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/location1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/location2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/location3.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/location4.png?raw=true)
* When the user clicks on capture a photo then he will redirected to the below page.
* I have changed the ACTION_IMAGE_CAPTURE function so that when the user clicks on the camera button then the camera app will be opened and we can 
  capture the image. And also the captured image is displayed below the camera button.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/camerajava.png?raw=true)
* When the user clicks on Record Audio button then he will redirected to the below page.
* There are four options available on the screen: start a recording, stop a recording, play a recording and stop play.
* When the users clicks on start recording then we need to allow the microphone to record the audio by giving the permission.
* The have written the methods: startRecord(), stopRecord(), playRecord(), and stopPlay() inorder to obtain the required functionality for accessing the 
  microphone hardware component of the android system.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/recording1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/recording2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/recording3.png?raw=true)
* When the user clicks on Save Notes button then he will redirected to the below page.
* Here the user needs to enter the text to be stored in the empty field provided and he need to click on the save button. To see the store text he need 
  to click on the load button.
* If the user wants to store more information he can simply add it through the field provided and the added text will be appended to the already existing 
  text stored.
* The StorageActivity.java file contains save and load methods to get the required functionality.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/storage1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/storage2.png?raw=true)
* The Corresponding xml files used in this application and gradle file
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/actionbar.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/mainxml1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/mainxml2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/locationxml.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/cameraxml.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/recordingxml1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/recordingxml2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/storagexml1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/storagexml2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/strings.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/styles.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/gradle.png?raw=true)

# Output

![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/mainscreen.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/location.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/camera.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/takingpic.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/pictaken.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/recording.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/savingtext.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/loaddata.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/Mobile%20ICP%204/Documentation/appendingdata.png?raw=true)
