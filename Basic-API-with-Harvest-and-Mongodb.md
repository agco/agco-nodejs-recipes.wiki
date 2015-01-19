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
```