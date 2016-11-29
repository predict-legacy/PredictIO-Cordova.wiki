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

* [Departing](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#departing) - Invoked when the user is about to depart.
* [Departed](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#departed) - Invoked when the user has just departed.
* [Canceled Departure](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#canceled-departure) - Invoked when the last departure event is unable to validate.
* [~~Departure Canceled~~](https://github.com/predict-io/PredictIO-iOS/wiki/Objective-C-Guide#departure-canceled) - Invoked when the last departure event is unable to validate.
* [Detected Transportation Mode](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#detected-transportation-mode) - Invoked when transportation mode is detected.
* [~~Transportation Mode~~](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#transportation-mode) - Invoked when transportation mode is detected.
* [Suspected Arrival](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#suspected-arrival) - Invoked when predict.io suspects that the user has just arrived.
* [~~Arrival Suspected~~](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#arrival-suspected) - Invoked when predict.io suspects that the user has just arrived.
* [Arrived](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#arrived) - Invoked when the user has just arrived at the destination.
* [Searching In Perimeter](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#searching-in-perimeter) - Invoked when the user is searching for a parking space at a specific location.
* [Stationary After Arrival](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#stationary-after-arrival) - Invoked after few minutes of arriving at the destination and detects if the user is stationary or not.
* [Traveled By Airplane](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#traveled-by-airplane) - Invoked when predict.io detects that the user has travelled a large distance.
* [Did Update Location](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#did-update-location) - Invoked when new location information is received from location services.Event Callbacks Flow Diagram

 ![PredictIOEventsFlow](images/PredictIOEventsFlow.png)

### Details

#### Departing

This method is invoked when predict.io detects that the user is about to depart

```javascript
/*
* This method is invoked when predict.io detects that the user is about to depart
* from his location and is approaching to his vehicle
* @param UUID:                Trip segment UUID
* @param departureLatitude:   The latitude of the location from where the user departed.
* @param departureLongitude:  The longitude of the location from where the user departed.
* @param transportMode:       Mode of transport
*/
function departing(param) { }
```

#### Departed

This method is invoked when predict.io detects that the user has just departed

```javascript
/*
* This method is invoked when predict.io detects that the user has just departed
* from his location and have started a new trip
* @param UUID:               Trip segment UUID
* @param departureLatitude:  The latitude of the Location from where the user departed
* @param departureLongitude: The longitude of the Location from where the user departed
* @param departureTime:      Time of departure (The interval between the date and January 1, 1970 at 12:00 a.m. GMT.)
* @param transportMode:      Mode of transport
*/
function departed(param) { }
```

#### Canceled Departure

This method is invoked when predict.io is unable to validate the last departure event.

```javascript
/*
* This method is invoked when predict.io is unable to validate the last departure event.
* This can be due to invalid data received from sensors or the trip amplitude.
* i.e. If the trip takes less than 2 minutes(120 seconds) or the distance travelled is less than 1km
* @param departureLocation: The Location from where the user departed
* @param departureTime: Start time of the trip
* @param transportMode: Mode of transport
* @param UUID: Trip segment UUID
*/
function canceledDeparture(param) { }
```

#### ~~Departure Canceled~~ [Removed from 3.2.0]

#### Detected Transportation Mode

This method is invoked when predict.io detects a transportation mode

```javascript
/*
* This method is invoked when predict.io detects transportation mode
* @param UUID:                Trip segment UUID
* @param: transportationMode: Mode of transportation
*/
function detectedTransportationMode(param) { }
```

#### ~~Transportation Mode~~ [Removed from 3.2.0]

#### Suspected Arrival

This method is invoked when predict.io suspects that the user has just arrived

```javascript
/*
* This method is invoked when predict.io suspects that the user has just arrived
* at his location and have ended a trip
* Most of the time it is followed by a confirmed arrivedAtLocation event
* If you need only confirmed arrival events, use arrivedAtLocation method (below) instead
* @param UUID:               Trip segment UUID
* @param departureLatitude:  The latitude of the Location from where the user departed
* @param departureLongitude: The longitude of the Location from where the user departed
* @param arrivalLatitude:    The latitude of the Location where the user arrived and ended the trip
* @param arrivalLongitude:   The longitude of the Location where the user arrived and ended the trip
* @param departureTime:      Time of departure (The interval between the date and January 1, 1970 at 12:00 a.m. GMT.)
* @param arrivalTime:        Time of arrival (The interval between the date and January 1, 1970 at 12:00 a.m. GMT.)
* @param transportMode:      Mode of transport
*/
function suspectedArrival(param) { }
```

#### ~~Arrival suspected~~ [Removed from 3.2.0]

#### Arrived

This method is invoked when predict.io detects that the user has just arrived at destination.

```javascript
/*
* This method is invoked when predict.io detects that the user has just arrived at destination
* @param UUID:               Trip segment UUID
* @param arrivalLatitude:    The latitude of the Location where the user arrived and ended the trip
* @param arrivalLongitude:   The longitude of the Location where the user arrived and ended the trip
* @param departureLatitude:  The latitude of the Location from where the user departed
* @param departureLongitude: The longitude of the Location from where the user departed
* @param departureTime:      Time of departure (The interval between the date and January 1, 1970 at 12:00 a.m. GMT.)
* @param arrivalTime:        Time of arrival (The interval between the date and January 1, 1970 at 12:00 a.m. GMT.)
* @param transportMode:      Mode of transport
*/
function arrived(param) { }
```

#### Searching In Perimeter

This method is invoked when predict.io detects that the user is searching for a parking space at a specific location in his/her car.

```javascript
/*
* This method is invoked when predict.io detects that the user is searching for a
* parking space at a specific location
* @param latitude:  The latitude of the Location where predict.io identifies that user is searching for a parking space
* @param longitude: The longitude of the Location where predict.io identifies that user is searching for a parking space
*/
function searchingInPerimeter(param) { }
```

#### Stationary after arrival

This method is invoked after few minutes of arriving at the destination and detects if the user is stationary or not.

```javascript
/* 
 * This method is invoked after few minutes of arriving at the destination and detects if the user is stationary or not
 * @param Object contains details about stationary after arrival
 * @discussion: The following properties are populated currently:
 *  UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *  departureLocation: The Location from where the user departed
 *  arrivalLocation: The Location where the user arrived and ended the trip
 *  departureTime: Time of departure
 *  arrivalTime: Time of arrival
 *  transportationMode: Mode of transportation
 *  departureZone: Departure zone
 *  arrivalZone: Arrival Zone
 *  stationary: User activity status as stationary or not
 */
function beingStationaryAfterArrival(param) { }
```

#### Traveled by airplane

This method is invoked when predict.io detects that the user has traveled by airplane.

```javascript
/* 
 * This method is invoked when predict.io detects that the user has traveled by airplane and
 * just arrived at destination, this event is independent of usual vehicle trip detection and
 * will not have predecessor departed event
 * @param tripSegment: PIOTripSegment contains details about traveled by airplane event
 * @discussion: The following properties are populated currently
 *  UUID: Unique ID for a trip segment
 *  departureLocation: The Location from where the user started journey
 *  arrivalLocation: The Location where the user arrived and ended the journey
 *  departureTime: Time of departure
 *  arrivalTime: Time of arrival
 */
function traveledByAirplane(param) { }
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
