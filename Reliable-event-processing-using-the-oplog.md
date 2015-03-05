
## What's the problem?

Operations across various Mongodb documents or HTTP REST APIs are at risk of ending up in an inconsistent state because neither HTTP nor Mongodb supports transactional semantics. In other words, if a server crashes while performing an operation that affects multiple Mongodb documents, those documents may be permanently left in an inconsistent state.

We can avoid this situation by combining at-least-once delivery with idempotent processing to deliver a system with eventual consistency.

## How it works:
When a single resource is updated, a change event is spawned.  

That event is captured and processed asynchronously with the appropriate event handler. If there is a failure the same event is reprocessed over and over again until it completes successfully. 

This pattern eliminates the risk of data loss ( at-least-once delivery ), and the receiving end should be implemented in such as way that it skips duplicates ( idempotent processing ).

The mongodb oplog and tailable cursors enable this pattern, however there is a great deal of plumbing code involved.

So we integrated oplog based event handling into the Harvest API. A simple function map inserted into an onChange clause declares the event handlers. All of the interaction with the oplog and checkpointing the completed events is taken care of behind the scenes.

## Prerequisites
https://github.com/agco-adm/agco-nodejs-recipes/wiki/Basic-API-with-Harvest-and-Mongodb

## How to use it...

* Edit api.js
```javascript
// ...
.resource('post', {
        title: String
    })
    // the onChange function map can be supplied with keys : delete, insert and update
    // when a change event occurs the event reader will dispatch this to the correct callback function
    // the id of the doc affected is passed in as an argument
    .onChange({
        delete: function (id) {
            // simple example which cascades a delete to the 1-to-many relationship
            // however any promise or plain value can be returned form these callbacks
            // e.g. make a call to another http endpoint
            // the event reader in the back will retry until the promise returns successfully
            logger.info('delete ' + id);
            return harvestApp.adapter.findMany('comment', {"post": id})
                .then(function (commentsToDelete) {
                    logger.info('cascading post (id=' + id + ') delete to related comments ' + JSON.stringify(commentsToDelete));
                    return RSVP.all(_.map(commentsToDelete, function (commentToDelete) {
                        return harvestApp.adapter.delete('comment', commentToDelete.id);
                    }));
                });
        },
        insert: function (id) {
            logger.info('insert ' + id);
        },
        update: function (id) {
            logger.info('update ' + id);
        }
    })
// ...
```

* Add events.js  
  
Initiates the oplog event reader loop, which will dispatch the change events to the correct onChange handlers  

```javascript
var harvestApp = require('./app/api.js'),
    woodman = require('woodman');

// since this initiates the code with a worker process we need to configure woodman
woodman.load('console %domain - %message');
var logger = woodman.getLogger('events-reader');

// initiate the oplog eventsReader with the Mongodb oplog url and start tailing
harvestApp.eventsReader(process.env.OPLOG_MONGODB_URL)
    .then(function (EventsReader) {
        logger.info('start tailing the oplog');
        new EventsReader().tail();
    })
    .catch(function(e) {
        logger.error(e);
    });

```  
* Ensure that index.js does harvest.listen, instead of app/api.js. 

This will allow us to have 2 node processes that use the same harvest & app code, but only 1 process (launched from index.js) that's listening to HTTP reqs.
```javascript
var config = require('./config');
var app = require('./app/api')(config);

app.then(function(harvestApp){
    harvestApp.listen(config.port);
});

app.catch(function (err) {
    console.trace(err);
});

```  
* Edit Procfile. Add events.js as a worker process
```
web: node index.js
events: node events.js
```

## Run / Deploy it...
### Run on a local pc

* Start Mongodb with --replSet
```
docker run -d -p 27017:27017 --name mongodb dockerfile/mongodb --replSet test --smallfiles
```

* Connnect to the shell
```
mongo $(boot2docker ip)
```
* Enable the oplog

```
var config = {_id: "test", members: [{_id: 0, host: "127.0.0.1:27017"}]}
rs.initiate(config)
``` 
* Edit .env
```
PORT=8000
MONGODB_URL=mongodb://192.168.59.103:27017
## the oplog is stored in the local database. this needs a seperate connection string
OPLOG_MONGODB_URL=mongodb://192.168.59.103:27017/local
```
* Run with Foreman
```
foreman start
```
### Deploy to Heroku

* Enable oplog access  
  
http://docs.mongolab.com/oplog/  
https://docs.compose.io/common-questions/getting-oplog-access.html

## The code
https://github.com/agco-adm/agco-nodejs-recipes/tree/recipe-oplog-reliable-event-processing

***

## Troubleshooting

* Enable the debug log by creating an environment variable like:
```
DEBUG=events-reader
```
- **SYMPTOM**: insert, delete and update clauses never get called. Event-reader tests for https://github.com/agco/harvest do not run successfully.
**POSSIBLE CAUSE**: You haven't enabled the oplog on your mongodb instance.

- **SYMPTOM**: insert, delete and update clauses never get called.  
**POSSIBLE CAUSE**: You haven't initiated the oplog eventsReader with a valid mongodb url and done  "new EventsReader().tail()";

- **SYMPTOM**: insert, delete and update clauses never get called. With DEBUG=event-reader env variable, you notice rapid, cycling oplog events.
**POSSIBLE CAUSE**: Multiple checkpoints can create a cycling issue that blocks access to the oplog. For now, you can solve this issue by deleting the older checkpoint.