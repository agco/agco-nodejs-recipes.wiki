## Code
https://github.com/agco-adm/agco-nodejs-recipes/tree/recipe-basic-api-harvest-mongodb

## Getting Ready

### Mongodb runtime

Install Docker 

Linux : http://docs.docker.com/installation/ubuntulinux/  
Mac : https://docs.docker.com/installation/mac/  
Windows : https://docs.docker.com/installation/windows/   
 
Run Mongodb Docker image
```
docker run -d -p 27017:27017 --name mongodb dockerfile/mongodb
```

### Nodejs runtime

1. Install Nodejs and NPM

https://github.com/joyent/node/wiki/installation  
Multiple installation methods described : Download Pre-built binaries, package manager install or build from source

2. Create a directory nodejs-api and cd into it
3. Create a package.json file for npm
```javascript
{
  "name": "agco-nodejs-recipes",
  "version": "0.0.0",
  "private": true,
  "dependencies": {
    "express-domain-middleware": "^0.1.0",
    "harvest": "agco-adm/harvest",
    "woodman": "^1.1.0"
  },
  "devDependencies": {
    "http-as-promised": "^0.1.0",
    "request-debug": "^0.1.1"
  }
}
```
  
4. Install dependencies    
npm install