## Starter code

You will use the code provided to us in the tutorial, and modify the existing program for this ICP.

## Quick super-basics

* The user interface files are located under the **res/layout** directory. These are XML files that will open in the UI editor in Android Studio.
  * activity_login.xml
  * activity_translate.xml
  * content_login.xml
  * content_translate.xml
  * samplelayout.xml
* Program logic is under the **java/tutorial.cs5551.com.translateapp** directory.
  * LoginActivity
  * TranslateActivity

## Task 1: Change the username & password

First, we need to find what gets called when the **Sign In** button gets clicked. Open the **content_login.xml** file, and click on the Sign In button. Its properties will be displayed on the right-hand side. In these properties, **onClick** shows us what function is called when this button is clicked.

This button calls the ```checkCredentials``` function within the **LoginActivity.java** file. You can update the Username and Password here.

## Task 2: Add language options

### User Interface

Open up the **content_translate.xml** layout file. You can add UI elements to allow the user to select a "from" and "to" language option. Left of the UI preview window is the element list, sorted by feature (Common, Text, Buttons, ...)

## Task 3: Logout feature
