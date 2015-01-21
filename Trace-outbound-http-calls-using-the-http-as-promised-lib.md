## What's the value
TODO 

## How to do it...
```javascript
var $http = require('http-as-promised');
$http.debug = true;
$http.request = require('request-debug')($http.request);
```