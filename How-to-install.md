# How to install
## General
* Fork this git repository.
* Make changes and commit on a regular basis.
* When everything is well, make a pull request to this repository.


## Android application:
**The application automatically creates the required tables in your Oege database when logging in to the app for the first time, so it isn't necessary to run any SQL. This works out of the box.**
* The Android device needs to have a NFC scanner!
* [Download Android studio here](https://developer.android.com/studio/)
* Create a new project via the option "Check out from version control", and select your forked project.
<img src="https://github.com/SoftwareForSchools/StudentCheck/blob/master/Images/AndroidStudioCreate.jpg?raw=true" width="100%" alt="Check repo for AndroidStudioCreate">

* Pair your phone to your computer (You have to turn on Developer options and Debug modus in your phone).
* Build the application on your Android device and you should be able to login the app, using your Oege credentials.
	

## Java application:
### Database
* Make your own phpmyadmin database
* For example tables, run the sql code in your database. The SQL code is in the following directory: example_database_tables
* Tip: Make regular updates of your database, so when something goes wrong you still have your latest database.
### Application
* Install Netbeans.
* Open the following directroy in Netbeans: java_application\Check_in_symposium\hva-bu-check-in\Java applicatie
* Netbeans will tell you there are a few unresolved issues, you can resolve this issues with the mail.jar in java_application\Check_in_symposium\hva-bu-check-in\Java applicatie\libs\javamail-1.4.7 and opencsv-3.0.jar in java_application\Check_in_symposium\hva-bu-check-in\Java applicatie\libs
* Change the database settings in the TimeMySQL.java from the hvabucheckin project and the Database.java file in the studentRegistration project to your own database settings.
* For this application you need a RFID scanner so you need to install the driver for this on your computer, there is an installer for windows in this directory: java_application\Check_in_symposium\Omnium\hid_omnikey_ccid_driver_v2.0.0.4 .