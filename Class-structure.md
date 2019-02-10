# Class structure
<img src="https://github.com/obin1000/StudentCheck/blob/master/Images/Classdiagram.jpeg?raw=true" width="100%">

Above you can see all the classes in the android application. To give it a closer look, right click on the image and press open image in new tab. We will explain the most important classes to give you an understanding of how the application works.

## MainActivity 
This is where most of the action in the application happens. This is the classes that is first activated when the application is opened. This contains many things: 
* The interface contents for the homescreen, the scanscreen (See variables). 
* The logic for the NFC reader (See the method private void getNFCReader())
* The logic for the slidebar (See the method public boolean onNavigationItemSelected()). 

It does a lot, however it does nothing with the database. That is handled by the following classes.

## Database connection and helper
TODO: Add info

## Dialog fragments
TODO: Add info



