# Class structure
<img src="https://github.com/SoftwareForSchools/StudentCheck/blob/master/Images/Classdiagram.jpeg?raw=true?raw=true" width="100%" alt="Check repo for classdiagram">
Above you can see all the classes in the android application. To give it a closer look, right click on the image and press open image in new tab. We will explain the most important classes to give you an understanding of how the application works.

## MainActivity 
This is where most of the action in the application happens. This is the classes that is first activated when the application is opened. This contains many things: 
* The interface contents for the homescreen, the scanscreen (See variables). 
* The logic for the NFC reader (See the method private void getNFCReader())
* The logic for the slidebar (See the method public boolean onNavigationItemSelected()). 

It does a lot, however it does nothing with the database. That is handled by the following classes.

## Database connection and database helper
The database connection is a Singleton, which means it can only be instantiated once. The database information (e.g. password, username and databasename) are also safed in this class. 
The database helper is where all queries are executed, and thus requires the databaseconnection to function. 
For each query, a connection should be requested by calling the getConnection() function in the DatabaseConnection class.
After executing the query it is good practice to close the connection.

For the time being the database connection is not secure as it travels over regular TCP, rather than the encrypted version named SSL (so is vulnerable for packet sniffing). This is due to the fact that the Oege server does not support SSL connections, but may decide to do so in the near future.

## Fragments
Fragments in android does some kind of interaction with the user. In our case is it used to display different screens. We used two kinds of fragments, the dialogfragment and a fragment. A dialogfragment is a popup screen in android that can be used to get or send information from and to the user. A fragment is an entire screen. In our case the user can switch between fragments with the slidebar. For more information about what certain fragments do see [Interfaces explained](./Interfaces-explained).

We created three dialogfragments:
* CheckInStudentNumberDialogFragment, this lets students enter their studentnumber to log in.
* AddStudentDatabaseDialogFragment, this adds a new user to the database when an unkown card is scanned.
* ConnectToDatabaseDialogFragment, this takes database information and creates a database connection from it.

We created two fragments:
* DatabaseViewFragment, not yet implemented.
* CheckedInFragment, not yet implemented.



