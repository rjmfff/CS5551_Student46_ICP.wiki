## Team

* [Rachel Singh](https://github.com/rjmfff)
* [Poonam Kankariya](https://github.com/pkankariya/CS5551_Student23_ICP/wiki)

## Objective

To allow the user to enter a **city** and a **state** and load their weather details for the following 5 hours, without reloading the webpage. The webpage should work well and look nice both on desktop and mobile, which is achieved using Bootstrap.

## Approach

A simple form is presented to the user, with city and state side-by-side on a PC interface, and on their own rows on a mobile interface:

```html
<div class="container bg-1">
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

## Input

## Note to self

Source code snippets