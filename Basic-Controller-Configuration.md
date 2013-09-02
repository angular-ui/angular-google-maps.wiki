The following example shows a Map Controller. 

### Logging

The file will log into the console when the file is loaded and a second time when the Controller is initialized. Both times using the native `console.log()` command. When a marker is set during a map `click` action, an angular `$log.log()` message will get logged into the console (to show the difference).

### Dependencies / require.js

The whole Controller is loaded using `require()`.js and adds `modules/MapModule` - the main "app"-file - as dependency, so the Controller can get assigned to it.

### Data passing and parsing

The `data` argument during Controller definition comes (not shown in this example) from a `$routeProvider` that runs a `$q`-deferred `$http` request during `resolve` and finally assigns the `data` with `deferred.promise( data );` to pass it to the controller.

```
"use strict";
console.log( 'MapCtrl loaded' );

define(
	[
		'modules/MapModule',
		'angular-google-maps'
	],
	function( MapModule ) {
		MapModule.controller( 'MapCtrl', [ '$scope', '$log', 'data', function( $scope, $log, data ) {
			console.log( 'Map Controller initialized!' );

			// Do your data transformation, handling, whatever here to build the markers Array.

			// Have we got support for navigator + geolocation?
			$scope.geolocationAvailable = typeof( navigator.geolocation ) === "object";

			angular.extend( $scope, {
				position : {
					coords : {
						latitude :  48.21,
						longitude : 16.37
					}
				},
				zoomProperty : 15,
				markersProperty : [],
				clickedLatitudeProperty :  null,
				clickedLongitudeProperty : null,
				eventsProperty : {
					click : function( mapModel, eventName, originalEventArgs ) {
						// 'this' is the directive's scope
						$log.log( "user defined event on map directive with scope", this );
						$log.log( "user defined event: " + eventName, mapModel, originalEventArgs );
					}
				},
				centerProperty : function () {
					if ( $scope.geolocationAvailable ) {
						navigator.geolocation.getCurrentPosition(
							// Success
							function( position ) {
								$scope.center = {
									latitude :  position.coords.latitude,
									longitude : position.coords.longitude
								};
								// position.accuracy

								$scope.$apply();
							},
							// Error
							function( reason ) {
								console.log( reason.code + ': ' + reason.message );
							},
							// Options
							{
								enableHighAccuracy : true,
								timeout : 500,
								maximumAge : 0
							}
						);
					} else {
						console.log( 'No Geolocation support in Browser' );

						$scope.center = {
							latitude :  48.21,
							longitude : 16.37
						};

						$scope.apply();
					}
				}
			} );
		} ] );
	}
);
```