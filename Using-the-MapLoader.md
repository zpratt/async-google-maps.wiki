## General notes

* The google maps API must be loaded before any other parts of the module are used.
* All methods of this module return a Promise.

## Load the google maps API:
```javascript
var MapLoader = require('async-google-maps').MapLoader;

MapLoader.load({
    key: 'some-api-key',
    version: '3.20'
});
```
## To create an instance of a map:
```javascript
var MapLoader = require('async-google-maps').MapLoader;

MapLoader.create(
    document.querySelector('.map-container'),
    {
        center: {
            lat: 40.0,
            lng: -90.0
        },
        zoom: 7
    }
);
```