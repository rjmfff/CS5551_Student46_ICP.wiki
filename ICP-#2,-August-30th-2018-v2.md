![](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp2b.png?raw=true)

## Team

* [Rachel Singh](https://github.com/rjmfff)
* [Poonam Kankariya](https://github.com/pkankariya/CS5551_Student23_ICP/wiki)

## Objective

To allow the user to enter a **city** and a **state** and load their weather details for the following 5 hours, without reloading the webpage. The webpage should work well and look nice both on desktop and mobile, which is achieved using Bootstrap.

## Approach

### Webpage (HTML/CSS)

The full webpage HTML is as follows:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <!-- Theme Made By www.w3schools.com - No Copyright -->
    <title> Rachel Singh's ICP2 - Weather Puller </title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
    <link href="https://fonts.googleapis.com/css?family=Montserrat" rel="stylesheet">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
    <script src="icp2.js"></script>
</head>
<body>

    <div ng-app="WeatherApp" ng-init="initialize()" ng-controller="WeatherController">
        <!-- Navbar -->
        <nav class="navbar navbar-default">
            <div class="container">
                <div class="navbar-header">
                    <a class="navbar-brand" href="#">ICP2, CS 5551</a>
                </div>
            </div>
        </nav>

        <div class="container" id="current-weather">
            <div class="row">
                <h2>Current Weather</h2>
                <p id="which-city">{{city + ", " + state}}</p>
                <br>

                <table class="table" id="weather-table">
                    <tr>
                        <th>Time</th>
                        <th>Condition</th>
                        <th>Temperature</th>
                        <th>Feels like</th>
                    </tr>
                    <tr ng-repeat="x in weather">
                        <td>{{x.time}}</td>
                        <td>{{x.condition}}</td>
                        <td>{{x.temperature}}</td>
                        <td>{{x.feelslike}}</td>
                    </tr>
                </table>
            </div>
        </div>

        <hr>

        <div class="container">
            <h3 class="margin">Weather Puller</h3>
            
            <p>Rachel Singh</p>
            <form method="post">
                <div class="row">
                    <div class="col-md-5 col-xs-12">
                        <p>City</p>
                        <p>
                            <input type="text" placeholder="{{city}}" id="city" class="form-control" ng-model="city">
                        </p>
                    </div>
                    <div class="col-md-5 col-xs-12">
                        <p>State</p>
                        <p>
                            <input type="text" placeholder="{{state}}" id="state" class="form-control" ng-model="state">
                        </p>
                    </div>
                    <div class="col-md-2 col-xs-12">
                        <p>&nbsp;</p>
                        <button class="btn btn-success pull-right btn-block" role="button" ng-click="getWeather()">Retrieve Weather</button>
                    </div>
                </div> <!-- row -->
            </form>
        </div>
    </div> <!-- end of ng-app -->

</body>
</html>
```

#### Getting the city/state from the user

A simple form is presented to the user, with city and state side-by-side on a PC interface, and on their own rows on a mobile interface:

```html
        <div class="container">
            <h3 class="margin">Weather Puller</h3>
            
            <p>Rachel Singh</p>
            <form method="post">
                <div class="row">
                    <div class="col-md-5 col-xs-12">
                        <p>City</p>
                        <p>
                            <input type="text" placeholder="{{city}}" id="city" class="form-control" ng-model="city">
                        </p>
                    </div>
                    <div class="col-md-5 col-xs-12">
                        <p>State</p>
                        <p>
                            <input type="text" placeholder="{{state}}" id="state" class="form-control" ng-model="state">
                        </p>
                    </div>
                    <div class="col-md-2 col-xs-12">
                        <p>&nbsp;</p>
                        <button class="btn btn-success pull-right btn-block" role="button" ng-click="getWeather()">Retrieve Weather</button>
                    </div>
                </div> <!-- row -->
            </form>
        </div>
```

#### Output data table

And there is a placeholder table waiting for the data:

```html
        <div class="container" id="current-weather">
            <div class="row">
                <h2>Current Weather</h2>
                <p id="which-city">{{city + ", " + state}}</p>
                <br>

                <table class="table" id="weather-table">
                    <tr>
                        <th>Time</th>
                        <th>Condition</th>
                        <th>Temperature</th>
                        <th>Feels like</th>
                    </tr>
                    <tr ng-repeat="x in weather">
                        <td>{{x.time}}</td>
                        <td>{{x.condition}}</td>
                        <td>{{x.temperature}}</td>
                        <td>{{x.feelslike}}</td>
                    </tr>
                </table>
            </div>
        </div>
```

### JavaScript/AngularJS

The full JavaScript code is as follows:

```js
var app = angular.module( "WeatherApp", [] );
app.controller( "WeatherController", function( $scope ) {
    $scope.weather = [ { time: "a", condition: "b", temperature: "c", feelslike: "d"} ];
    
    $scope.initialize = function() {
        $scope.city = "Olathe";
        $scope.state = "KS";
        $scope.findWeather( $scope.city, $scope.state );
    }

    $scope.findWeather = function( city, state ) {
        var apiStringBase = "http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/"; //state%20code/cityname.json";
        var apiString = apiStringBase + state + "/" + city + ".json";
        console.log( apiString );

        
        $.getJSON( apiString, function( data ) {
            $scope.weather = [];
            
            for ( var h = 0; h < 5; h++ )
            {
                console.log( data["hourly_forecast"][h]["FCTTIME"]["hour"] + ":" + data["hourly_forecast"][h]["FCTTIME"]["min"] );
                $scope.weather.push( {
                        time:           data["hourly_forecast"][h]["FCTTIME"]["hour"] + ":" + data["hourly_forecast"][h]["FCTTIME"]["min"],
                        condition:      data["hourly_forecast"][h]["condition"],
                        temperature:    data["hourly_forecast"][h]["temp"]["english"] + " F / " + data["hourly_forecast"][h]["temp"]["metric"] + " C",
                        feelslike:      data["hourly_forecast"][h]["feelslike"]["english"] + " F / " + data["hourly_forecast"][h]["temp"]["metric"] + " C"
                    } );
            }
        } );
    }

    $scope.getWeather = function() {
        $scope.findWeather( $scope.city, $scope.state );
    }
} );
```

#### Initialization

Upon initialization of the webpage, a weather array is created and filled with dummy data. This is overwritten during the initialization function calling the ```findWeather``` function with the default value of Olathe, KS:

```js
$scope.weather = [ { time: "a", condition: "b", temperature: "c", feelslike: "d"} ];

$scope.initialize = function() {
    $scope.city = "Olathe";
    $scope.state = "KS";
    $scope.findWeather( $scope.city, $scope.state );
}
```

#### Searching for weather

A string is built using the API url given:

```js
var apiStringBase = "http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/"; //state%20code/cityname.json";
var apiString = apiStringBase + state + "/" + city + ".json";
```

Using JQuery, an Ajax call is made to this URL to get the information.

```js
$.getJSON( apiString, function( data ) {
```

From there, the retrieved data is placed in the weather array, which will be populated in the HTML table.

```js
$.getJSON( apiString, function( data ) {
    $scope.weather = [];
    
    for ( var h = 0; h < 5; h++ )
    {
        console.log( data["hourly_forecast"][h]["FCTTIME"]["hour"] + ":" + data["hourly_forecast"][h]["FCTTIME"]["min"] );
        $scope.weather.push( {
                time:           data["hourly_forecast"][h]["FCTTIME"]["hour"] + ":" + data["hourly_forecast"][h]["FCTTIME"]["min"],
                condition:      data["hourly_forecast"][h]["condition"],
                temperature:    data["hourly_forecast"][h]["temp"]["english"] + " F / " + data["hourly_forecast"][h]["temp"]["metric"] + " C",
                feelslike:      data["hourly_forecast"][h]["feelslike"]["english"] + " F / " + data["hourly_forecast"][h]["temp"]["metric"] + " C"
            } );
    }
} );
```

#### Calling getWeather

When the user clicks on the Retrieve Weather button...

```html
<button class="btn btn-success pull-right btn-block" role="button" ng-click="getWeather()">Retrieve Weather</button>
```

The corresponding function is called on the JS side, which calls the findWeather function, outlined earlier.

```js
$scope.getWeather = function() {
    $scope.findWeather( $scope.city, $scope.state );
}
```



## Input

The user inputs a city and state, and clicks the "Retrieve Weather" button. The page also loads the weather for Olathe, KS by default.