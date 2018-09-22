## About

-----

# Setup

## API Key

You will need to get an API key for Google Maps. There is documentation about this over at the Maps JavaScript API documents:

* [Maps JavaScript API docs](https://developers.google.com/maps/documentation/javascript/tutorial)
* [Get API Key](https://developers.google.com/maps/documentation/javascript/get-api-key)
* [Google Maps API dashboard](https://console.cloud.google.com/google/maps-apis/overview)

It seems like it requires payment information to even start the free trial. (eww.)

## Reference material

There are two separate pieces for this assignment: Getting the current location (part of the Android system itself), and displaying that location on a map (part of the maps API).

### Location (Android) reference material

* [Location and context overview](https://developer.android.com/training/location/)

### Gradle updates

May need to update gradle for the following problems:

* [Cannot Resolve Symbol: FusedLocationProviderClient](implementation "com.google.android.gms:play-services-location:15.0.1")

-----

# Step-by-step Guide

## Getting the location

Resource: [Get the last known location](https://developer.android.com/training/location/retrieve-current)

**Android Manifest:** The Android Manifest already includes the ```uses-permission``` property for ```ACCESS_COARSE_LOCATION```.

**Create location services client (from resource):**

```java
private FusedLocationProviderClient mFusedLocationClient;

// ..

@Override
protected void onCreate(Bundle savedInstanceState) {
    // ...

    mFusedLocationClient = LocationServices.getFusedLocationProviderClient(this);
}
```

**Get the last known location (from resource):**

```java
mFusedLocationClient.getLastLocation()
        .addOnSuccessListener(this, new OnSuccessListener<Location>() {
            @Override
            public void onSuccess(Location location) {
                // Got last known location. In some rare situations this can be null.
                if (location != null) {
                    // Logic to handle location object
                }
            }
        });
```

**What is in the Location class?**

Documentation is available here: https://developer.android.com/reference/android/location/Location

We can use the ```getLatitude()``` and ```getLongitude()``` functions.

-----

# Multimedia

## Code

## Screenshots

## Video