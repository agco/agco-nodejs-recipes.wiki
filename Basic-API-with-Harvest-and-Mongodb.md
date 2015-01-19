
## Code
https://github.com/agco-adm/agco-nodejs-recipes/tree/recipe-basic-api-harvest-mongodb

## Getting Ready

### Mongodb runtime

* Install Docker   
Linux : http://docs.docker.com/installation/ubuntulinux/  
Mac : https://docs.docker.com/installation/mac/  
Windows : https://docs.docker.com/installation/windows/   
 
* Run Mongodb Docker image
```
docker run -d -p 27017:27017 --name mongodb dockerfile/mongodb
```

### Nodejs runtime

* Install Nodejs and NPM : https://github.com/joyent/node/wiki/installation  

## How to do it...

* Create the package.json file
``` 
npm init
```  
* Install dependencies    
```
npm install harvest --save
npm install express-domain-middleware --save
npm install woodman --save
npm install http-as-promised --save-dev
```

* Edit index.js
```javascript
var woodman = require('woodman'),
    domainMiddleware = require('express-domain-middleware');

// woodman logger is setup to track the domain id
// this facilitates correlation of log messages across requests
woodman.load('console %domain - %message');
var logger = woodman.getLogger('app');

// require the api builder function, this returns a harvest instance
var harvestApp = require('./app/api');
// get a handle on the express instance
var express = harvestApp.router;

// express-domain-middleware wraps the req/res with a domain,
// so it's available to woodman logger
express.use(domainMiddleware);

harvestApp.listen(process.env.PORT, onListen);

function onListen() {
    logger.info('listening on port ' + process.env.PORT);
}
```  

* Add api.js
``` javascript
var harvest = require('harvest');

var options = {
    adapter: 'mongodb',
    connectionString: process.env.MONGODB_URL,
    inflect: true
};

// define 2 resources
// posts and comments
// analogue to the examples used on jsonapi.org
var harvestApp = harvest(options)
    .resource('post', {
        title: String
    })
    .resource('comment', {
        body: String,
        post: 'post'
    });

module.exports = harvestApp;
```

* Add Procfile  
```
web: node index.js
```
## Run / Deploy  
### Run on local pc

* Add .env
```
PORT=8000
MONGODB_URL=mongodb://192.168.59.103:27017
```
* Run with Foreman
```
foreman start
```