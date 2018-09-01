![](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp2b.png?raw=true)

Note: The specification **did not mention AngularJS**, so for this version I did it with just JQuery and Bootstrap, *as mentioned in the spec.*

## Team

* [Rachel Singh](https://github.com/rjmfff)
* [Poonam Kankariya](https://github.com/pkankariya/CS5551_Student23_ICP/wiki)

## Objective

To allow the user to enter a **city** and a **state** and load their weather details for the following 5 hours, without reloading the webpage. The webpage should work well and look nice both on desktop and mobile, which is achieved using Bootstrap.

## Approach

A simple form is presented to the user, with city and state side-by-side on a PC interface, and on their own rows on a mobile interface:

```html
<div class="container">
    <h3 class="margin">Weather Puller</h3>
    
    <p>Rachel Singh</p>
    <form method="post">
        <div class="row">
            <div class="col-md-6 col-xs-12">
                <p>City</p>
                <p>
                    <input type="text" placeholder="Kansas City" id="city" class="form-control">
                </p>
            </div>
            <div class="col-md-6 col-xs-12">
                <p>State</p>
                <p>
                    <input type="text" placeholder="MO" id="state" class="form-control">
                </p>
            </div>
            <div class="col-md-12 col-xs-12">
                <p><a class="btn btn-lg btn-success pull-right btn-block" href="#" role="button" id="weatherButton">Retrieve Weather</a></p>
            </div>
        </div> <!-- row -->
    </form>
</div>
```

And there is a placeholder table waiting for the data:

```html
<div class="container" id="current-weather">
    <div class="row">
        <h2>Current Weather</h2>
        <p id="which-city"></p>
        <br>

        <table class="table" id="weather-table">
            <tr>
                <th>Time</th>
                <th>Condition</th>
                <th>Temperature</th>
                <th>Feels like</th>
            </tr>
        </table>
    </div>
</div>
```

In the JavaScript file, JQuery will detect a button click:

```js
$( "#weatherButton" ).click( function() {
    FindWeather( $("#city").val(), $("#state").val() );
} );
```

The FindWeather function will clear out the table, if a search has been done before:

```js
$( ".weather-entry" ).remove();
```

The API string is built, based on the URL given:

```js
var apiString = apiStringBase + state + "/" + city + ".json";
```

And then JQuery's getJSON call is used to retrieve the data. From there, the information is appended to the table in the HTML.

```js
$.getJSON( apiString, function( data ) {
    console.log( data );
    console.log( data["hourly_forecast"] );

    for ( var h = 0; h < 5; h++ )
    {
        tableStr = "<tr class='weather-entry'>"
            + "<td>" + data["hourly_forecast"][h]["FCTTIME"]["hour"] + ":" + data["hourly_forecast"][h]["FCTTIME"]["min"] + "</td>" // time
            + "<td>" + data["hourly_forecast"][h]["condition"] + "</td>" // condition
            + "<td>" + data["hourly_forecast"][h]["temp"]["english"] + " &#176;F / " + data["hourly_forecast"][h]["temp"]["metric"] + " &#176;C</td>" // temperature
            + "<td>" + data["hourly_forecast"][h]["feelslike"]["english"] + " &#176;F / " + data["hourly_forecast"][h]["temp"]["metric"] + " &#176;C</td>" // feels like
            + "</tr>";
        $( "#weather-table" ).append( tableStr );
    }
} );
```

## Input

The user inputs a city and state, and clicks the "Retrieve Weather" button. The page also loads the weather for Olathe, KS by default.

## Tutorial

To help my teammate, who has had little experience with HTML and no experience with CSS or JavaScript, I also wrote this tutorial for her: https://github.com/rjmfff/CS5551_Student46_ICP/wiki/ICP-%232-tutorial