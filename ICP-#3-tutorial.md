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

## Webpage creation

The features of this webpage will be:

* When you search for a recipe, it will read the recipe name out loud using Watson Test-to-Speech.
* A recipe will be searched for via the Nutritionix website. Once found, it will display the calories of the recipe, and the serving weight (in grams).

### Starter code

We can use the starter code from last time as well:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title> ICP2 </title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
    <link href="https://fonts.googleapis.com/css?family=Montserrat" rel="stylesheet">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
   
    <!-- Javascript START -->
    <script>

    </script>
    <!-- Javascript END -->

</head>
<body>

<div class="container">
    <div class="row">
        <div class="col-md-12">
            <!-- Webpage START -->


            <!-- Webpage END -->
        </div>
    </div>
</div>


</body>
</html>
```

### Read the recipe name

#### Front-end

When the user clicks the "Search Recipe" button on the webpage, a box will pop up. They will enter 