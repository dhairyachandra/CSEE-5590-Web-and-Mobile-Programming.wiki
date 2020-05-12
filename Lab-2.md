# LAB ASSIGNMENT

## Submitted By
**TEAM ID:** 1

* Dhairya Chandra (5)
* Ashish Pant (19)
* Tanvi Jain (11)
* Josh Joshua Oguntimehin (18)

# INTRODUCTION

Q1. Create an Andriod application by considering the following features. The app should have good UI/UX.
* Include features such as login, signup, and social login.
* After login, the application should display a welcome message with user details (e.g., username, gender, university, branch, profile image,etc.). No limit on user details, you can use your creativity on this screen. Consider the UMKC Pathway details as an example.
* It should have a logout button.

Q2. Create an Android application having following features:
* Service: Use at least two hardware features like Location or Sensors or Media or Microphone or Camera etc.
* API: Use any of the Machine Learning/ Social Media related API (Except the one used in ICP3)
* Storage: Use either firebase or open SQLite or file storage
* Layout: Use at least one Grid Layout
* UI/UX Design: The app should have a good UI/UX. Don't limit yourself to given examples, and you can be more creative.
* Consider any chat application as an example (e.g., WhatsApp)

# OBJECTIVE
In this lab assignment, we have learned how to integrate multiple functionalities into a single app.
* Camera access
* Location coordinated(lat, long)
* Storage access
* Fetching feed from API
* Microphone permissions
* Social Login
* Firebase Linking

We also explored different layouts for creating a much more effective application for the user.

# QUESTION 1

In this application we have used Google API for the social login and displaying the details of the logged user.

* This is the login page where user has option to use Google Sign in

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%201/Screenshot%202020-05-11%20at%207.42.22%20PM.png)

* This is the user registration page where user has to fill email address and password

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%201/Screenshot%202020-05-11%20at%207.43.33%20PM.png)

* When user click on Google Sign in then the account will be fetched from the device and user have to choose any of their google account

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%201/Screenshot%202020-05-11%20at%207.43.44%20PM.png)

* Log in user will have all details like: Image, Name, Email ID, Unique ID, University and logout button

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%201/Screenshot%202020-05-11%20at%207.44.21%20PM.png)

## CODE

* This is the main activity code where user has to choose Google Sign in and the Google API is called on the main activity.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%201/main.png)

* When the user is logged in then the multiple details will be shown to the user like:
1. Profile picture 
2. Full Name
3. Email ID
4. Unique ID
5. University Name

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%201/profile.png)

# QUESTION 2

In this application we have used all the multiple components of our mobile devices like camera, location, microphone etc.

* First we have a login page where user can login using their Id Password or Sign-up.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/App/Screenshot%202020-05-11%20at%205.37.43%20PM.png?raw=true)

* For registration user needs to provide email and password.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/App/Screenshot%202020-05-11%20at%205.37.53%20PM.png?raw=true)

* After login users will have multiple features to use like camera, voice record, etc.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/App/Screenshot%202020-05-11%20at%205.38.15%20PM.png)

* Using the camera.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/App/Screenshot%202020-05-11%20at%205.38.50%20PM.png?raw=true)

* Using the recording.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/App/Screenshot%202020-05-11%20at%205.39.02%20PM.png)

* Using the Google Maps API with Location.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/App/Screenshot%202020-05-11%20at%205.39.16%20PM.png)

* Using the application to save text to memory.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/App/Screenshot%202020-05-11%20at%205.40.27%20PM.png?raw=true)

* Using BBC News API to show News.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/App/Screenshot%202020-05-11%20at%205.40.39%20PM.png?raw=true)

## CODE

* Using the following code for using the camera intent to get the image.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/Code/Camera.png)

* Using the following code we get the voice of the user and record it to memory.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/Code/Audio.png)

* Using the following code we got the map and search functionality to work

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/Code/Maps.png)

* Using the following code we saved the text entered and retrieved it.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/Code/Storage.png)

* Using the following code we got the latest news using the BBC API.

![](https://github.com/dhairyachandra/CSEE-5590-Web-and-Mobile-Programming/blob/master/Mobile%20Programming/Lab2/Documentation/Task%202/Code/News.png)

# CONCLUSION 
We have learned how to make mobile applications using multiple android permissions like: camera, location, microphone etc. Worked with multiple layouts to make application according to the needs. Also learned how to fetch data from API.

