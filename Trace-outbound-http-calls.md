## What's the value

The [http-as-promised](https://github.com/jcready/http-as-promised) library is used within AGCO to make outbound http calls. 

The recipe below demonstrates how you can turn on debug trace on the library itself and the underlying 'request' instance.

## How to do it...
```javascript
var $http = require('http-as-promised');
$http.debug = true;
$http.request = require('request-debug')($http.request);
```