## What's the value ?

Errors are described in the [jsonapi spec](http://jsonapi.org/format/#errors)
This standardises the response format with conventions defining elements such as : status, title, detail, href etc.

Harvest supports this by introducing a convenient custom Error object, which can be thrown from within a before/after/transform code block.

```javascript
 throw new harvest.JSONAPI_Error({
     status: 400,
     detail: 'some client error'
 });
``` 

Additional jsonapi error properties can be passed in as well (title, href...) to provide additional information.  

Harvest takes care of transforming the error object into a payload which conforms to the jsonapi spec errors section.

This recipe will elaborate the current model a bit and add an extra attribute to the 'post' resource : closed  

```javascript
    .resource('post', {
        title: String,
        closed: Boolean
    })
```
  
When the property is set to true on the 'post' resource, changes to related 'comments' are prohibited and should return the following payload back to the caller : 

```javascript
{
  "errors": [
    {
      "status": 400,
      "detail": "post is closed, comments are disabled",
      "href": "about:blank",
      "title": "Request was malformed."
    }
  ]
}
```

## Prerequisites
https://github.com/agco-adm/agco-nodejs-recipes/wiki/Basic-API-with-Harvest-and-Mongodb

## How to do it...


// TODO
