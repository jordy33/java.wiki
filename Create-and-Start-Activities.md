Create and Start Activities

An activity represents a single screen in your app with which your user can perform a single, focussed task such as dial the phone, take a photo, send an email, or view a map. Activities are usually presented to the user as full-screen windows.

An app usually consists of multiple activities that are loosely bound to each other. Typically, one activity in an application is specified as the "main" activity, which is presented to the user when the app is launched. Each activity can then start other activities in order to perform different actions.
Each time a new activity starts, the previous activity is stopped, but the system preserves the activity in a stack (the "back stack"). When a new activity starts, that new activity is pushed onto the back stack and takes user focus. The back stack abides to the basic "last in, first out" stack mechanism, so, when the user is done with the current activity and presses the Back button, that current activity is popped from the stack (and destroyed) and the previous activity resumes.
Android activities are started or activated with an intent. Intents are asynchronous messages that you can can use in your activity to request an action from another activity (or other app component). You use intents to start one activity from another and to pass data between activities.

![](https://github.com/jordy33/java/blob/master/basic/04.png?raw=true)

2.4 Add an intent to the main activity
In this task you'll add an explicit intent to the main activity. This intent is used to activate the second activity when the Send button is clicked.
Open the Java file for MainActivity (java/com.example.android.twoactivities/MainActivity).
Create a new intent in the launchSecondActivity() method.
The Intent constructor takes two arguments for an explicit intent: an application Context and the specific component that will receive that intent. Here you should use this as the context, and SecondActivity.class as the specific class.
```
Intent intent = new Intent(this, SecondActivity.class);
```
Place the cursor on Intent and press Alt-Enter (Option-Enter on the Mac) to add an import for the Intent class.
Call the startActivity() method with the new intent as the argument.
```
startActivity(intent);
```