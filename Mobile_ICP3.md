# Earthquake Info App:
Create a mobile application with the following requirements

The main activity should be a list of earthquakes with information as shown below:

* On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser.

* Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xmlto complete the functionality

Given API: [Earthquake API](https://earthquake.usgs.gov/fdsnws/event/1/)

# CODE

## Android Manifest.xml

In this file, we are adding internet permissions.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Mobile_Lesson3/Documentation/AndroidManifest.PNG)

## Queryutils.java

* Create the URL GET Request.
* Open the connection

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Mobile_Lesson3/Documentation/Queryutils.PNG)

* Parsing the json string
* Fetched the values of msg,time,place and url

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Mobile_Lesson3/Documentation/Queryutils1.PNG)

* API URL to fetch the request from USGS
![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Mobile_Lesson3/Documentation/EarthquakeActivity.PNG)

* Create a new intent to view the earthquake API

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Mobile_Lesson3/Documentation/EarthquakeActivity1.PNG)

# OUTPUT

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Mobile_Lesson3/Documentation/earthquake-1.PNG)

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Mobile_Lesson3/Documentation/earthquake-3.PNG)