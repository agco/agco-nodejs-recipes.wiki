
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

* index.js
```javascript
var woodman = require('woodman'),
    domainMiddleware = require('express-domain-middleware');

woodman.load('console %domain - %message');
var logger = woodman.getLogger('app');

var api = require('./app/api');
var express = api.router;

express.use(domainMiddleware);

api.listen(process.env.PORT, onListen);

function onListen() {
    logger.info('listening on port ' + process.env.PORT);
}
```  
* api.js
``` javascript
var harvest = require('harvest');

var options = {
    adapter: 'mongodb',
    connectionString: process.env.MONGODB_URL,
    inflect: true
};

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
  
Run with 
```
foreman start
```