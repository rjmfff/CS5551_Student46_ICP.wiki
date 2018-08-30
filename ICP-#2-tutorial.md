For those unfamiliar with HTML / JS...

## 1. Add a folder in your GitHub repository

1. You should have a GitHub repository for your ICP projects.
2. Clone your ICP repository to your hard drive.
3. Create a new folder for the ICP2 project.

## 2. Starter code

Here is some starter code for a webpage, including the Bootstrap library:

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
   
    <script>
        <!-- Javascript START -->

        <!-- Javascript END -->
    </script>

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

## 3. HTML Basics

First, you will need to create a form to get the **City** and **State** from the user. You will need two **textboxes** and a **button**, at least. You can also add some instruction text and headers to make your page look nicer.

These things should be added between ```<!-- Webpage START -->``` and ```<!-- Webpage END -->```

### Headers

Used to show header text in a page.

```html
<h1> HEADER ONE </h1>
<h2> HEADER TWO </h2>
<h3> HEADER THREE </h3>
<h4> HEADER FOUR </h4>
```

### Paragraphs

Write normal text inside paragraph tags.
c
<p>To start, type in city and state then click “weather”.</p>
```

### Textboxes

The input tag is used for textboxes, and there’s a **type** “text” required as well. 

To have special functionality, you need to give this tag an **id** as well. This is used in the actual program functionality.

Make it prettier by using Bootstrap’s form-control **class**.

```html
<input type="text" id="FIELD_NAME" class="form-control">
```

### Buttons

The input tag is used here too, and there’s a **type** “button” required as well. 

To have special functionality, you need to give this tag an **id** as well. This is used in the actual program functionality.

Setting the **value** will set the buttons’ text.

Make it prettier by using Bootstrap’s btn **class**.

```html
<input type="button" id="FIELD_NAME" class="btn" value="Click me">
```

Use these to build a view for the user to interface with.

Example view:

![Webpage layout](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp2a.png?raw=true)

Next, we need to use JavaScript to add functionality.

## 4. JavaScript

The Bootstrap library and JQuery libraries are included in the starter file. JavaScript is kind of weird in how it works.

## Where to write JavaScript & starter code

JavaScript code should go within this area in the file:

```html
<script>
    <!-- Javascript START →

    <!-- Javascript END -->
</script>
```

We can define functions in here, and use JQuery to detect events - such as a button click.

First, we need to add code to start our JS scripts when the page is done loading.

```html
<script>
     // page is done loading, now start js
     $( document ).ready( function() {           
          // JS code goes here
     } );
</script>
```

### Defining functions

We can define a function, which we can call from anywhere in JS, like this:

```html
function FUNCTIONNAME( param1, param2 )
{
}
```

Parameters are inputs, and FUNCTIONNAME is the name you call when you need the code within it run. For example, you could have a “LookupWeather” function.

Unlike C++, no data type is required - only put the variable names here.


Let’s define a function that will handle the weather functionality.

```html
<script>
     $( document ).ready( function() {       

        function GetWeather( city, state ) {
        }
        
     } );
</script>
```

### Detecting a button click

You can write JavaScript to detect a button click and call an appropriate function. Let’s say you have a button with the id “Search”, then your JavaScript will look like:

#### JavaScript:

```html
<script>
     $( document ).ready( function() {       

        function GetWeather( city, state ) {  // weather function
            alert( "Look for " + city + ", " + state );
        }

        $( "#search" ).click( function() {   // detect button click       
            // pass in "Olathe" and "KS" as the test data.   
            GetWeather( "Olathe", "KS" );
        } );
        
     } );
</script>
```

#### HTML:

```html
<input type="button" id="search" value="Search" class="btn">
```

### Getting values from the webpage

The user entered a city and state on the webpage, and to get it from the webpage and into JS, we should use JQuery code. Within your function, you can get the city and state like this:

#### JavaScript:

```html
<script>
     $( document ).ready( function() {       

        function GetWeather( city, state ) { // weather function
            alert( "Look for " + city + ", " + state );
        }

        $( "#search" ).click( function() {
            // Get textbox city and state
            var city = $( "#city-textbox" ).val();
            var state = $( "#state-textbox" ).val();
            
            // Pass that data into the GetWeather function
            GetWeather( city, state );
        } );
        
     } );
</script>
```

#### HTML:

```html
<p>City: <input type="text" id="city-textbox"></p>
<p>State: <input type="text" id="state-textbox"></p>
```

If your HTML has text boxes with ids “city-textbox” and “state-textbox”, you can access it in the JavaScript as “#city-textbox” and “#state-textbox”. Then, using the .val() function gets the text from those textboxes, and stores it in the city and state variables.

### The wunderground API URL

We will be working with the wunderground API. Using this URL, we can access data about any city / state:

```http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/state%20code/cityname.json```

For example, for Olathe, KS:

```http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/KS/olathe.json```

If you open this in Firefox, you will see all the data it gives back.

```{
  "response": {
  "version":"0.1",
  "termsofService":"http://www.wunderground.com/weather/api/d/terms.html",
  "features": {
  "hourly": 1
  }
	}
		,
	"hourly_forecast": [
		{
		"FCTTIME": {
		"hour": "19","hour_padded": "19","min": "00","min_unpadded": "0","sec": "0","year": "2018","mon": "8","mon_padded": "08","mon_abbrev": "Aug","mday": "30","mday_padded": "30","yday": "241","isdst": "1","epoch": "1535673600","pretty": "7:00 PM CDT on August 30, 2018","civil": "7:00 PM","month_name": "August","month_name_abbrev": "Aug","weekday_name": "Thursday","weekday_name_night": "Thursday Night","weekday_name_abbrev": "Thu","weekday_name_unlang": "Thursday","weekday_name_night_unlang": "Thursday Night","ampm": "PM","tz": "","age": "","UTCDATE": ""
		},
		"temp": {"english": "74.8", "metric": "24"},
		"dewpoint": {"english": "66.4", "metric": "19"},
		"condition": "Clear",
		"icon": "clear",
		"icon_url":"http://icons.wxug.com/i/c/k/clear.gif",
		"fctcode": "1",
		"sky": "11",
		"wspd": {"english": "10", "metric": "16"},
		"wdir": {"dir": "SSE", "degrees": "151"},
		"wx": "Sunny",
		"uvi": "0",
		"humidity": "75",
		"windchill": {"english": "-9999", "metric": "-9999"},
		"heatindex": {"english": "-9999", "metric": "-9999"},
		"feelslike": {"english": "74.8", "metric": "24"},
		"qpf": {"english": "0.0", "metric": "0"},
		"snow": {"english": "0.0", "metric": "0"},
		"pop": "0",
		"mslp": {"english": "29.91", "metric": "1013"}
		}
		,

[...]
```

We are going to use this URL to pull data in our JavaScript.

### Using the wunderground API in JS

JQuery gives us a function to be able to pull information from these external API URLs. It looks like this:

```js
var apiString =
    "http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/"
    + state
    + "/" + city
    + ".json";

$.getJSON( apiString, function( data ) {
    // the data variable stores the information about the weather\
} );
```

We will be able to access the weather information via the data variable. Notice the text that was given in Firefox:

Example ways to access the data:

Get the hour for the first time (Time 0):
```js
data["hourly_forecast"][0]["FCTTIME"]["hour"]
```

Get the temperature:
```js
data["hourly_forecast"][0]["temp"]["english"]
```

Get the condition:
```js
data["hourly_forecast"][0]["condition"]
```

You can store these in variables:

```js
var hour = data["hourly_forecast"][0]["FCTTIME"]["hour"];
var tempF = data["hourly_forecast"][0]["temp"]["english"];
var tempCondition = data["hourly_forecast"][0]["condition"];
```

Notice that we’re accessing item 0. Data has an array of weather information for different hours. You can use 0, 1, 2, 3, 4, etc... 

### Displaying information to user on webpage

Finally, you can show these variable values on the webpage via JQuery.

#### JavaScript: 

```js
$( "#weather-list" ).append( "<li>"
    + "HOUR: " + hour + ", "
    + "TEMP: " + tempF + ", "
    + "CONDITION: " + tempCondition
    + "</li>" );
```

#### HTML:

```html
<ul id="weather-list">
</ul>
```

## JavaScript: All together

A lot of the JS code goes in very specific places. The total thing will look like this:

```html
<script>
     $( document ).ready( function() {   // when document finishes loading...     

        function GetWeather( city, state ) { // weather function
            var apiString =
                "http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/"
                + state
                + "/" + city
                + ".json";

            $.getJSON( apiString, function( data ) {
                // the data variable stores the information about the weather
                var hour = data["hourly_forecast"][0]["FCTTIME"]["hour"];
                var tempF = data["hourly_forecast"][0]["temp"]["english"];
                var tempCondition = data["hourly_forecast"][0]["condition"];

                // show information on webpage
                $( "#weather-list" ).append( "<li>"
                    + "HOUR: " + hour + ", "
                    + "TEMP: " + tempF + ", "
                    + "CONDITION: " + tempCondition
                    + "</li>" );
            } ); // end of $.getJSON( apiString, function( data ) {
        } // end of function GetWeather( city, state ) {

        $( "#search" ).click( function() {
            // Get textbox city and state
            var city = $( "#city-textbox" ).val();
            var state = $( "#state-textbox" ).val();
            
            // Pass that data into the GetWeather function
            GetWeather( city, state );
        } ); // end of $( "#search" ).click( function() {
        
     } ); // end of $( document ).ready( function() {
</script>
```
## HTML: All together

Your webpage will end uplooking like this:

```html
<!-- Webpage START -->

<p>Weather:</p>
<ul id="weather-list">
</ul>

<p>City: <input type="text" id="city-textbox"></p>
<p>State: <input type="text" id="state-textbox"></p>

<input type="button" id="search" value="Search" class="btn">

<!-- Webpage END -->
```