## APIs

Many web services have APIs for other programmers to create external tools to interface with them. In this tutorial, we are going to be using some APIs (similar to Tutorial 2), but instead of using the teacher's API key, we need to generate our own.

* Nutritionix https://developer.nutritionix.com/
* IBM Watson https://www.ibm.com/watson/developer/

### Nutritionix API

* Create account
  * Go to **Sign up**
  * Enter username / email / password. Company Name could possibly just be "personal" or "for class".
  * Afterward check your email to confirm the account. 
  * Login.
* Get API Key
  * Once you're logged in, there is a link to **signup for your API key**. Click this link.
  * Then, click **View API Keys**. There will be an Application ID and an Application Key you will need in your program - save them for later. (Don't submit these to GitHub - more on this later.)

### IBM Watson Text-to-Speech API

* Create account
  * Click **Get started free**
  * Enter signup info.
  * Check email to confirm your account.
  * Login.
  * Accept terms.
* Get API Key
  * Click on **Browse Services**
  * Click on **Text to Speech Details**
  * Select the "Lite" plan (Free), and click **Create**.
  * The next page will have your URL, Username, and Password. Save these somewhere for later. (Also don't submit these into your GitHub).

-----

## Webpage files

In your project folder, you will at least need a **html** file for the base webpage. Your Angular script can go in here as well, or you can create a separate javascript file for it.

However, what you *should* do is also have a javascript file to store your API keys in - and then tell Git to ignore these files.

So, create a **.js** file like "api.js", and inside this file, create variables for your API information:

```js
nutritionix_appid = "API";
nutritionix_appkey = "API";

watson_url = "https://stream.watsonplatform.net/text-to-speech/api"
watson_username = "API"
watson_password = "API"
```

Next, you will update the git ignore file to ignore this, so you don't commit sensitive information to your repository.

Open up Git Bash in your project folder, and type:

```
notepad .gitignore
```

(If you're in Windows)

A text file will open up. Add the following to the file, then save and quit:

```
api.js
```

Now, it won't be committed to your repository. This is a good practice for API keys, or any where you may have a password saved to use in code.

Include this api file in your main html file like this:

```html
<script src="api.js"></script>
```

Then you can use those variables in your program.

-----

## Webpage creation

The features of this webpage will be:

* When you search for a recipe, it will read the recipe name out loud using Watson Test-to-Speech.
* A recipe will be searched for via the Nutritionix website. Once found, it will display the calories of the recipe, and the serving weight (in grams).

### Starter code

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title> ICP3 </title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
    <link href="https://fonts.googleapis.com/css?family=Montserrat" rel="stylesheet">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js">
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script></script>

    <!-- CSS START -->
    <style>
        body {
            background: white;  /* Set background color */
            color: black;       /* Set text color */
            font-family: sans-serif; /* Set font */
        }
    </style>
    <!-- CSS END -->

</head>
<body>

<div ng-app="RecipeApp" ng-init="initialize()" ng-controller="recipeController"> <!-- start angular app -->

<div class="container">
    <div class="row">
        <div class="col-md-12">
            <!-- Webpage START -->
            <h1>Webpage name</h1>


            <!-- Webpage END -->
        </div>
    </div>
</div>

</div> <!-- end angular app -->


<!-- Javascript START -->
<script>

</script>
<!-- Javascript END -->

</body>
</html>
```

-----

### Front-end Design

First, we should set up the basic webpage. The user will need a textbox to enter a recipe name in, and a button to click once they're ready to search. Remember that these will be **input** tags.

**Textbox:**

```html
<input type="text" class="form-control" value="" placeholder="Recipe name">
```

**Button:**

```html
<input type="button" class="btn btn-success" value="Search!">
```

You will also need a place where you will display the **calories** and **serving weight** as well. These can also be textboxes, or just paragraph tags, or anything else.

#### Angular tags in the HTML

##### Recipe textbox

We will need Angular to interface with the HTML, so our fields need some Angular tags.
For your textbox, add a ```ng-model``` attribute, and give it a "variable name" to identify it by. E.g., ```ng-model="recipeName"```.

##### Get Recipe button

For the button, we need it to call a function once clicked. Add a ```ng-click``` attribute, and give it a function name. E.g., ```ng-click="getRecipe()"```

##### Calories and weight labels

For these labels, use the ```ng-bind``` attribute to bind it to a new variable name (you will generate this in the JavaScript later after the API call). Example names could just be ```calories``` and ```weight```. E.g., ```<p ng-bind="calories"></p>```

-----

### AngularJS

#### Initialization

Angular apps will begin with the following code, within script tags. 

```js
    var app = angular.module( "RecipeApp", [] );
    app.controller( "recipeController", function( $scope, $http ) {
        $scope.initialize = function() {
            // Initialize data here
    }
} );
```

We will need to create variables for ```calories``` and ```weight```, which will be *bound* to the labels in the HTML. Additionally, we will need to make a ```getRecipe()``` function to be called once the Get Recipe button is clicked.

Within the ```initialize``` function, you can set ```calories``` and ```weight``` to default values.

```js
$scope.initialize = function() {
    $scope.calories = 0;
    $scope.weight = 0;
}
```

And, you'll want to declare a function after the initialize function:

```js
$scope.getRecipe = function() {
}
```

#### Text-to-Speech - Watson

Within your getRecipe function, build your Watson URL like this:

```js
var wURL = watson_url + "/v1/synthesize?"
    + "username=" + watson_username
    + "&password=" + watson_password
    + "&text=" + text;
```

Next, we'll have to create a sound file in JavaScript and play the file given to us by this URL. To create a sound file, it will look like this:

```js
var mySound = new Audio( "SoundPath.mp3" );
mySound.play();
```

Here, instead of "SoundPath.mp3", you'll put in your API url. It will load the audio file from there and then play it for you.

#### Calories and Weight - Nutritionix

For Nutritionix, you will build the API URL like this:

```js
var nURL = "https://api.nutritionix.com/v1_1/"
    + "search/" + text + "?results=0:1&fields=*"
    + "&appId=" + nutritionix_appid
    + "&appKey=" + nutritionix_appkey;
```

This will give us information on the searched term, like...

* total_hits	46110
* max_score	12.113371
* hits	
  * 0	
    * _index	"f762ef22-e660-434f-9071-a10ea6691c27"
    * _type	"item"
    * _id	"5976643fa690431a53463b05"
    * _score	12.113371
    * fields	
      * old_api_id	null
      * item_id	"5976643fa690431a53463b05"
      * item_name	"Cheese, cheddar - 1 piece"
      * brand_id	"513fcc648110a4cafb90ca5e"
      * brand_name	"USDA"
      * item_description	null
      * updated_at	"2017-07-24T21:18:55.000Z"

and so on. In particular, we want the fields ```nf_calories``` and ```nf_serving_weight_grams```.

Next, we can use AngularJS to call this url via AJAX. The documentation for this function is here: https://docs.angularjs.org/api/ng/service/$http

```js
$http( { method: "GET", url: nURL } ).then( function successCallback( response ) {
    console.log( response );
} );
```

Then, you can assign the response values to your scope variables...

```js
$scope.food = response["data"]["hits"][0]["fields"]["item_name"];
```

(But set your Calories and Weight)