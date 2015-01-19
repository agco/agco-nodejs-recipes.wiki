## Code
https://github.com/agco-adm/agco-nodejs-recipes/tree/recipe-oplog-reliable-event-processing

## Getting Ready

Prerequisite : https://github.com/agco-adm/agco-nodejs-recipes/wiki/Basic-API-with-Harvest-and-Mongodb

## How to do it...

* Modify api.js. Add the onChange function map 
```javascript
// ...
.resource('post', {
        title: String
    })
    .onChange({
        delete: function (id) {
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
  
  This initiates the oplog event reader loop, which will dispatch the change events to the correct onChange handlers  

```javascript
var harvestApp = require('./app/api.js'),
    woodman = require('woodman');

woodman.load('console %domain - %message');
var logger = woodman.getLogger('events-reader');

harvestApp.eventsReader(process.env.OPLOG_MONGODB_URL)
    .then(function (EventsReader) {
        logger.info('start tailing the oplog');
        new EventsReader().tail();
    })
    .catch(function(e) {
        logger.error(e);
    });
```  

  
Run with 
```
foreman start
```