### Permissions

#### Required Background Modes

You need to add the **Location Updates** background mode to your app's capabilities; you can either use Xcode's UI or edit the `Info.plist` file.

**In Xcode**

![Enable Location Updates Background Mode in Xcode](images/enable-background-location.png)

**Modify `Info.plist`**

```xml
<key>UIBackgroundModes</key>
<array>
  <string>location</string>
</array>
```

### iOS >8.0

For iOS 8.0 or later, you need to add `NSLocationAlwaysUsageDescription` key to your `Info.plist` file. This key should contain a text string, this text will be displayed when iOS displays Locations services permission's alert in your app.

```xml
<key>NSLocationAlwaysUsageDescription</key>
<string>Data stays secure on your phone. GPS will help us to detect arrivals and departures. Data will be posted anonymously.</string>
```

### iOS >10.0

For iOS 10.0 or later, you need to add `NSMotionUsageDescription` key to your `Info.plist file`. This key should contain a text string, this text will be displayed when iOS displays device’s Motion & Fitness permission's alert in your app.

```xml
<key>NSMotionUsageDescription</key>
<string>Data stays secure on your phone. Motion activity will help us to detect arrivals and departures. Data will be posted anonymously.</string>
```

### Setting up the SDK

### Overview
* [Start predict.io](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-iOS#start-predictio) - Start getting callbacks from predict.io.
* [Stop predict.io](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-iOS#stop-predictio) - Stop getting callbacks from predict.io.
* [Kick start GPS](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-iOS#kick-start-gps) - Manually activate GPS for a short period of time.
* [Get predict.io status](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-iOS#predictio-status) - Check status of predict.io, whether it is active or not.
* [Get the device identifier](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-iOS#device-identifier) - An alphanumeric string that uniquely identifies a device to predict.io.
* [Set Custom Parameters](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-iOS#custom-parameters) - Set custom parameters which can then be sent to a user defined webhook url.
* [Set Webhook URL](https://github.com/predict-io/PredictIO-Cordova/wiki/API-Documentation-&-Usage-Guide-iOS#webhook-url) - Set a webhook url where all the detected events can then be forwarded along with the custom parameters. This webhook will not support additional authentication. So any additional validation of legitimate requests must take place.
* [Home and work zones](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#home-and-work-zones) - Get home and work zones detected by predict.io
* [Clear zones history](https://github.com/predict-io/PredictIO-iOS/wiki/Swift-Guide#clear-zones-history) - Clear historic zone data which is used to predict different zones like home or work zones

### Details
#### Start predict.io
This starts predict.io if the delegate and the API-Key are set, otherwise it returns an Error.
```javascript
/*
* Starts predict.io if delegate and API-Key are set, otherwise it returns an Error
* @param apiKey:   PredictIO SDK API Key.
*/
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'start' , ['apiKey']);
```
#### Stop predict.io
```javascript
/*
* Stop predict.io
*/
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'stop', []);        
```
#### Kick Start GPS
Manually activate the GPS for a short period of time.
```javascript
/*
 * Manually activate the GPS for a short period of time i.e. 90 seconds
 * predict.io manages the GPS for an optimal battery performance
 * if you need a more precise location updates in didUpdateLocations: method
 * use this method to make sure that the GPS is active.
 */
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'kickStartGPS' , []);  
```
#### predict.io Status
This method returns the status of predict.io, PredictIOStatus (i.e. if it is active or not).
```javascript
/*
* This method returns the status of predict.io i.e. if it is active or otherwise
* Possible return values are,
* Active : predict.io is in a working, active state
* LocationServicesDisabled : predict.io is not in a working state as the location services are disabled
* InsufficientPermission : predict.io is not in a working state as the permissions to use location services are not provided by the user
* InActive : predict.io has not been started. It is in inactive state
*/
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'status' , []);
```
#### Device Identifier
An alphanumeric string that uniquely identifies a device to predict.io.
```javascript
/*
* An alphanumeric string that uniquely identifies a device to the predict.io
*/
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'deviceIdentifier' , []);
```
#### Custom Parameters
Set custom parameters which can then be sent to a user defined webhook url.
```javascript
/*
 * Set custom parameters which can then be sent to a user defined webhook url
 * @param key:   Key to identify a custom parameter value
 * @param value: Custom parameter value
 */
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'setCustomParameter' , ['push_id', 'abcd']);
```
##### Webhook URL
Set a webhook url where all the detected events can then be forwarded along with the custom parameters. This webhook will not support additional authentication. So any additional validation of legitimate requests must take place.
```javascript
/*
 * Set a webhook url where all the detected events can then be forwarded along with the custom parameters.
 * This webhook will not support additional authentication. So any additional validation of legitimate requests must take place.
 * @param url: The webhook url
 */
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'setWebhookURL' , ['https://example.com/api/notifications']);
```

##### Home and Work Zones

Use the following properties to get the home and work zones.

```javascript
/* Home zone of the user detected by PredicIO */
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'homeZone' , []);

/* Work zone of the user detected by PredicIO */
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'workZone' , []);
```

##### Clear Zone History

 Clear historic zone data which is used to predict different zones like home or work zones.

```Swift
/*
 * Clear historic zone data which is used to predict different zones like home or work zones
 */
cordova.exec(successCallback , errorCallback , 'PredictIOPlugin' , 'clearZoneHistory' , []);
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

###Details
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
/*
* This is invoked when new location information is received from GPS
* Implemented this method if you need raw GPS data, instead of creating new location manager
* Since, it is not recommended using multiple location managers in a single app
* @param latitude:  The latitude of the new location received from GPS
* @param longitude: The longitude of the new location received from GPS
*/
function didUpdateLocation(param) { }
```
