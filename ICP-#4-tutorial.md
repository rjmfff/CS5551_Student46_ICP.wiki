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

-----

## Task 2: Logout feature

### User Interface

Back in the **content_translate.xml** layout, add a **Button** to the page. Change its **text** property to "Log Out" and update its ID to something relating to its function. Adjust its styling as you'd like.

You can move the button to the center of the form by changing its **layout_gravity** to **center_horizontal**. You can inspect the Convert button to copy its style properties.

### Java Code

We need to create a new function for the Logout button to call. In the **TranslateActivity.java**, create a new function:

```java
public void logout(View v) {
    
}
```

We have to pass ```View v``` for any function being called by a button.

To go to the previous screen, we can reference the **LoginActivity.java** file to see how it brings us to the Translate screen:

```java
// The code to go FROM Login TO Translator
Intent redirect = new Intent(LoginActivity.this, TranslateActivity.class);
startActivity(redirect);
```

So all we have to change is going from TranslateActivity to LoginActivity.

But don't forget - we have to update the UI again to link the button to this function!

Go back to **content_translate.xml** and click on your Logout button. In the properties, change the 
**onClick** property to our new function.

![Properties pane](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp4e.png?raw=true)

-----

## Task 3: Add language options

### User Interface

Open up the **content_translate.xml** layout file. You can add UI elements to allow the user to select a "from" and "to" language option. Left of the UI preview window is the element list, sorted by feature (Common, Text, Buttons, ...)

I'm going to put a layout object so that I can make two drop-down boxes side-by-side. By adding the **LinearLayout (horizontal)** above my **btn_Search** item, I can create items side-by-side without worrying about positioning.

![Screenshot of the element list](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp4a.png?raw=true)

However, by default this layout item wants to take up more vertical space than I want. Under its properties, I'm changing the **layout_height** from **match_parent** to **wrap_content**. Then, it will expand as I add items to it.

![Properties pane](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp4b.png?raw=true)

In Android Studio, a dropdown box is called a **Spinner**. It is located under the **Containers** part of the element toolbox. I've added two (one for "from language", one for "to language") I've also updated their IDs to reflect their use. We can add the list of languages *programmatically*, in the Java code.

![Spinners](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp4c.png?raw=true)

### Java Code

**Documentation**:

* [Yandex API Documentation](https://tech.yandex.com/translate/doc/dg/concepts/About-docpage/)
* [Yandex getLangs Documentation](https://tech.yandex.com/translate/doc/dg/reference/getLangs-docpage/)
* [JSONObject Documentation](https://docs.oracle.com/middleware/maf240/mobile/api-ref/oracle/adfmf/json/JSONObject.html)

**Instructions**:

You can tell from the **TranslateActivity** code that the **Yandex** API is being used for translations. Any API will usually have lots of documentation with it.

For this feature, we want to get a list of supported features.

You can also test out this URL to see the results that come back for the getLangs command:
https://translate.yandex.net/api/v1.5/tr.json/getLangs?key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e.c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&ui=en

The output data looks like this:

```
{"dirs":["az-ru","be-bg","be-cs","be-de","be-en","be-es","be-fr", ...,"uk-tr"], "langs": {"af" : "Afrikaans"}, ...}
```
In JSON, the curly braces ```{ }``` signify an Object (or a map, key-value pairs), and the square brackets ```[ ]``` signify an array.

Now, the default tutorial code may look intimidating:

```java
        try {
            Request request = new Request.Builder()
                    .url(getURL)
                    .build();
            client.newCall(request).enqueue(new Callback() {
                @Override
                public void onFailure(Call call, IOException e) {
                    System.out.println(e.getMessage());
                }
                @Override
                public void onResponse(Call call, Response response) throws IOException {
                    final JSONObject jsonResult;
                    final String result = response.body().string();
                    try {
                        jsonResult = new JSONObject(result);
                        JSONArray convertedTextArray = jsonResult.getJSONArray("text");
                        final String convertedText = convertedTextArray.get(0).toString();
                        Log.d("okHttp", jsonResult.toString());
                        runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                                outputTextView.setText(convertedText);
                            }
                        });
                    } catch (JSONException e) {
                        e.printStackTrace();
                    }
                }
            });
        } catch (Exception ex) {
            outputTextView.setText(ex.getMessage());
        }
```

It might be a little less intimidating if you're familiar with JQuery - the anonymous functions (functions as parameters) look a bit odd, right? I'll try to explain what's going on.

First, though, we need to add some items.

#### Class member variables

Within the ```TranslateActivity``` class, but outside of all the functions, there are member variables. Currently, there are a few variables to store references to the UI elements:

```java
String sourceText;
TextView outputTextView;
```

These variables will be linked up to a UI element later, so that we can modify these items' values and properties from the Java code.

We need some ```Spinner``` variables, if you created Spinners in the UI.

```java
Spinner fromSpinner;
Spinner toSpinner;
```

#### Linking the variables to UI elements

Next, the ```onCreate``` function is called automatically when this Activity is created. You will see some elements already being linked to their UI counterparts:

```java
outputTextView = (TextView) findViewById(R.id.txt_Result);
```

So you will do the same with your spinners:

```java
fromSpinner = (Spinner) findViewById(R.id.spin_from);
toSpinner = (Spinner) findViewById(R.id.spin_to);
```

#### Creating a function to load supported languages

In the tutorial, there's a ```translateText``` function to handle the button click when the user clicks "Convert". We will make a function to load in the language options, which will be called from ```onCreate```. Why? Because we want it to be loaded immediately once the Activity is loaded.

You can create a simple function like this:

```java
public void populateSupportedLanguages() {
}
```

And make sure you call it in the ```onCreate``` function:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_translate);

    // Create variables to store references to the UI elements, so we can modify them in the Java code.
    Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
    outputTextView = (TextView) findViewById(R.id.txt_Result);
    fromSpinner = (Spinner) findViewById(R.id.spin_from);
    toSpinner = (Spinner) findViewById(R.id.spin_to);
    debugText = (TextView) findViewById(R.id.debugText);

    setSupportActionBar(toolbar);

    populateSupportedLanguages();
}
```

#### Calling the API

First, we will need to build a ```String``` to store the API call, which is a URL. There is already a URL being built for the translate function:

```java
String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?key="
                + YANDEX_API_KEY +
                "&text=" + sourceText +"&" +
                "lang=en-es&[format=plain]&[options=1]&[callback=set]";//The API service URL
```

(Note: I replaced the key hard-coded in the URL with a variable. ```String YANDEX_API_KEY = "trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e.c0b0a88bea31ba51f72504cc0cc42cf891ed90d2";```)

Ours will be similar, but using the ```getLangs``` command.

```java
String getURL = "https://translate.yandex.net/api/v1.5/tr.json/getLangs?key="
        + YANDEX_API_KEY +
        "&ui=en";//The API service URL
```

And then we go through the ugly bunch of code. Here's the skeleton that you can use:

```java
OkHttpClient client = new OkHttpClient();
try { // attempt to do the following. Catch the error (below) if there's an exception (error).

    // Send a request to the API URL
    Request request = new Request.Builder()
            .url(getURL)
            .build();

    // Create a callback for the request. When the request returns, run onResponse if it's a success.
    client.newCall(request).enqueue(new Callback() {

        // This handles a failed API request
        @Override
        public void onFailure(Call call, IOException e) {
            System.out.println(e.getMessage());
        }

        // This handles a successful API request
        @Override
        public void onResponse(Call call, Response response) throws IOException {
            // Try the following...
            // ** CREATE VARIABLES FOR BELOW HERE **

            try {
            // ** ADD RETRIEVAL CODE HERE **                       

                // Execute this once the UI thread is ready to update.
                runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        // ** ADD UI UPDATE CODE HERE **
                    }
                }); // callback

            } catch (JSONException e) {
                e.printStackTrace();
            }
        }
    }); // callback
} // external try
catch (Exception ex) {
    outputTextView.setText(ex.getMessage());
}
```
Here's what needs to happen:

1. The ```onResponse``` function gives us the result of the API call in the ```response``` variable.
2. We need to create a ```JSONObject``` to store the result (converted from a String to a JSONObject)
3. We need to access the "langs" object that is *within* the result (an Object in an Object).
4. We need to store all the languages in an Array List
5. Once the UI is ready to update, we need to update the Spinners to use the language Array List.

#### Variables for the response

My variables (under the ```// ** CREATE VARIABLES FOR BELOW HERE **``` part) are:

```java
final String result = response.body().string();
final JSONObject jsonResult;
final JSONObject langMap;
final Iterator<String> keys;
```

* The ```result``` string stores the plaintext JSON result from the API call.
* The ```jsonResult``` will store *all* the results. 
* The ```langMap``` will only store the *langs* portion of the object. 
* The ```keys``` Iterator will store all the keys from the ```langMap```.

#### Retrieving and cleaning up the data

Within the section labeled ```// ** ADD RETRIEVAL CODE HERE **```:

* Convert ```result``` to a JSONObject and store it: ```jsonResult = new JSONObject(result);```
* Pull the "langs" object from the ```jsonResult```: ```langMap = jsonResult.optJSONObject("langs");```
* Pull the keys from the ```langMap``` object: ```keys = langMap.keys();```

Next, to convert the Iterator data (```keys```) into an ArrayList, I did the following:

```java
// Create a list of strings to store all the language names.
List<String> languageList = new ArrayList<>();
while ( keys.hasNext() )
{
    languageList.add(langMap.getString(keys.next()));
}
```

* Loop while there are more keys to look at...
  * Get the next langMap item with this key, and store it in languageList.

It might help to learn about Maps / Dictionaries / Associative Arrays if you're unfamiliar with key-value pairs.

#### Creating an adapter for the data

Next, we have to create an adapter to link the ArrayList to the Spinners. The adapter can be made like this:

```java
final ArrayAdapter<String> languageAdapter = new ArrayAdapter<String>(TranslateActivity.this, android.R.layout.simple_spinner_item, languageList);
```

#### Updating the UI

Under the ```run()``` function, labeled with ```// ** ADD UI UPDATE CODE HERE **```:

Now we just have to bind the Spinners to the adapter. The, er, *easy* part.

```java
fromSpinner.setAdapter(languageAdapter);
toSpinner.setAdapter(languageAdapter);
```

OK... So that was pulling the list of languages and adding it to the UI... now we also have to update the Convert functionality to work with these new languages.

#### Updating the translateText function

This is going to require updating the API URL in the ```translateText``` function, but we also need a way to convert "English" to "en", and the rest of the language codes.

As a class member, I'm adding a new variable: ```Map<String, String> langToCode;```

In the ```onCreate``` function, I'm initializing it: ```langToCode = new HashMap<String, String>();```

In ```populateSupportedLanguages()```, I'm adding values to it while pulling the language data for our Spinners:

```java
while ( keys.hasNext() )
{
    String key = keys.next();
    String value = langMap.getString(key);
    languageList.add(value);
    langToCode.put(value, key);
}
```

Now, back to the ```translateText``` function. Notice in the URL, "en-es" is hard-coded:

```java
String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?key="
        + YANDEX_API_KEY +
        "&text=" + sourceText +"&" +
        "lang=en-es&[format=plain]&[options=1]&[callback=set]";//The API service URL
```

All you have to do is update "en" with the ```fromSpanner``` value, mapped back to a language code.

```java
String fromLanguage = fromSpinner.getSelectedItem().toString();
String fromCode = langToCode.get(fromLanguage);
```

(same for "to language")

And update the URL:

```java
String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?key="
        + YANDEX_API_KEY +
        "&text=" + sourceText +"&" +
        "lang=" + fromCode + "-" + toCode + "&[format=plain]&[options=1]&[callback=set]";//The API service URL
```

Phew. Done.

![Properties pane](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp4d.png?raw=true)