# Interfaces explained

## Homescreen

<img src="https://github.com/SoftwareForSchools/StudentCheck/blob/master/Images/Homescreen_Disabled.jpg?raw=true" width="49%" alt="Check repo for homescreen_disabled">
<img src="https://github.com/SoftwareForSchools/StudentCheck/blob/master/Images/Homescreen_Enabled.jpg?raw=true" width="49%" alt="Check repo for homescreen_enabled">

This is the main screen of the application. 

The two indicators in the top of the screen show whether the application is ready to start scanning students, these both need to be green. When the indicator is red it is not ready to scan. By presssing the text of an indicator it will display a message to explain what the user needs to do to make it work.

The grey box in the middle of the screen displays a log. This log shows which user was checked in and whether it was successful.

In the bottom of the screen are two buttons. The "update bedrijfspunten" button will validate the currently checked in students and grant them their points. This button can be used while scanning students or at the very end when all student are checked in.

The button "check in via studentnummer" is for students who forgot to bring their studentcard. With this button the user can manually insert their studentnummer to check in without a studentcard.

## Slidebar
<img src="https://github.com/SoftwareForSchools/StudentCheck/blob/master/Images/Slidebar.jpg?raw=true" width="50%" alt="Check repo for slidebar">

The slidebar is used to navigate to other pages. It is opened by pressing the hamburger icon in the topleft corner of the screen or by swiping from the left side of the screen to the right.

## Checked In
TODO: implement Checked In page
This page could show the users which users are currently checked in

## Database
TODO: implement database page
In this page the user could retrieve information from the database, and display it in the app.