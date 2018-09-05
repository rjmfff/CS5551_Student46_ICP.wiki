# ICP3: Text-to-speech / Recipe search mash-up

## About

In this project, the user enters a recipe they want to find. Upon searching, the recipe is found and the calories and serving weight is provided in text to the user, and the found recipe name is read aloud with the Watson text-to-speech API.

**Please view the latest source code on GitHub for the latest code/comments.**

https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/ICP3-2018-09-06/icp3.html

### HTML - Output fields

These fields are used to output the data after a search:

```html
<div class="container">
    <div class="row">
        <div class="col-md-4">
            <p>Food:</p>
            <p ng-bind="food">{{ food }}</p>
        </div>
        <div class="col-md-4">
            <p>Calories:</p>
            <p ng-bind="calories">{{ calories }}</p>
        </div>
        <div class="col-md-3">
            <p>Serving Weight:</p>
            <p ng-bind="weight">{{ weight }}</p>
        </div>
        <div class="col-md-1">
            <p>&nbsp;</p>
            <p>&nbsp;</p>
        </div>
    </div>
</div>
```

### HTML - Input form

This form contains the recipe text field and search button:

```html
<div class="container">
    <div class="row">
        <div class="col-md-12">
            <p>Recipe:</p>
        </div>
        <div class="col-md-10">
            <input type="text" class="form-control" value="" placeholder="Recipe name" ng-model="recipeName">
        </div>
        <div class="col-md-2">
            <input type="button" class="btn btn-success" value="Search!" ng-click="getRecipe()">
        </div>
    </div>
</div>
```

### Angular - Watson Caller

This JavaScript code builds the API url and creates a new Audio object, passing in the URL to load the audio and then play it.

```js
$scope.callWatson = function( text ) {
    var wURL = watson_url + "/v1/synthesize?"
        + "username=" + watson_username
        + "&password=" + watson_password
        + "&text=" + text;
    console.log( wURL );
    
    var watsonSound = new Audio( wURL );
    watsonSound.play();
}
```

### Angular - Nutritionix caller

This function creates the API url for Nutritionix, then uses Angular's AJAX functionality to retrieve the recipe information and store the appropriate data in scope variables, which are bound to HTML elements and displayed automatically.

```js
$scope.callNutritionix = function( text ) {
    var nURL = "https://api.nutritionix.com/v1_1/"
        + "search/" + text + "?results=0:1&fields=*"
        + "&appId=" + nutritionix_appid
        + "&appKey=" + nutritionix_appkey;
    console.log( nURL );
    
    $http( { method: "GET", url: nURL } ).then( function successCallback( response ) {
        console.log( response );
        $scope.calories = response["data"]["hits"][0]["fields"]["nf_calories"];
        $scope.weight = response["data"]["hits"][0]["fields"]["nf_serving_weight_grams"];
        $scope.food = response["data"]["hits"][0]["fields"]["item_name"];
        $scope.callWatson( "I found " + response["data"]["hits"][0]["fields"]["item_name"] );
    } );
}
```

## Screenshots

Program front-end:

![Screenshot of my ICP3 project](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp3-screenshot.png?raw=true)

HTML code:

![Screenshot of the HTML code](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp3-html.png?raw=true)

JavaScript code:

![Screenshot of the JS code](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/icp3-angular.png?raw=true)

## Video

<a href="http://www.youtube.com/watch?feature=player_embedded&v=ms-sduH1yN4
" target="_blank"><img src="http://img.youtube.com/vi/ms-sduH1yN4/0.jpg" 
alt="ICP3 Video" width="240" height="180" border="10" /></a>