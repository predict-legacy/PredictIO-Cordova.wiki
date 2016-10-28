### Setting up the SDK
### Overview
* [Start predict.io](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#start-predictio) - Start getting callbacks from predict.io.
* [Stop predict.io](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#stop-predictio) - Stop getting callbacks from predict.io.
* [Get predict.io status](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#predictio-status) - Check status of predict.io, whether it is active or not.
* [Get the device identifier](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#device-identifier) - An alphanumeric string that uniquely identifies a device to predict.io.
* [predict.io Search](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#predictio-search)  - Enable/disable searching in perimeter for parking.
* [Minimize Application](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#minimize-application) - Minimize the application
* [Set Custom Parameters](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#custom-parameters) - Set custom parameters which can then be sent to a user defined webhook url.
* [Set Webhook URL](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#webhook-url) - Set a webhook url where all the detected events can then be forwarded along with the custom parameters. This webhook will not support additional authentication. So any additional validation of legitimate requests must take place.

### Details
#### Start predict.io
This starts predict.io if the API_Key is set into plugin.xml, otherwise it returns an Error.
```javascript
/**
 * Starts predict.io if API_Key is set into plugin.xml, otherwise it returns an Error
 *
 * @param "true/false" set searching in perimeter enable
 * @param "true/false" set foreground service enable
 * @param Description for the notification of foreground service
 */
 cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'start' , ['true/false', 'true/false', 'Notification Description');
```

#### Stop predict.io
This method stop predict.io
```javascript
/**
 * Stop predict.io
 */
 cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'stop', []);     
```

#### predict.io Status
This method returns predict.io's status, PredictIOStatus (i.e. if it is active or not).
```javascript
/**
 * This method returns predict.io's status, PredictIOStatus (i.e. if it is active or not).
 *
 * @return PredictIOStatus which represents the current predict.io state.
 * ACTIVE: predict.io is in a working/running state.
 * LOCATION_DISABLED: predict.io is not in a working state, GPS is disabled from location settings.
 * AIRPLANE_MODE_ENABLED: predict.io is not in a working state, Airplane mode is enabled in settings.
 * INSUFFICIENT_PERMISSION: predict.io has not been authorized by user to use location services at any time.
 * IN_ACTIVE: predict.io has not been started. It is in inactive state.
 */
 cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'status' , []);
```

#### Device Identifier
An alphanumeric string that uniquely identifies a device to predict.io.
```javascript
/**
 * An alphanumeric string that uniquely identifies a device to the predict.io
 *
 * @return UUID
 */
 cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'deviceIdentifier' , []);
```

#### predict.io Search
Use this method to enable/disable searching in perimeter.
```javascript
/**
 * Enable/disable searching for parking
 *
 * @return "true/false"
 */
 cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'isSearchingInPerimeterEnabled' , []);
```

#### Minimize Application
Use this method to minimize the application.
```javascript
/**
 * Use this method to minimize the application
 */
 cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'minimize' , []);
```
#### Custom Parameters
Set custom parameters which can then be sent to a user defined webhook url.
```javascript
/*
 * Set custom parameters which can then be sent to a user defined webhook url
 *
 * @param key:   Key to identify a custom parameter value
 * @param value: Custom parameter value
 */
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'setCustomParameter' , ['device_token', 'APA91bEzXWz5oGeWNzsE2MNddaR9q']);
```
##### Webhook URL
Set a webhook url where all the detected events can then be forwarded along with the custom parameters. This webhook will not support additional authentication. So any additional validation of legitimate requests must take place.
```javascript
/*
 * Set a webhook url where all the detected events can then be forwarded along with the custom parameters.
 * This webhook will not support additional authentication. So any additional validation of legitimate requests must take place.
 *
 * @param url: The webhook url
 */
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'setWebhookURL' , ['http://events.your-awesome-app.com/']);
```

## SDK Functions
### Overview
* [Departed](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#departed) - Invoked when the user has just departed.
* [Departure Canceled](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#departure-canceled) - Invoked when the last departure event is unable to validate.
* [Transportation Mode](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#transportation-mode) - Invoked when transportation mode is detected.
* [Arrival Suspected](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#arrival-suspected) - Invoked when predict.io suspects that the user has just arrived.
* [Arrived](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#arrived) -  Invoked when the user has just arrived at the destination.
* [Searching In Perimeter](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#searching-in-perimeter) - Invoked when the user is searching for a parking space at a specific location.
* [Did Update Location](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-Android#did-update-location) - Invoked when new location information is received from location services.

###Details
#### Departed
This method is invoked when predict.io detects that the user has just departed
```javascript
/**
 * This method is invoked when predict.io detects that the user has just departed
 * from his location and have started a new trip
 *
 * @param departureLatitude:  The latitude of the Location from where the user departed
 * @param departureLongitude: The longitude of the Location from where the user departed
 * @param departureTime:      Start time of the trip
 * @param transportMode:      Mode of transport
 * @param UUID:               Trip segment UUID
 */
 function departed(param) { }
```
#### Departure Canceled
This method is invoked when predict.io is unable to validate the last departure event.
```javascript
/**
 * This method is invoked when predict.io is unable to validate the last departure event.
 * This can be due to invalid data received from sensors or the trip amplitude.
 * i.e. If the trip takes less than 5 minutes or the distance travelled is less than 1km
 *
 * @param departureLatitude:  The latitude of the Location from where the user departed
 * @param departureLongitude: The longitude of the Location from where the user departed
 * @param departureTime:      Start time of the trip
 * @param transportMode:      Mode of transport
 * @param UUID:               Trip segment UUID
 */
 function departureCanceled(param) { }
```
#### Transportation Mode
This method is invoked when predict.io detects a transportation mode
```javascript
/**
 * This method is invoked when predict.io detects transportation mode
 * @param transportationMode: Mode of transportation
 * @param UUID:               Trip segment UUID
 */
 function transportationMode(param) { }
```
#### Arrival Suspected
This method is invoked when predict.io suspects that the user has just arrived
```javascript
/**
 * This method is invoked when predict.io suspects that the user has just arrived
 * at his location and have ended a trip
 * Most of the time it is followed by a confirmed arrived event
 * If you need only confirmed arrival events, use arrived method (below) instead
 *
 * @param departureLatitude:  The latitude of the Location from where the user departed
 * @param departureLongitude: The longitude of the Location from where the user departed
 * @param arrivalLatitude:    The latitude of the Location where the user arrived and ended the trip
 * @param arrivalLongitude:   The longitude of the Location where the user arrived and ended the trip
 * @param departureTime:      Start time of the trip
 * @param arrivalTime:        Stop time of the trip
 * @param transportMode:      Mode of transport
 * @param UUID:               Trip segment UUID
 */
 function arrivalSuspected(param) { }
```
#### Arrived
This method is invoked when predict.io detects that the user has just arrived at destination.
```javascript
/**
 * This method is invoked when predict.io detects that the user has just arrived at destination
 *
 * @param arrivalLatitude:    The latitude of the Location where the user arrived and ended the trip
 * @param arrivalLongitude:   The longitude of the Location where the user arrived and ended the trip
 * @param departureLatitude:  The latitude of the Location from where the user departed
 * @param departureLongitude: The longitude of the Location from where the user departed
 * @param departureTime:      Start time of the trip
 * @param arrivalTime:        Stop time of the trip
 * @param transportMode:      Mode of transport
 * @param UUID:               Trip segment UUID
 */
 function arrived(param) { }
```
#### Searching In Perimeter
This method is invoked when predict.io detects that the user is searching for a parking space at a specific location in his/her car.
```javascript
/**
 * This method is invoked when predict.io detects that the user is searching for a
 * parking space at a specific location
 * @param latitude:  The latitude of the Location where predict.io identifies that user is searching for a parking space
 * @param longitude: The longitude of the Location where predict.io identifies that user is searching for a parking space
 */
 function searchingInPerimeter(param) { }
```
#### Did Update Location
This method is invoked when new location information is received from location services
```javascript
/**
 * This is invoked when new location information is received from GPS
 * Implemented this method if you need raw GPS data, instead of creating new location manager
 * Since, it is not recommended using multiple location managers in a single app
 * @param latitude:  The latitude of the new location received from GPS
 * @param longitude: The longitude of the new location received from GPS
 */
 function didUpdateLocation(param) { }
```
