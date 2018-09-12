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

I'm going to put a layout object so that I can make two drop-down boxes side-by-side. By adding the **LinearLayout (horizontal)** above my **btn_Search** item, I can create items side-by-side without worrying about positioning.

![Screenshot of the element list](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp4a.png?raw=true)

However, by default this layout item wants to take up more vertical space than I want. Under its properties, I'm changing the **layout_height** from **match_parent** to **wrap_content**. Then, it will expand as I add items to it.

![Properties pane](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp4b.png?raw=true)

In Android Studio, a dropdown box is called a **Spinner**. It is located under the **Containers** part of the element toolbox. I've added two (one for "from language", one for "to language") I've also updated their IDs to reflect their use. We can add the list of languages *programmatically*, in the Java code.

![Spinners](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp4c.png?raw=true)

### Java Code

You can tell from the **TranslateActivity** code that the **Yandex** API is being used for translations. Any API will usually have lots of documentation with it. You can view the Yandex translation API documentation here: https://tech.yandex.com/translate/doc/dg/concepts/About-docpage/

For this feature, we want to get a list of supported features. That documentation is here: https://tech.yandex.com/translate/doc/dg/reference/getLangs-docpage/

You can also test out this URL to see the results that come back for the getLangs command:
https://translate.yandex.net/api/v1.5/tr.json/getLangs?key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e.c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=null&lang=en-es&[format=plain]&[options=1]&[callback=set]

The output data looks like this:

```
{"dirs":["az-ru","be-bg","be-cs","be-de","be-en","be-es","be-fr", ...,"uk-tr"]}
```

## Task 3: Logout feature

### User Interface

Back in the **content_translate.xml** layout, add a **Button** to the page. Change its **text** property to "Log Out" and update its ID to something relating to its function. Adjust its styling as you'd like.

You can move the button to the center of the form by changing its **layout_gravity** to **center_horizontal**. You can inspect the Convert button to copy its style properties.

### Java Code
